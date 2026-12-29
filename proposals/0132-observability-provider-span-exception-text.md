# 0132: Provider-Span Exception Text Under the Payload Flag

- **Status:** Accepted
- **Author:** Chris Colinsky
- **Created:** 2026-12-13
- **Accepted:** 2026-12-29
- **Targets:**
  - spec/observability/spec.md: modifies §4.2 (on a provider span, `disable_provider_payload` governs the
    exception event's message and stack trace; a failed provider span's status description is a
    classification, never the exception message; a failed LLM, embedding or rerank span carries its error
    category); modifies §5.5.4 (the flag gates `exception.message` and `exception.stacktrace` on the LLM,
    embedding, rerank and tool spans, replacing the "Langfuse-side only" paragraph); modifies §5.5.5 (a
    provider span's exception text, when the flag permits it, is capped like other payload, and the
    `record_exception` carve-out narrows to the other spans); modifies §5.5.11 (the tool span's `error.type`
    row); modifies §5.5, §5.5.8 and §5.5.13 (each span's attribute list gains the error category); modifies
    §6 and §8.4 (the owner-surface sentence in the payload-leak invariant and in
    *Exhaustive mapping*).
  - spec/llm-provider/spec.md: modifies §7 (a `structured_output_invalid` description the implementation
    writes SHOULD NOT quote values from the content).
  - spec/conformance-adapter/spec.md: modifies §5.8 (a span entry's `exception_event` sub-key).
- **Related:** 0059, 0063, 0118, 0119, 0126, 0130, 0131

## Summary

`disable_provider_payload` keeps a failed provider call's exception text out of Langfuse, but not out of the
OTel backend. There, a failed provider span records an exception event with the full message and stack trace,
and for a structured-output failure the message can quote the model's output. This proposal extends the flag
to that event on the four provider spans: LLM, embedding, rerank and tool. With the flag on, the event keeps
the exception type and drops the message and the stack trace. A provider span's status description becomes a
classification under every posture, and a message the flag permits is capped like other payload. The proposal
also asks that a `structured_output_invalid` description not quote values from the content.

## Motivation

Proposal 0118 extended `disable_provider_payload` to a failed provider call's `error_message`, and scoped that
gate to Langfuse on purpose. §5.5.4 says so:

> The gate is Langfuse-side only, because the OTel surface carries no `error_message` span attribute: on that
> side the exception reaches the backend through `record_exception` on openarmature's own span (§6), which
> this flag does not affect.

A downstream consumer runs both observers with the flags split. Payloads are on in Langfuse, where it keeps
prompts and completions, and off on the OTel observer, whose backend must never receive model text. A probe
through that configuration found model text on the OTel side anyway. A reply that parsed and then failed a
schema type check put the failing value in the LLM span's `exception.message`, whether or not the node caught
the failure. Any value check that fails after parsing does the same: a type, an enum, a length, a validator.
The embedding, rerank and tool spans record the same unconditional exception event, and one implementation
also writes the tool span's exception message into its status description.

The flag is per observer. On the OTel observer it states the operator's intent for that backend, and today
that intent holds for the payload attributes and not for the exception text that can repeat them. 0118's
reasoning carries over unchanged: the output attribute is gated, and the same content reaches the same
backend through the error channel.

Proposal 0126 adds pressure. A `structured_output_invalid` description now names every violation, each with
its location and the constraint that failed. It does not require quoting the offending value, but common
validators' own messages do.

## Detailed design

### observability §5.5.4: the flag reaches the provider spans' exception events

The paragraph quoted above, the last of the flag's 0118 paragraphs, is replaced:

> **Exception text on the OTel provider spans.** On the OTel observer, the flag also gates the exception text
> on a failed provider span: `exception.message` and `exception.stacktrace` on the exception event (§4.2) of
> an LLM, embedding, rerank or tool span, including each attempt's span under call-level retry. When `true`,
> the event carries `exception.type` and neither of the other two. When `false`, the event carries them as
> §4.2 states, the message as a MUST and the stack trace as a SHOULD, both subject to §5.5.5's cap. The stack
> trace is gated with the message because a rendered stack trace commonly repeats the message, and can print a
> chained cause's message too. `exception.type` is a classification, like `error_type`, and is not gated.
>
> The flag does not reach the exception event on any span other than those four. A graph-mechanism span, such
> as a node, subgraph or invocation span, records the application's own exception under §4.2.
>
> So under the default posture (`true`), neither backend receives a failed provider call's exception text
> when the node body catches the failure. Langfuse carries the error type and category, and the OTel provider
> span carries the exception type and, where the span has one, the category. A failure that leaves the node
> body can also reach the node span's exception record (§6), which this flag does not govern, even where
> middleware around the node then catches it.
>
> When the call emits a typed failure event, the message of the failure it reports stays there, in the
> `error_message` that graph-engine §6 makes always present. An attempt that call-level retry follows with
> another has no failure event of its own. Its exception goes to the retry configuration's `on_retry`
> callback (llm-provider §7.1).
>
> A caller who wants the message in a backend sets the flag to `false` on that backend's observer. The stack
> trace is available only on the OTel side, with the OTel observer's flag `false`: §8.4 does not allow one on a
> Langfuse observation.

The sentence about the node span says "can" because the spec does not settle what a node span records when
middleware, such as failure isolation, catches a failure the node body raised.

The default stays `true`. One flag then means the same thing on both backends, and the two observers'
defaults agree, since Langfuse already withholds the message by default.

### observability §4.2: provider spans

The exception-event paragraph ("When a span is set to `ERROR`, an OTel exception event MUST be recorded on the
span carrying the exception's class name and message ...") gains a closing sentence:

> The next paragraph is an exception to this rule: it withholds the message and the stack trace on a provider
> span when `disable_provider_payload` is `true`.

A new paragraph follows it:

> On a provider span (the LLM, embedding, rerank and tool spans of §5.5), `disable_provider_payload` governs
> the message and the stack trace (§5.5.4). With the flag `true`, the event MUST carry the exception's class
> name as `exception.type` and MUST NOT carry `exception.message` or `exception.stacktrace`. With the flag
> `false`, the rule above applies, and §5.5.5 caps the message and the stack trace.

OTel's exception convention requires `exception.message` only when `exception.type` is absent, so an event
that carries only the type is valid.

A second new paragraph follows:

> **Failed provider spans.** A failed provider span's status is `ERROR`. Its status description is a
> classification under every posture, and MUST NOT be the exception message. A failed LLM, embedding or
> rerank span MUST carry the error category its attempt failed with (llm-provider §7, retrieval-provider §7)
> as `openarmature.error.category`. Its status description MUST be that category, and MUST be omitted when
> the span carries none. On a tool span, which has no category (§5.5.12), the description MUST be the span's
> `error.type` value, and MUST be omitted when the span carries no `error.type`.

The category is the attempt's, not the call's: under call-level retry each attempt's span carries its own
(llm-provider §7.1). An attempt whose content validated before the `accept` hook raised had no failure of its
own, and its span carries no category. The rule for an omitted description covers that span if an
implementation marks it `ERROR`, and does not say whether it should.

For the LLM span this writes down what fixtures 124 and 131 already assert: the category as both the status
description and `openarmature.error.category`. The text has not said so for any provider span. Embedding and
rerank take the same rule, and no OTel fixture covers their failures yet. The attribute lists of the three
spans (§5.5's baseline list and the tables in §5.5.8 and §5.5.13) each gain an entry for
`openarmature.error.category` that points to this paragraph.

The status description is a classification under every posture, not only when the flag is on. §4.2 already
uses a category identifier as the description on the graph spans. With the message in one place, the
exception event, one rule gates it and one cap bounds it. Langfuse already forbids putting the message in
`statusMessage` in its place (§6), so the two backends match.

### observability §5.5.11: the tool span's `error.type` row

The row's last sentence, "Span status is ERROR (§4.2) with an OTel exception event carrying the exception
type + message (per §4.2)", becomes: "Span status is ERROR, with this value as the status description and an
OTel exception event under §4.2's provider-span rule."

### observability §5.5.5: a permitted message is capped

The paragraph that exempts the OTel `record_exception` path ("The OTel `record_exception` path is **not** such
a value ...") is replaced:

> A provider span's exception text is payload-classified (§5.5.4). When the flag permits `exception.message`
> and `exception.stacktrace` on a provider span's exception event, the OTel observer applies this contract to
> each as it writes the event. Neither is JSON-encoded, so the marker's presence is the truncation signal. The
> exception event on any other span is not payload-classified: §4.2 records it in full, and this contract does
> not reach it.

This is 0119's reasoning for the Langfuse `error_message`: classifying a value as payload for the gate and
exempting it from the cap would leave one payload channel with no size limit.

The paragraph before it counts two payload-classified values that have no span-attribute source. The count
now covers only the values a backend mapping writes, since the OTel observer caps the exception text itself.
Its `error_message` entry points to §4.2's exception event for where the OTel side carries the message.

### observability §6 and §8.4: the owner surface

§6's payload-leak invariant and §8.4's *Exhaustive mapping* rule both say that harvested detail Langfuse may
not carry "reaches consumers through the surface that owns it": the OTel span's exception record where the
error propagates, and otherwise the typed observer event. Each gains:

> A failed provider span's exception text follows the OTel observer's own `disable_provider_payload`
> (§5.5.4). Where that flag withholds it, the message reaches consumers through the typed failure event's
> `error_message` (graph-engine §6) when that event reports the same failure, and through `on_retry`
> (llm-provider §7.1) when call-level retry follows the failed attempt with another.

With both observers' flags on and the node body catching the failure, the message reaches neither backend. The
typed failure event still carries the message of the failure the call reports, so a caller can read it there,
log it, or turn the flag off on the observer whose backend should carry it. A call emits one terminal event, so
an attempt that a retry follows has no failure event. Its span was the only place a backend received its
message.

### llm-provider §7: descriptions don't quote the content

*What `error_message` describes* ends with "The wording around each location and constraint is
implementation-defined." It gains:

> A description the implementation writes **SHOULD NOT** quote values from the content. A violation's
> location and constraint identify it, and `output_content` carries the content for a reader that needs the
> value, such as a `reask` builder.

Where an implementation follows it, its `structured_output_invalid` descriptions carry no values from the
model's output on any surface, including a backend where the caller has turned the flag off to see failures.
It doesn't replace the gate: a provider error that quotes the request,
or a tool's own exception text, is outside it. It is a SHOULD because content that isn't well-formed JSON is
described by what made it malformed, and a description of that can name the offending token.

The rule covers descriptions the implementation writes. A rejection from the `accept` hook (0130) carries the
caller's own description, and an exception the hook or the `reask` builder raises carries the caller's own
message. This rule reaches neither.

### conformance-adapter §5.8: an `exception_event` sub-key

`exception_recorded: true` checks only that an exception event exists, so it cannot tell a gated event from an
ungated one. A span entry gains one sub-key:

| Sub-key | Asserts |
|---|---|
| `exception_event` | The span carries at least one OTel exception event, and the nested keys `attributes`, `attributes_absent`, `attributes_present` and `attribute_truncation` hold for every one of them, each with the meaning it has on a span entry. |

### Documentation

`docs/privacy-controls.md` describes an interim control: a span processor that drops `exception.message` and
`exception.stacktrace`. At acceptance that section describes the flag's new reach instead, and keeps the
processor for exception events on graph-mechanism spans.

## Conformance test impact

**New, observability 167** (`otel-provider-span-exception-text`), fourteen cases:

- The default posture: a structured-output failure whose reply carries a marker value. The LLM span is `ERROR`
  with the category as its status description and as `openarmature.error.category`, and its `exception_event`
  carries `exception.type` without `exception.message` or `exception.stacktrace`.
- The same failure with `disable_provider_payload: false`: `exception.message` is present.
- The flag `false` and a provider failure whose message exceeds a configured 256-byte cap: `exception.message`
  is truncated with the marker.
- The same capped failure, checking that a stack trace the implementation attaches is also truncated with the
  marker. §4.2 makes the stack trace a SHOULD, so a capability gates this case.
- An embedding failure and a rerank failure under the default posture: the exception type is present, the
  message and stack trace are absent, and the category is the status description and
  `openarmature.error.category`.
- An embedding, a rerank and a tool failure with the flag `false` and a message over a 256-byte cap:
  `exception.message` is truncated with the marker on each span.
- A tool failure under the default posture and with the flag `false`: the status description is the
  `error.type` value under both, the span carries no category, and the event's message is absent, then
  present.
- A provider failure with payload on in Langfuse and the OTel observer at its default: the Generation carries
  `error_message`, and the LLM span's exception event carries only the type.
- A provider failure under the default posture, asserting both spans it reaches: the node span's exception
  event keeps `exception.message`, since the flag does not reach graph-mechanism spans, and the LLM span's
  drops it.
- A call whose first attempt fails and whose re-ask succeeds, under the default posture: attempt 0's span is
  `ERROR` with its own category and a gated exception event, and attempt 1's span records no exception.

In every case that fails, the failure propagates out of the node. A provider span does not depend on what
happens to the failure afterwards, and no fixture directive has a node body catch one.

**Changed:** fixture 124's default-posture case, and both of fixture 131's cases, which run the default
posture, gain an `exception_event` asserting the exception type present and the message and stack trace
absent.

**llm-provider:** no new fixture, since a SHOULD NOT is not asserted. Every llm-provider fixture's
`error_message_mentions` was checked for a quoted value, and they name only locations, property names and type
names.

**conformance-adapter:** the `exception_event` sub-key above.

## Versioning

MINOR. Four changes are visible:

- **Under the default posture, a failed provider span's exception event loses its message and stack trace.** A
  caller who reads exception text in the OTel backend sets the flag to `false` on the OTel observer, which also
  emits the provider payload attributes there.
- **A tool span's status description is its `error.type` value**, in an implementation that wrote the message
  there.
- **With the flag `false`, a long provider-span exception message or stack trace is truncated** at the cap.
- **A failed embedding or rerank span carries `openarmature.error.category`**, with the category as its status
  description, in an implementation that did not write them.

An implementation that records the provider-span exception through an SDK helper that renders the message and
stack trace itself has to write the event's attributes directly, so it can omit or cap them.

## Alternatives considered

- **A separate flag for OTel exception text.** The two observers' payload flags would then mean different
  things. Its one use, exception text without payload on the OTel side, is served by the typed failure event.
- **Gate the message and keep the stack trace.** A rendered stack trace commonly repeats the message, so the
  text would still reach the backend.
- **Drop the exception event entirely under the flag.** The exception type is a classification, not harvested
  text. Keeping it tells one failure from another, most of all on a tool span, which has no category.
- **Gate the exception event on every span.** A graph-mechanism span records the application's own exception,
  and gating it would hide application failures by default. How a provider failure's text reaches a node
  span's record through exception chaining is the implementation's exception design.
- **Only the SHOULD NOT quote values rule.** It leaves a provider error that quotes the request, and a tool's
  own exception text, on the OTel span.
- **Gate the status description with the flag, rather than making it a classification.** The message would
  then sit in two fields, each needing the gate and the cap.
- **Leave a permitted message uncapped.** It would leave a payload channel with no bound the spec sets, which
  0119 ruled out for the Langfuse `error_message`.
- **Do nothing.** A caller whose OTel backend must not receive model text strips exception events with a span
  processor, and loses the exception type with them unless the processor is written with care.

## Open questions

1. Should the typed failure event carry a stack trace, so that a caught provider failure's trace has a surface
   under the default posture? Nobody has asked for one, and the flag can be turned off on the OTel observer.
2. Should a graph-engine §6 `attempts` record carry its attempt's exception message? The record carries the
   error category. Under the default posture, the message of an attempt that a retry follows goes only to the
   caller's `on_retry` callback and, for a structured-output failure, the `reask` builder. On the record it
   would also reach the Langfuse Generation's `call_attempts`, so it would need the payload flag there.

## Out of scope

- A node span's stack trace printing a chained provider exception. §4.2 has no rule on exception chaining, and
  what a node's exception chains is the implementation's design.
- The Langfuse side, which 0118 already gates.
- Recording exceptions as OTel log records. OTel's semantic conventions now mark the span-event form of
  exceptions as deprecated in favor of log records, with span events still the default. If openarmature moves
  to log records, the gate here applies to the log record's exception attributes, in that proposal.
