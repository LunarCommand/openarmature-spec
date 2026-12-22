# 0131: A Retried Call's Attempts on the Record

- **Status:** Accepted
- **Author:** Chris Colinsky
- **Created:** 2026-12-13
- **Accepted:** 2026-12-20
- **Targets:**
  - spec/graph-engine/spec.md: modifies §6 (`LlmCompletionEvent` and `LlmFailedEvent` gain `attempts`, one
    record per attempt whose request was dispatched, each with its `attempt_index`, `retry_reason`,
    `finish_reason`, `error_category` and `usage`; a request counts as sent once it is dispatched to the
    transport, in `structured_output_path`'s null rule and the rule for a call rejected before sending; the
    failure event's dispatch rule names the caller's `reask` builder and `accept` hook as sources of a §7
    category exception, and an exception without a §7 category emits no failure event).
  - spec/observability/spec.md: modifies §3.4 (reserves `call_attempts`); modifies §5.5 (defines
    `openarmature.llm.retry_reason`, with llm-provider §7.1's values; "a request was sent" means dispatched,
    in `openarmature.llm.structured_output.path`); modifies §5.5.15 (each attempt's span carries its own
    attempt's budget evaluation, while the WARNING record, the Langfuse WARNING level and
    `token_budget_exceeded` flag, and the §11.2 budget instruments come once per call from the terminal
    event); modifies §7 (the token-budget WARNING record carries the evaluated attempt's index and retry
    reason); modifies §8.4.3 (a Generation's `usageDetails` counts every attempt of the call;
    `metadata.call_attempts` carries the attempt summary, ungated, when the call made more than one attempt);
    modifies §11 (a failure raised after the last dispatched attempt records no duration sample).
  - spec/llm-provider/spec.md: modifies §7.1 (the sentence calling the observability rendering of
    `openarmature.llm.retry_reason` a follow-on gives way to a pointer to observability §5.5 and the event's
    `attempts`; the span rule for a failure raised before the next request names the hook, and an attempt with
    no failure of its own carries no error category on its span).
- **Related:** 0050, 0082, 0083, 0095, 0109, 0126, 0130

## Summary

A call that retries at call level reaches Langfuse as one Generation that describes only its last attempt.
The earlier attempts' usage is missing from its cost, and nothing on it says the call retried. This proposal
adds an attempt summary to the call's terminal event, renders it on the Generation, and counts every attempt's
usage in the Generation's `usageDetails`. It also writes down how the token-budget signal behaves under retry,
names the attempt on a budget WARNING record, and defines `openarmature.llm.retry_reason` in observability.

## Motivation

Observability §8.4.3 renders a retried call as exactly one Generation per `complete()` call, mapped from the
call's terminal event. That event describes the last attempt (0126). An attempt the retry loop catches has no
event of its own, so the Langfuse observer never sees it. A downstream consumer that reads its model's failures
and its cost per prompt in Langfuse lost both when it moved onto call-level retry:

- **Cost.** A reply cut off at `max_tokens` and then retried cost a full `max_tokens` of output, and the
  Generation's usage leaves it out.
- **The retry itself.** Nothing on the Generation says the call took more than one attempt, or why. To find
  retried calls, the consumer reads each Generation's input for re-ask turns.

The OTel side has the per-attempt detail, one span per attempt (§5.5), but the Generation is where the consumer
keeps prompts, completions and cost.

Three smaller gaps sit beside it:

- **The token-budget signal under retry is not written down.** §5.5.15 evaluates the budget "from the actual
  usage on the terminal typed event", and says nothing about the per-attempt spans. An implementation that
  evaluated every attempt logged a WARNING for a re-ask whose echoed turns crossed the input bound, on a call
  that recovered. The once-per-call reading and the per-attempt span reading were settled with that
  implementation, and the text should say both.
- **A budget WARNING doesn't name the attempt.** A breach on a retried call reads as "an input larger than
  the pipeline is built for", when the cause was the re-ask transcript.
- **`openarmature.llm.retry_reason` has no definition in observability.** llm-provider §7.1 introduces it and
  calls its observability rendering a follow-on.

## Detailed design

### graph-engine §6: the attempt summary

`LlmCompletionEvent` gains one row, and `LlmFailedEvent` gains the same row. The new field is **`attempts`**, a
list of attempt records: one per attempt of this call whose request was dispatched, in attempt order. Each record
carries:

- `attempt_index` (int): the attempt's index, the value on its span's `openarmature.llm.attempt_index`;
- `retry_reason` (string or null): why the attempt was scheduled, per llm-provider §7.1, and null on attempt 0;
- `finish_reason` (string or null): the attempt's normalized finish reason (llm-provider §6), and null when the
  attempt produced no response;
- `error_category` (string or null): the llm-provider §7 category the attempt failed with, and null when it
  succeeded;
- `usage` (record or null): the attempt's usage record, in the shape of the event's `usage`, and null when the
  attempt produced no response.

A call made without call-level retry has one record. A call rejected before any request was dispatched has none.
When the call's outcome is an attempt's own, as for a success or a failure the provider or the response caused,
the last record describes that attempt: its `finish_reason` and `usage` equal the event's own, and on
`LlmFailedEvent` so does its `error_category`. A call can also fail after its last dispatched attempt, before the
next request goes out. A re-ask pair with empty `assistant` content (0130) fails that way with
`provider_invalid_request`. No record then describes the failure, and the event's `error_category` need not agree
with the last record's. The field is not payload, so `disable_provider_payload` never gates it.

An attempt that "produced no response" is one that failed before a §6 response existed: a transport failure, a
provider error status, or a malformed body. A `structured_output_invalid` attempt produced a response, so its
record carries that response's `finish_reason` and `usage`.

The *Under call-level retry* paragraph gains:

> `attempts` lists every attempt the call dispatched, while the event's response-side fields report the call's
> outcome. That is the last dispatched attempt's, except for a failure raised after it and before the next
> request went out. Such a failure received no response, so `LlmFailedEvent`'s response-side fields are null
> whatever its category. Its request-side fields and `structured_output_path` still describe the last
> dispatched attempt's request.

The failure event's paragraph on its five response-side fields says the same, since a `reask` builder or an
`accept` hook could raise `structured_output_invalid`, the one category that fills them:

> They are null too for a failure raised after the call's last dispatched attempt (the `attempts` row above),
> whatever its category, `structured_output_invalid` included: no response belongs to that failure.

The failure event's `structured_output_path` row adds that such a failure reports the last dispatched attempt's
path.

### graph-engine §6 and observability §5.5: dispatched is sent

A request counts as sent once the implementation dispatches it to the transport, whatever the transport then
delivers. A connection that fails before any byte is written is a sent request. Only a call that the
implementation's own pre-send validation rejects has no request sent. The text says "dispatched" outright in
three places:

- `structured_output_path`'s null rule on both events: "null when no request was dispatched".
- The rule for a call rejected before sending: "For a call rejected before any request was dispatched, it is
  the caller's message list".
- observability §5.5's `openarmature.llm.structured_output.path`: set "when a `response_schema` was supplied and
  a request was dispatched".

The same rule decides which attempts appear in `attempts`. graph-engine §6 states the rule in a paragraph of
its own, after *Under call-level retry*.

### graph-engine §6, llm-provider §7.1 and observability §11: when the builder or the hook raises

Proposal 0130 has an exception from the `reask` builder or the `accept` hook propagate unchanged and end the
call, and left open what the failure event carries then. `attempts` makes the answer matter, since it decides
whether such a call's cost reaches its Generation. graph-engine §6 already fires the failure event only for a
§7 category, and names two sources: the provider and the implementation's pre-send validation. The text names
the caller's callbacks as a third:

> The exception may come from the provider, from the implementation's pre-send validation layer (llm-provider
> §7), or from the caller's `reask` builder or `accept` hook, whose exception propagates unchanged
> (llm-provider §7.1).

> An exception without a §7 category, such as one a caller's `reask` builder or `accept` hook raises, emits no
> failure event.

So a callback exception with a §7 category, such as a judge hook whose own model call failed with
`provider_unavailable`, ends the call with an `LlmFailedEvent` of that category. It is a failure raised after
the last dispatched attempt, so no record describes it, and the Generation still sums every attempt's usage.

The attempt the hook raised on had no failure of its own: its content validated. Its record keeps its
`finish_reason` and `usage` with a null `error_category`, and llm-provider §7.1's span rule says the same of
its span:

> When that attempt had no failure of its own, as when the hook raised on content that validated, its span
> carries no error category.

Such a failure sent no request, so observability §11 records no duration sample for it. §11's opening calls the
failure event the source of a failed call's duration sample, which would otherwise read as one more sample, so
it names this exception, and §11.2 says:

> A failure raised after the last dispatched attempt and before another request, such as an empty re-ask pair
> or an exception from the `reask` builder or the `accept` hook (llm-provider §7.1), sent no request of its
> own, so it records no duration sample, though the call's `LlmFailedEvent` reports it.

A callback exception without a §7 category, often a bug in the caller's own code, still emits no terminal
event, so that call has no Generation and its attempts' cost misses Langfuse. Reporting it would need an event
that can carry a failure outside the §7 categories, a larger change, so it stays open (question 3).

### observability §5.5: `openarmature.llm.retry_reason`

A new baseline attribute, after `openarmature.llm.attempt_index`:

> - `openarmature.llm.retry_reason`: string. Why this attempt was scheduled, from the failure of the attempt
>   before it (llm-provider §7.1): `transient`, `reask` or `structured_output_invalid`. It **MUST** be set on
>   every LLM provider span whose `openarmature.llm.attempt_index` is 1 or more, and **MUST NOT** be set on
>   attempt 0. Not gated by `disable_provider_payload`.

llm-provider §7.1's sentence calling the observability rendering a follow-on is removed, and §7.1 points here
and to the event's `attempts`. The value set is 0130's.

### observability §5.5.15: where the budget signal is evaluated under retry

The paragraph that says the signal is evaluated "from the actual usage on the terminal typed event" gains a
statement for call-level retry:

> **Under call-level retry,** the span attribute is evaluated per attempt and the other surfaces once per call.
>
> - **Each attempt's span** carries `openarmature.llm.token_budget.exceeded` evaluated from that attempt's own
>   usage, as it carries that attempt's request and usage (§5.5.2). The attempt whose outcome the terminal
>   typed event reports evaluates from that event. Every other dispatched attempt evaluates from the
>   implementation's record of that attempt, the record §11 samples its token usage from. That includes the
>   last dispatched attempt of a call that failed after it, before another request went out, since the
>   terminal event then reports that failure. An attempt with no usage, such as one that failed transiently,
>   is not evaluated. The declared-budget attributes (`openarmature.prompt.token_budget.*`) go on every
>   attempt's span, since the budget belongs to the call.
> - **The WARNING record (§7), the Langfuse WARNING level and `token_budget_exceeded` flag (§8.4.3), and the
>   §11.2 token-budget instruments** come once per call, from the terminal typed event's usage. When that event
>   carries no usage, as for a failure raised after the last dispatched attempt (graph-engine §6), nothing is
>   evaluated once per call, and only the attempt spans carry an evaluation. A call whose terminal event is
>   within budget emits no WARNING record and increments no counter, even when an earlier attempt went over.
>   The utilization histogram records one observation per declared bound, from the terminal event's usage.

So the spans say which attempt went over, and the log record and the metrics count calls. For a call whose
attempt 0 is cut off over the total bound and whose plain retry, attempt 1, comes back within it:

- attempt 0's span: `openarmature.llm.token_budget.exceeded = true`;
- attempt 1's span: `openarmature.llm.token_budget.exceeded = false`;
- no WARNING record, and no Langfuse WARNING level; `generation.metadata.token_budget_exceeded` is `false`;
- the exceeded counter is not incremented, and the utilization histogram records attempt 1's ratio once.

The example uses the total bound because the input bound cannot show it: a retry's prompt never shrinks. A
plain retry resends the same transcript, a re-ask adds a pair to it, and a transient attempt reports no usage.

The rules name a data source, not "the last attempt", because the two part when a call fails after its last
dispatched attempt: the terminal event then reports that failure and carries no usage. §11 follows the same
rule. Its opening, §11.2's token usage and §11.3's `error.type` take an attempt's data from the terminal event
when that event reports the attempt, and from the implementation's record otherwise. So an attempt the `accept`
hook raised on, whose content validated, records its duration without an `error.type`.

### observability §7: the WARNING record names the attempt

The *Token-budget WARNING* paragraph gains: when emitted, the record also carries `openarmature.llm.attempt_index`
and, when that index is 1 or more, `openarmature.llm.retry_reason`, taken from the last record of the terminal
event's `attempts`. A breach on a re-ask then reads as a breach on a re-ask.

### observability §8.4.3: the Generation counts every attempt

**`usageDetails`.** Under call-level retry, the Generation's `usageDetails` counts every attempt the call
dispatched:

> Each `usageDetails` key is the sum, over the records of the terminal event's `attempts` (graph-engine §6),
> of the value the rows above give for that record's `usage`, so the omission and subtraction rules apply to
> each attempt on its own. A key that no attempt yields is omitted. `total` is the sum of the attempts'
> reported `total_tokens`. An attempt with a null `usage` contributes nothing. A call with one attempt sends
> that attempt's values.
>
> The sum applies to a failed Generation too. A failed Generation whose own category carries no response still
> carries the usage of earlier attempts that had one.

§8.4.3's statement that such a Generation has `usageDetails` absent narrows to a call none of whose attempts
reported usage, and covers a failure raised after the last dispatched attempt:

> Every other failure category carries no response, and nor does a failure raised after the call's last
> dispatched attempt, whatever its category (graph-engine §6). Such a failed Generation has `output` absent,
> and `usageDetails` absent unless an attempt of the call reported usage (*Call-level retry* below).

Langfuse prices each usage bucket, so the Generation's cost becomes the cost of every request the call made.
The event's own `usage` still reports only the call's outcome, for every other reader.

The level, the `statusMessage` and the budget flag come once per call from the terminal typed event (§5.5.15),
so on a retried call the `statusMessage`'s actual count can be smaller than `usageDetails.input`. The text says
so, so a reader doesn't take the two for a contradiction.

**`metadata.call_attempts`.** A new paragraph maps the terminal event's `attempts`, when it holds more than one
record, to `generation.metadata.call_attempts`: the list of attempt records, each with all five keys,
`attempt_index`, `retry_reason`, `finish_reason`, `error_category` and `usage`, and a null value written as JSON
null rather than left out. It is not gated by `disable_provider_payload`, since none of its fields is model
text, and §8.7 lists it among the fields the payload flag leaves alone. A single-attempt call omits it:

> Its Generation then carries that attempt's facts, except when the call failed after the attempt, before a
> second request went out: the attempt's own `finish_reason` and `error_category` then show on its span (§5.5)
> and in the event's `attempts`, not on the Generation.

**The call-level retry paragraph.** *Call-level retry: one terminal Generation per call* keeps one Generation
per call. It now says the Generation's `output` and `metadata.finish_reason` come from the terminal typed
event, its `usageDetails` from every attempt, and its `metadata.call_attempts` from the attempt summary.

### observability §3.4: a reserved key

`call_attempts` joins the reserved Langfuse metadata keys, so a caller key of that name is rejected at
`invoke()`.

## Conformance test impact

Three observability fixtures are new, and 028 changes. The existing directives cover every assertion
(`contains_event`, `event_counts`, `llm_spans`, `log_records`, `log_records_absent`, `metrics` and the Langfuse
Generation assertions). The harness gains one capability, below.

**New:**

- **164** (`llm-event-attempt-summary`), graph-engine §6 and observability §5.5:
  - a re-asked call that succeeds on attempt 1: `LlmCompletionEvent.attempts` holds two records, attempt 0 with
    `error_category: structured_output_invalid`, its `finish_reason` and usage, and attempt 1 with
    `retry_reason: reask` and a null `error_category`;
  - an exhausted call: `LlmFailedEvent.attempts` holds one record per attempt, and the last record's
    `finish_reason`, `usage` and `error_category` equal the event's own;
  - a transient failure followed by a success: the first record has null `finish_reason` and `usage`;
  - a call without call-level retry: one record, with a null `retry_reason`;
  - a call rejected before sending: `attempts` is empty;
  - a re-ask pair with empty `assistant` content after attempt 0: the event's `provider_invalid_request`
    differs from the one record's `structured_output_invalid`;
  - a builder that raises after attempt 0, with the stand-in's `provider_unavailable`: the call ends with an
    `LlmFailedEvent` of that category, `attempts` holds attempt 0's own record, and the event's
    `structured_output_path` binds the same token as attempt 0's span;
  - a hook that raises on content that validated: attempt 0's record and span carry no error category, and
    with metrics on, attempt 0's duration carries no `error.type` and the failure records no duration.

  Every case that dispatched a request asserts `openarmature.llm.retry_reason` on its spans: absent on
  attempt 0, and present from attempt 1 on, with the payload flag off in one case and on in another.
- **165** (`token-budget-under-call-level-retry`), observability §5.5.15 and §7:
  - the example above: a cut-off attempt 0 goes over the total bound, and a plain retry comes back within it;
  - a re-ask whose last attempt goes over: the spans, a `true` Langfuse flag, one exceeded increment and the
    utilization, ungated;
  - the same call, gated: the WARNING record carries `openarmature.llm.attempt_index: 1` and
    `openarmature.llm.retry_reason: reask`;
  - the empty-pair failure: attempt 0's span carries the evaluation, and nothing is evaluated once per call,
    so there is no WARNING record, no Langfuse flag and no token-budget instrument. The failed Generation
    carries attempt 0's usage, and the failure adds no duration sample;
  - a transient attempt under a budget: its span carries the declared budget and no `exceeded` attribute.
- **166** (`langfuse-retried-call-usage-and-attempts`), observability §8.4.3:
  - a re-asked call's Generation sums both attempts' usage in `usageDetails`, including a cache bucket that
    only one attempt reports, and carries `metadata.call_attempts` with two records;
  - a call with a transient attempt: the transient attempt adds nothing to `usageDetails`;
  - a single-attempt call carries no `metadata.call_attempts`;
  - a failed `provider_unavailable` Generation carries an earlier attempt's usage, and no `finish_reason`;
  - an attempt reporting more cached tokens than prompt tokens, and one whose total exceeds its prompt and
    completion: summing per attempt gives different numbers from summing first, so the per-attempt rules are
    tested.

**Changed:** observability 028 gains a reserved-key case for `call_attempts`. No Langfuse fixture with
call-level retry asserted `usageDetails` on a retried call, so none changes. 053's notes stop anticipating a
future failure event and point to `LlmFailedEvent`, as graph-engine §6 now does. llm-provider 119's case 8,
where the hook raises, asserts that attempt 0's span carries no error category.

**Harness:** the capability `token_budget_warning_log_record`, defined in fixture 165's header, says the
implementation emits §7's token-budget WARNING record. §5.5.15 makes that record a SHOULD, so 165's case that
asserts the record's attributes is gated on it, as fixture 130's WARNING-level case is gated on
`langfuse_token_budget_warning_level`. That case asserts only the record. An ungated case with the same inputs
asserts the spans, the Langfuse flag and the metrics, which are MUST, so an implementation without the
capability still runs them. The cases asserting the record's absence hold for every implementation and are
not gated.

## Versioning

MINOR. The event field, the span attribute's definition, the Langfuse metadata key and the WARNING record's
attributes are additive. Two changes are visible:

- **A retried call's Langfuse cost grows.** Its `usageDetails` now counts every attempt, so a Generation that
  recovered from a cut-off reports the cut-off's tokens too. A failed Generation whose category carries no
  response, such as `provider_unavailable` after an earlier attempt returned content, now carries
  `usageDetails` where it had none.
- **A caller metadata key named `call_attempts` is now rejected** at `invoke()`, as §3.4 rejects every reserved
  key.

The §5.5.15 text writes down the reading already settled with the implementation that raised it. An
implementation that logged a WARNING or counted a breach for each attempt is out of line with today's
"terminal typed event" wording as well.

## Alternatives considered

- **One Generation per attempt.** It would show each attempt with its own output and cost. §8.4.3 renders one
  Generation per call, so a Langfuse reader sees logical calls, and leaves the per-attempt detail to the OTel
  spans. This proposal keeps that and puts the summary on the one Generation.
- **Leave `usageDetails` as the last attempt's, and put the sum in metadata.** The Generation's usage would
  still match its output. But Langfuse computes cost from `usageDetails`, so every failed attempt would stay out
  of the cost a consumer reads per prompt, which is the problem being fixed.
- **A summed usage field on the event.** It is derivable from `attempts`, and a second source for the same
  number can drift from the first.
- **`attempts` only when call-level retry is configured.** The field's presence would then depend on
  configuration. One record for a plain call is cheap, and every reader handles one shape.
- **`call_attempts` on every Generation.** For the common single-attempt call it repeats what the Generation
  already says.
- **The metadata key `attempts`.** It is a likely caller key, and reserving it would reject more callers.
  `call_attempts` also says it is call-level, which the node-level `attempt_index` key is not.
- **Do nothing.** The cost of failed attempts stays out of Langfuse, and a retried call stays invisible there.

## Open questions

1. Should an attempt record also carry the attempt's request settings, such as its temperature? The spans
   already carry them (0126), and the consumer's ask did not include them. They can be added later without
   breaking anything.
2. Should an attempt record carry its latency? The completion event's `latency_ms` does not say what it covers
   under call-level retry, the failure event's covers one attempt, and the spans carry each attempt's duration.
3. How should a builder or hook exception without a §7 category be reported? It emits no terminal event, so
   the call's Langfuse Generation is missing, and with it the cost of the attempts it dispatched. The OTel
   spans keep each attempt's usage.
4. Should a call that the implementation's pre-send validation rejects record a duration sample? It sends no
   request either, but §11 still names its `LlmFailedEvent` as the source of a failed call's duration sample.
   This proposal settles only a failure raised after the last dispatched attempt.

## Out of scope

- The retry behavior itself: what a retry changes, the `accept` hook and the re-ask results. Proposal 0130
  covers them.
- Measuring a re-ask's input without its echoed turns. A provider reports one `prompt_tokens` per request, so
  nothing can separate them.
