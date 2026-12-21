# 0130: Call-Level Retry Refinements: an Accept Hook, Re-ask Results and Retry Reasons

- **Status:** Accepted
- **Author:** Chris Colinsky
- **Created:** 2026-12-13
- **Accepted:** 2026-12-20
- **Targets:**
  - spec/llm-provider/spec.md: modifies §5 (the llm-provider retry-config gains a third optional field,
    `accept`, and a rejection by it raises `structured_output_invalid`); modifies §7
    (`structured_output_invalid` also covers content the caller's `accept` hook rejected, and for that content
    `error_message` is the hook's description); modifies §7.1 (the `accept` hook; the `reask` builder returns a
    correction, an `assistant` and `user` pair, or no re-ask; a reply with no text is not re-asked; the
    override schedule applies only to retries after a failed output, counted among those retries; a transient
    retry resends the previous attempt's request; only a transient retry consults `backoff`; `on_retry` fires
    before every retry; `retry_reason` comes from the prior attempt's failure and gains the value
    `structured_output_invalid`; the stated reason for appending the failed output as an `assistant` turn).
  - spec/conformance-adapter/spec.md: modifies §5.11 (the `per_attempt_override` directive's indexing follows
    §7.1: entry *j* applies to the *j*-th output retry; the `reask` stand-in gains `assistant` and
    `no_reask_when`; new `accept` and `classifier` stand-ins; the `reask` and `accept` stand-ins can raise;
    new `expected.backoff_calls` and `expected.on_retry_calls` assertions); modifies §5.8 (`raises` gains
    `from_stand_in`, asserting that the call raised a stand-in's exception unchanged); modifies §5.12 (a bare
    `error_message` key asserts the error's `error_message` exactly, and `output_content` covers content the
    `accept` hook rejected); modifies §5.1 (`calls_llm`'s `retry` key names all four entries).
- **Related:** 0050, 0082, 0095, 0126, 0131

## Summary

Three refinements to llm-provider §7.1's call-level retry. An optional `accept` hook lets the caller reject
content that passed schema validation, inside the same loop and the same budget. The `reask` builder can
shape what goes back: a correction alone, as today, its own content for the `assistant` turn, or no re-ask
pair at all. And a retry's reason decides what the retry changes: a retry after a failed output takes the
next schedule entry and does not wait, while a transient retry resends the previous request after the
backoff wait.

## Motivation

A downstream consumer moved its structured-output calls onto call-level retry (0095) and reported four gaps.
It then measured one of them.

**The caller's own checks run outside the loop.** Some replies parse and validate against the schema, but
fail a check that needs per-call data, such as an index that must fall inside the list the prompt showed. §7.1
retries only on an exception, so the caller wraps its own re-roll around `complete()`, and the two budgets
multiply. Two re-rolls around a three-attempt call is six requests, where one loop would send three. The check
can't move into the schema, because it needs per-call data, and building a schema per call changes the schema
sent on the wire.

**The re-ask always echoes the failed reply.** §7.1 appends each failed output verbatim as the re-ask's
`assistant` turn. When the reply was cut off at `max_tokens` by a repetition loop, that turn is up to
`max_tokens` of repetition, and the pairs accumulate across retries. The consumer replayed its one real failure
of this kind ten times per arm, retrying with the re-ask and retrying with attempt 0's messages unchanged:

| A retry after a cut-off loop | Plain retry | Re-ask with the echo |
|---|---|---|
| loops again, at temperature 0.3 | 4 of 10 | 8 of 9 |
| loops again, at temperature 0.6 | 3 of 10 | 7 of 8 |
| recovers within two retries | about 9 in 10 | 2 of 9 |

The plain retry sent attempt 0's messages ten times at each temperature. The re-ask arm could retry only
after a loop: attempt 0 looped 9 times in 10, so 9 runs reached the first retry, and 8 reached the second.

The model continues the pattern it is shown, and the correction doesn't outweigh it. The consumer turned the
re-ask off. But the re-ask is still the right tool for a short reply that failed a check, and one call can meet
both kinds of failure. So the choice belongs to the code that sees each failure, which is the builder.

**One schedule and one backoff serve two kinds of retry.** §7.1 applies `per_attempt_override` by retry index,
whatever caused the retry. A schedule exists for bad outputs, where sampling again at a higher temperature can
help. Applied to a retry after a 503, it changes the sampling of the reply the caller keeps, because the server
was briefly unavailable. The backoff has the opposite problem. §7.1 ties the wait to transient retries, then
says the §6.1 backoff contract "applies unchanged", and implementations wait before every retry. A re-ask waits
out a backoff for a server that answered.

**The retry reason reports the route, not the failure.** A `structured_output_invalid` retry that a custom
classifier allowed is labeled `transient`, so its span calls a bad reply an infrastructure error.

## Detailed design

### llm-provider §5: the `accept` field

The llm-provider retry-config gains a third optional field, `accept`, beside `per_attempt_override` and
`reask`. §5's `retry` bullet names the three adaptive fields and points to §7.1. A plain §6.1 record, or a
retry-config with none of the three set, behaves as it does today.

### llm-provider §7.1: the `accept` hook

A new bullet under *Adaptive extensions*:

> **`accept`: a caller acceptance check.** An optional function that receives a `Response` (§6) and
> returns either `null`, accepting the response, or a string describing what failed, rejecting it. Any
> string rejects, the empty string included. It applies only to a call with a `response_schema`:
> supplied on a call without one, the call MUST raise `provider_invalid_request` before sending. The loop
> MUST invoke it on each attempt whose content validated against `response_schema`, with `parsed`
> populated, and on no other attempt. A response that skipped validation, such as one whose
> `finish_reason` is `"tool_calls"` (§6), is not passed to it.
>
> When the hook returns a string, the attempt MUST fail as `structured_output_invalid` (§7), as it would
> for a schema violation. `output_content`, `finish_reason` and `usage` are the response's, and
> `error_message` is the hook's description, verbatim. From there the failure is handled like any other
> `structured_output_invalid`: the `reask` builder, the classifier, the budget, the override schedule
> and the error raised on the last attempt all apply unchanged. With no `reask` builder and the default
> classifier, a rejection raises on first occurrence.
>
> An exception the hook raises MUST propagate unchanged and end the call, and no further request is
> sent. The hook MUST NOT mutate the response. The implementation MUST NOT add text to the description
> (charter §3.1 principle 7).

The hook returns a description rather than a correction. The builder already writes corrections, branching on
the failure, so a rejection reaches it the way a schema violation does, and its `error_message` placeholder
carries the caller's own words. A rejection on the last attempt also needs an error to raise, and
`structured_output_invalid` is the error the failure event, the observability mappings and the budget rules
already handle.

### llm-provider §7: a rejection by the `accept` hook

The `structured_output_invalid` definition gains a third case. The content could not be parsed as JSON, did
not validate against the supplied schema, or validated and was rejected by the caller's `accept` hook (§7.1).
The fields the error exposes are unchanged.

*What `error_message` describes* gains one sentence: for a rejection by the `accept` hook, `error_message` is
the hook's description, verbatim, and the violation rules above do not apply.

### llm-provider §7.1: the `reask` builder's three results

§7.1 says the loop appends the attempt's output as an `assistant` message, then "the content the builder
returns" as a `user` message. That becomes:

> The builder returns one of three results, and every result consumes the same `max_attempts` budget:
>
> **A correction**, which is message content. The loop appends the attempt's output as an `assistant`
> message, the text the error surfaces on `output_content` (§7 / 0082), then the correction as a `user`
> message.
>
> **A pair**, a record with an `assistant` field and a `user` field, each message content. The loop appends
> the `assistant` content as the `assistant` message, in place of the attempt's output, then the `user`
> content as the `user` message. The `assistant` content MUST NOT be empty (§3). An empty one fails the call
> with `provider_invalid_request`, and no further request is sent.
>
> **No re-ask**, a distinguished result meaning "retry without a pair", expressed in the language's idiom,
> for example a null return. The loop appends nothing, and the next attempt resends the working transcript
> as it stands. An implementation MUST document how its builders express it.

The working transcript accumulates the pairs as appended. Attempt *k*'s request is the caller's messages
followed by every pair appended before it, in order, whatever each pair's `assistant` content was.

The *No built-in prompts* sentence is adjusted to match: the `assistant` message is the model's verbatim output
or the builder's `assistant` content, and the `user` message is exactly the builder's correction. The
implementation still authors nothing.

A pair lets a builder trim a cut-off reply, keep only its head, or replace it with a short placeholder of the
caller's own words. No re-ask lets one call re-ask a reply that failed a check and plainly retry a cut-off loop,
with one budget and no wrapper.

### llm-provider §7.1: no re-ask for a reply with no text

§7.1 says a `structured_output_invalid` failure whose `output_content` is empty, from an empty response, MUST
NOT be re-asked. The rule widens to a reply with no text: an `output_content` that is empty or null. The builder
is not invoked, and the error is handled as it would be without `reask`. A caller who wants a plain retry for
such a reply gets one through a classifier that allows `structured_output_invalid`, as today.

### llm-provider §7.1: why the failed output goes back as an `assistant` turn

§7.1 gives "Anthropic forbids consecutive same-role messages" as the reason the re-ask appends the failed output
as an `assistant` turn before the correction. Anthropic's current Messages reference says otherwise:
"Consecutive `user` or `assistant` turns in your request will be combined into a single turn." Its release notes
date the change to October 2024, when such turns stopped being rejected.

The rule stays, and the sentence gives its real reason. The correction answers the model's output, so the output
goes first, as the model's own turn. Without that turn, the correction would follow the caller's last `user`
message, and on Anthropic the two would be combined into one turn. The fact is recorded with its date in
`docs/compatibility.md`'s Anthropic row at acceptance.

llm-provider §8.2.1.2 cites the same reason for collapsing consecutive `tool` messages into one `user` turn.
Correcting it belongs to a proposal on the §8.2 mapping, and is out of scope here.

### llm-provider §7.1: what a retry changes depends on why it was made

New text after the two adaptive-extension bullets:

> **Two kinds of retry.** A retry is an **output retry** when the attempt before it failed with
> `structured_output_invalid`, whether the schema or the `accept` hook rejected the content, and whether or not
> a pair was appended. Every other retry is a **transient retry**, whatever made the failure retryable: the
> default classifier or a caller's.
>
> - **The override schedule applies to output retries.** The *j*-th output retry, counting from 0, uses the base
>   config with the *j*-th entry of `per_attempt_override` merged on top, by the per-key rule above. When the
>   schedule is shorter than the number of output retries, the last entry carries forward. With no
>   `per_attempt_override`, or an empty one, every output retry uses the base config. Attempt 0 uses the base
>   config.
> - **A transient retry MUST resend the previous attempt's request:** the same merged configuration and
>   the same working transcript. It takes no schedule entry and appends nothing.
> - **Only a transient retry waits.** Before a transient retry the loop waits `backoff(attempt_index)`,
>   where `attempt_index` is the index of the attempt that failed, as §6.1 defines it. An output retry
>   MUST be sent without consulting `backoff`, since the provider answered.
> - **`on_retry` MUST fire before every retry that is sent,** output and transient, with the failed
>   attempt's exception and `attempt_index` (§6.1). It fires after the failure is classified and, for an
>   output retry, after the builder returns, and before any wait. It does not fire when no further request
>   is sent, as when the builder returns an empty pair or raises.

`per_attempt_override`'s bullet changes to match. "Retry *i* (attempt *i+1*) uses the base config with the
*i*-th override" becomes "the *j*-th output retry uses the *j*-th override", with a pointer to the rules above.
*Backoff behavior* says the backoff applies to transient retries only.

A worked example, with the base config at temperature 0, a schedule of `[0.3, 0.6]` and a `reask` builder
that returns a correction:

| Attempt | Outcome | Next retry | The next attempt sends |
|---|---|---|---|
| 0 | 503 | transient: waits `backoff(0)` | temperature 0, the caller's messages |
| 1 | content fails validation | output retry 0: no wait | temperature 0.3, the caller's messages and a pair |
| 2 | 503 | transient: waits `backoff(2)` | attempt 2's request again: temperature 0.3, the same transcript |
| 3 | success | | |

### llm-provider §7.1: the retry reason

The retry reason now comes from the prior attempt's failure, not from the route that allowed the retry. On
attempt index 1 and above, `openarmature.llm.retry_reason` takes one of three values:

- **`transient`**: a transient retry.
- **`reask`**: an output retry that appended a pair, because the builder returned a correction or a pair.
- **`structured_output_invalid`**: an output retry that appended nothing. The builder returned no re-ask; or no
  builder was supplied and a classifier allowed the failure; or the reply had no text and a classifier allowed
  it.

Attempt 0 carries no `retry_reason`, as today. Proposal 0131 defines the attribute in observability §5.5 and
carries the same values in the call's attempt summary.

### llm-provider §7.1: when the builder or the hook raises, and before the next request

The `reask` bullet gains a sentence after the rule on when the builder is invoked:

> An exception the builder raises MUST propagate unchanged and end the call, and no further request is sent.

*Per-attempt span emission* gains a last sentence:

> A failure raised after the last sent attempt and before another request, such as an empty pair or an
> exception from the builder, has no span of its own: the last sent attempt's span MUST keep the category of
> that attempt's own failure.

### Sentences that follow

Passages of §5, §7 and §7.1 change to match the rules above:

- The opening list of §7.1 says a failure the classifier allows waits `backoff` and is retried. It now says
  a transient retry waits first and an output retry does not.
- *Adaptive extensions* names three optional fields, not two.
- The sentence on how the extensions compose says an output retry takes its schedule entry and appends what
  the builder returned, and that a rejection by `accept` is followed by an output retry too.
- The `reask` bullet says a failure with no builder raises on first occurrence with the default classifier,
  and that Anthropic combines consecutive `user` turns, as `docs/compatibility.md` records.
- *Common mistakes* says a classifier that allows `structured_output_invalid` retries with nothing appended.
  It said the classifier replays the identical request, which a schedule now changes. Its SHOULD on widening
  the classifier excepts that use, which is how a caller gets a plain retry for a reply with no text.
- §7's `structured_output_invalid` says the `reask` builder decides what the retry adds, where it said the
  retry sends a correction. §5's bullet on when `complete()` raises it names a rejection by the hook.

### What does not change

The classifier's signature and default, the shared `max_attempts` budget, cancellation propagation, the
per-attempt spans, the rule that each attempt's span and the call's event describe the request that attempt
sent (0126), and the rule that the builder is invoked only when a further attempt remains.

## Conformance test impact

Fixtures 119 to 122 are new, and 061 and 066 change.

**Changed:**

- **llm-provider 061** (per-attempt override). Its retries follow 503s, so under this proposal they resend
  attempt 0's request at temperature 0.0 instead of taking 0.3 and 0.6. It is rewritten as two cases: the
  schedule over output retries, driven by schema-invalid content and a classifier that allows
  `structured_output_invalid` (temperatures 0.3 and 0.6, `retry_reason: structured_output_invalid`); and
  transient retries resending the previous request (temperature 0.0 throughout, `retry_reason: transient`).
  Both cases assert `backoff_calls` and `on_retry_calls`.
- **llm-provider 066** (transient retry interleaved with a re-ask) gains a two-entry schedule, so it asserts
  that the transient retry after a re-ask resends that re-ask's temperature as well as its transcript, where
  an implementation that indexes the schedule by retry number sends the second entry. It also asserts
  `backoff_calls: [1]`.

**Re-checked, expected unchanged:** 056 to 058, 062 to 065, and 101. Their retries are either all transient
with no schedule, or all re-asks, which keep today's behavior.

**New:**

- **119** (`call-level-retry-accept-hook`): the `accept` hook rejects attempt 0 and accepts attempt 1, and the
  re-ask's correction carries the hook's description through the template's `{error_message}`; the hook
  rejects both attempts with different descriptions, and the call raises `structured_output_invalid` with the
  last description as `error_message` and the last response's `output_content`, `finish_reason` and `usage`;
  `accept` with no `reask` builder and the default classifier raises on attempt 0; `accept` on a call without
  a `response_schema` raises `provider_invalid_request` before sending; content that fails the schema is
  never passed to the hook, so the error reports the schema violation; a tool-call reply is never passed to
  the hook and is returned; an empty description rejects; and an exception from the hook propagates
  unchanged, with one request sent and neither `on_retry` nor `backoff` called.
- **120** (`call-level-reask-builder-results`): the builder returns a pair after each of two failures, and
  attempt 2 carries the first pair forward and appends the second, with no failed output in any request; one
  call meets a cut-off and a failed check, with the stand-in returning no re-ask on `"length"` and a
  correction on `"stop"`, and `appended_messages` and `retry_reason` asserted per attempt; a pair with empty
  `assistant` content fails with `provider_invalid_request`, no further request is sent, `on_retry` is not
  called, and attempt 0's span keeps `structured_output_invalid`; and an exception from the builder
  propagates unchanged, with one request sent, neither `on_retry` nor `backoff` called, and attempt 0's span
  keeping `structured_output_invalid`.
- **121** (`call-level-retry-kinds-and-backoff`): the worked example above. Re-asks and output retries don't
  consult `backoff`, and a transient retry does, with the failed attempt's index. `on_retry` fires before all
  three retries.
- **122** (`call-level-retry-reply-with-no-text`): a reply with empty content, under a classifier that allows
  `structured_output_invalid`, gets a plain retry. The builder is not invoked, the retry takes the first
  schedule entry, `on_retry` fires once, and the retry's `retry_reason` is `structured_output_invalid`. No case
  covers a `null` `output_content`: §3 has a mapping use the empty string for a response with no content, so a
  conforming mapping never produces one.

**Harness, conformance-adapter §5.8, §5.11 and §5.12:**

- **`per_attempt_override`.** The directive's description follows §7.1. Entry *j* applies to the *j*-th output
  retry, and a transient retry resends the previous attempt's request. An absent or empty list applies no
  override.
- **`reask: {template, assistant?, no_reask_when?} | {raises: <message>}`.** `assistant` is a template
  rendered with the same placeholders; when present, the stand-in returns a pair whose `assistant` content is
  its rendering. `no_reask_when: {finish_reason: [<reason>, ...]}` makes the stand-in return no re-ask for a
  failure whose `finish_reason` is listed. With `raises`, which takes no other key, the stand-in raises a new
  error with that message and the category `provider_unavailable` each time it is invoked. The default
  classifier treats that category as transient, so a loop that passes the exception to its classifier
  retries.
- **`accept: {reject: {<attempt_index>: <description>}, raises?: {<attempt_index>: <message>}}`.** A stand-in
  for the caller's hook. It rejects the response of each attempt listed under `reject` with that description
  and accepts every other, except that it raises such an error on each attempt listed under `raises`. An
  attempt can't be listed under both. An adapter rejects a stand-in that breaks either rule with
  `fixture_schema_invalid`.
- **`expected.backoff_calls: [<int>, ...]`.** The `attempt_index` values the loop passed to `backoff`, in order.
  The adapter supplies a backoff that records each call and returns zero seconds.
- **`expected.on_retry_calls: [<int>, ...]`.** The `attempt_index` values the loop passed to `on_retry`, in
  order. The adapter supplies an `on_retry` that records each call.
- **`classifier: {transient_categories: [<category>, ...]}`.** A stand-in for a caller's classifier. It allows
  a retry exactly for a listed category and replaces the default classifier. Fixtures 061 and 122 use it.
- **§5.12's `error_message`.** A bare key asserting the error's `error_message` exactly, for a rejection by
  the `accept` hook, whose wording the spec fixes.
- **§5.8's `raises: {from_stand_in: <reask | accept>}`.** Asserts that the call raised the exception the
  named stand-in raised, compared by identity, not wrapped in or replaced by another error, and that the
  stand-in raised exactly once. It can't be combined with `category` or `carries`. §5.8 also says `raises`
  reads the error the call itself raised, before a one-node harness wraps it. Fixtures 119 and 120 use it.

## Versioning

MINOR. Three changes are visible to existing callers:

- A caller that set `per_attempt_override` and also retries transient errors sees a transient retry resend the
  previous request instead of taking the next schedule entry. A later output retry takes the first entry, not
  the one at its retry index.
- A re-ask, and any output retry, no longer waits the backoff, so it is sent sooner.
- A `structured_output_invalid` retry that a classifier allowed is labeled `structured_output_invalid`, not
  `transient`. A dashboard keyed on `retry_reason` sees the new value.

The `accept` field, the builder's pair and no-re-ask results, and the harness directives are additive. A builder
that returns a correction keeps today's behavior exactly. Fixtures 061 and 066 change, and an
implementation passing them today fails both until it applies the schedule to output retries only and calls
`backoff` only before transient retries.

## Alternatives considered

- **A validation context passed through `complete()` to the schema validator.** The consumer's first ask: the
  check would live in the schema, and a rejection would already be a `structured_output_invalid`. Rejected,
  because `complete()`'s parameters are part of the spec, and a validation context only means something for an
  implementation that validates through a typed model.
- **An `accept` hook that returns the correction.** The obvious shape. Two places would then write corrections,
  and a rejection on the last attempt would have no error to raise. It would need a new error category, a new
  failure-event shape and new observability mappings, where treating a rejection as `structured_output_invalid`
  reuses all of them.
- **A schedule keyed by reason,** with one schedule for output retries and another for transient ones. More
  general, but nothing calls for changing a transient retry's request, and doing so is the problem this
  proposal fixes. A transient schedule can be added later without breaking this design.
- **A per-call switch for the echo:** verbatim, truncated or omitted. The right echo depends on the failure,
  and one call can meet both a cut-off and a failed check, so any one setting is wrong for one of them. The
  builder already sees each failure.
- **Truncating a cut-off echo automatically.** The implementation would be choosing what text to send, which
  charter §3.1 principle 7 rules out.
- **Invoking the builder for a reply with no text,** now that it can supply its own `assistant` content or no
  re-ask. A builder written for today's contract returns a correction, and a correction can't be used without an
  output to echo, so the reply would need a rule of its own. A caller who wants a plain retry for an empty reply
  gets one through the classifier, as today.
- **Passing the backoff a count of transient retries,** so the first transient wait is always the base wait,
  whatever output retries came before. Closer to how an exponential backoff is meant to grow, but it gives the
  backoff's `attempt_index` a second meaning at the call level, while the record is shared with
  pipeline-utilities §6.1.
- **Do nothing.** Callers keep a wrapper and its multiplied budget for their own checks, and re-asks stay off
  wherever failures include cut-off loops.

## Open questions

1. Should a `structured_output_invalid` raised by the `accept` hook say so, for example with a field naming the
   rejection's source, `schema` or `accept`? A builder can tell the two apart only from the description's text.
   Neither the consumer's case nor the observability mappings need it so far.
2. What does the failure event carry when the `reask` builder or the `accept` hook raises? graph-engine §6's
   typed failure event carries a §7 error category, which such an exception does not have. When the hook
   raises, the span of the attempt it was judging is open in the same way: that attempt failed in no other
   way, so it has no category of its own to keep.

## Out of scope

- The attempt summary on the call's terminal event, the Langfuse rendering of a retried call, and the attempt
  fields on a token-budget breach. Proposal 0131 covers them.
- Measuring a re-ask's input without its echoed turns. A provider reports one `prompt_tokens` per request, so
  nothing can separate them. A shorter echo, which a pair allows, keeps a re-ask's input small.
