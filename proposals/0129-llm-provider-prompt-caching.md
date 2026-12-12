# 0129: Prompt Caching Across Providers

- **Status:** Accepted
- **Author:** Chris Colinsky
- **Created:** 2026-11-17
- **Accepted:** 2026-12-12
- **Targets:**
  - spec/llm-provider/spec.md: modifies §3 (a message MAY carry a `cache_breakpoint` marker, which lands on the
    last element the mapping sends for the message that can carry it; markers on one element make one
    breakpoint, which takes a lifetime class when any marker has one, and `long` over `short`; a marker with
    nowhere to land sends nothing; a marker whose `ttl` is present, not `null`, and not `"short"` or
    `"long"` is rejected before sending, and a `null` marker or `ttl` counts as absent); modifies §3.1.1
    and §3.1.2 (a text or image block MAY carry the marker, under the same `ttl` rule); modifies §4 (a
    `Tool` MAY carry the marker, under the same `ttl` rule); modifies §6 (a new declared `RuntimeConfig`
    field `prompt_cache`, rejected before sending when a present, non-null `ttl` is not `"short"` or
    `"long"` or a present, non-null `automatic` is not a boolean, and not rejected by a mapping that cannot
    honor a well-formed one; the two portable TTL classes; `usage.prompt_tokens`
    counts every input token, cached and
    written included, in every mapping; the `usage` row no longer ties `cache_creation_tokens` to explicit
    cache-control providers; a new optional `usage.cache_creation_long_ttl_tokens` counts the cache writes
    made with the `long` class; clause (b) manages a field only while the mapping produces it); modifies §7
    (*Malformed usage counter*'s derived-value rule covers a derived `prompt_tokens`); modifies §8.1.1
    (`prompt_cache` realizes as `prompt_cache_options`, a managed field; `automatic: true` sends nothing,
    `ttl: "short"` sends `ttl: "30m"`, and the `long` class reaches only the breakpoints; a server without
    the feature may reject what is sent; a marker realizes as `prompt_cache_breakpoint` on a content part,
    and a marked message with non-empty string content goes out as a one-part array; the assistant rows
    say an `assistant` message's surviving text blocks join in order with no separator, and one on which a
    breakpoint lands sends one text part per text block instead; a message
    marker goes on the message's last content part; a marker on a `Tool` has no wire form; *Declared-field
    realizations* says managed while the mapping produces the field); modifies §8.1.1.1 (a marked block's
    entry carries `prompt_cache_breakpoint`); modifies §8.1.2
    (`usage.cache_creation_tokens` ← `prompt_tokens_details.cache_write_tokens`); modifies §8.1.5.1 (on this
    mapping, when the caller marked a system message, the schema directive goes in a system message of its
    own directly after the last marked one, an exception to the placement the fallback otherwise leaves to
    the implementation); modifies §8.2.1 (`prompt_cache.automatic`
    realizes as the top-level `cache_control`, a managed field; a marker realizes as `cache_control` on the
    marked tool or block, or on a marked message's last block that can carry it, `tool_use` blocks included;
    a marked `system` message sends `system` as one text block per system message; a request whose marker
    entries, plus one for `automatic: true`, exceed four is rejected before sending, and an extras top-level
    `cache_control` is not counted; *Declared-field realizations* as in §8.1.1); modifies
    §8.2.1.1 (a marked message with non-empty string content sends it as a text block, and a marked
    block's entry carries `cache_control`); modifies
    §8.2.2 (`usage` counts cache reads and writes in `prompt_tokens` and maps them to `cached_tokens` and
    `cache_creation_tokens`, and the one-hour writes to `cache_creation_long_ttl_tokens`, replacing the
    cache-token note; a `null` cache counter counts as not carried); modifies §8.2.5.1 (the
    prompt-augmentation directive never goes into a marked block or message; when the caller marked a
    system message, it goes in a text block of its own at the end of the `system` array, and when the place
    it would go is inside a marked message, it goes in `system`); modifies §8.2.6 (a `null` counter in
    `message_delta`, `input_tokens` included, replaces nothing); modifies §8.3.1 (Gemini sends nothing for
    `prompt_cache` or a marker; *Declared-field realizations* as in §8.1.1); modifies §8.3.5.1 (a marker
    does not change the fallback's request, and §8.1.5.1's placement rule for a marked system message is
    §8.1's own); modifies §8.3.2
    (its cache fields are no longer called implicit-cache fields); modifies §10 (adds the out-of-scope
    items below)
  - spec/observability/spec.md: modifies §3.4 (reserves `cache_breakpoints`); modifies §5.5.3.1 (the
    cache-creation attribute's description no longer limits it to explicit cache-control providers; adds
    `openarmature.llm.cache_creation.long_ttl.input_tokens`); adds §5.5.16 (the span records the caller's
    `prompt_cache` settings, leaving out a malformed one, and where its markers sit); modifies §5.5.7 (the
    typed event carries both);
    modifies §8.2 (the Generation's field list names `usageDetails`, not `usage`); modifies §8.4.3 (the
    Generation's usage is sent as `usageDetails`, never `usage`, and its rows read `generation.usageDetails`;
    it reports cache reads and writes as their own keys, `input_cache_read`, `input_cache_creation` and, for
    long-lifetime writes, `input_cache_creation_1h`, and `input` leaves them out; `total` is the provider's
    total, not a sum; the cache settings map to `generation.modelParameters` and the marker locators to
    `generation.metadata`); modifies §8.7 (`usageDetails` replaces `usage`, and `metadata.cache_breakpoints`
    joins, in its list of the fields it emits regardless of the payload flag); modifies §8.10 (the cost bullet names Langfuse's `usageDetails`
    map, not its `usage` shape)
  - spec/retrieval-provider/spec.md: modifies §10 (its restatement of clause (b) says managed while the
    mapping produces the field, as llm-provider §6 now does)
  - spec/prompt-management/spec.md: modifies §3 (`SamplingConfig` leaves out `prompt_cache`, which a caller
    sets on the call) and §12 (the `RuntimeConfig` wiring mirrors the sampling fields, not `RuntimeConfig`
    exactly)
  - spec/harness-chat/spec.md: modifies §3 (the `ChatMessage` table lists `cache_breakpoint`, which a
    `ChatMessage` carries as it mirrors llm-provider §3 unchanged)
  - spec/graph-engine/spec.md: modifies §6 (`LlmCompletionEvent` and `LlmFailedEvent` gain `prompt_cache`,
    which leaves out a malformed subfield, and `cache_breakpoints`; the `input_messages` row leaves the marker out; the `usage` row names
    `cache_creation_long_ttl_tokens`)
  - spec/conformance-adapter/spec.md: modifies §5.1 (defines the `tools` key observability fixtures
    already pass to `calls_llm`); modifies §5.5 (the observability `mock_llm` mapping form takes
    `mapping: openai | anthropic`, so a fixture can drive the §8.2 wire; an event's `prompt_cache` is an
    exact position); modifies §5.11 (its *Mock capabilities* list of the fixtures that use each flag gains
    118 for `supports_native_response_format`, and 109 and 101, which it omitted, for
    `supports_native_structured_output`); modifies
    §5.16 (adds `expected_wire_request_at`, which asserts single elements of a
    request body by path, and its count-agreement rule names it); modifies §8.4 (lists `prompt_cache`, and
    the elements `expected_wire_request_at` reaches, among the exact positions)
  - docs/compatibility.md: the *OpenAI Chat Completions API*, *Anthropic Messages API*, *Anthropic
    streaming* and *Google Gemini API* rows record the prompt-caching facts under *Vendor facts*, and the
    *Langfuse SDK* row records the usage-bucket rule, the key names and the `usageDetails` field, each
    re-verified for the accept
  - docs/conformance.md: the §5.5 row names the `mock_llm` `mapping` key, and the §5.16 row names
    `expected_wire_request_at`
  - spec/llm-provider/conformance/001-basic-completion.yaml (its harness note's list of the §5.16 wire
    assertions names `expected_wire_request_at`, and the note says a `calls:` document's root mock responses
    serve every call's requests in call order, a call rejected before sending consuming none)
  - spec/llm-provider/conformance/075-managed-declared-scalar-collision.{yaml,md} (its header, case
    description and md say clause (b) manages a field while the mapping produces it)
  - spec/llm-provider/conformance/084-anthropic-stream-text.{yaml,md} (its usage now reports
    `cached_tokens: 0` and `cache_creation_tokens: 0`; its header, and its md's *Cases* paragraph,
    sections-exercised bullet and failure list, no longer say the cache counts stay unpromoted)
  - spec/llm-provider/conformance/090-gemini-stream-text-usage.{yaml,md} (its `usage_absent_keys` lists
    `cache_creation_long_ttl_tokens`, and its md says so)
  - spec/llm-provider/conformance/032-runtime-config-declared-fields-and-null-skip.{yaml,md} and
    048-gemini-runtime-config-mapping.{yaml,md}, spec/observability/conformance/
    025-otel-llm-request-params-extended.{yaml,md} and spec/prompt-management/conformance/
    013-prompt-sampling-from-backend.md (their notes name the seven declared sampling fields, since
    `RuntimeConfig` now declares eight)
  - spec/llm-provider/conformance/108 to 118 (new)
  - spec/retrieval-provider/conformance/052-embed-openai-dimensions-collision.md and
    054-embed-cohere-declared-field-collisions.md (their notes say clause (b) manages a field while the
    mapping produces it)
  - spec/observability/conformance/023-langfuse-generation-rendering.{yaml,md},
    117-otel-langfuse-atomic-under-stream.yaml,
    123-langfuse-failed-generation-renders-output-usage-finish-reason.{yaml,md} and
    155-langfuse-token-budget-exceeded-flag-on-failure.yaml (their Generation usage assertions move from
    `usage` to `usageDetails`, and the headers, case descriptions and named predicates that name the field
    follow)
  - spec/observability/conformance/147-otel-null-counter-reaches-no-span-histogram-or-budget.md (its
    pointer to 148 names `generation.usageDetails.input`)
  - spec/observability/conformance/028-caller-metadata-namespace-rejection.{yaml,md} (adds
    `rejects_reserved_oa_name_cache_breakpoints`; the md's case numbering takes the new case)
  - spec/observability/conformance/040-llm-cache-attribute-emission.{yaml,md} and
    042-llm-cache-attribute-reported-zero.{yaml,md} (their notes, and 040's
    `cache_creation_attribute_absent_for_openai_compatible` predicate, now say the mock reports no
    `cache_write_tokens`, not that §8.1.2 leaves the field absent)
  - spec/observability/conformance/061-llm-completion-event-output-content-populated.yaml (its `tools`
    entry moves from OpenAI's wire shape to §4 fields, with a `description`)
  - spec/observability/conformance/148-langfuse-generation-usage-omits-input-on-null-counter.{yaml,md}
    (asserts `usageDetails` and `usageDetails_absent_keys`; its header, comments, case description and md
    no longer call the Generation's usage a fixed record, and its named predicates read `usageDetails`)
  - spec/observability/conformance/022-langfuse-basic-trace.yaml (its harness note's `mock_llm` entry points
    at conformance-adapter §5.5 for the mapping form)
  - spec/observability/conformance/162 and 163 (new)
- **Related:** 0047 (the implicit-cache usage fields and wire-byte stability this extends), 0037 (§8.2), 0038
  (§8.3), 0108 (the managed-field rule the new wire fields follow), 0128 (§8.2.6 merges the cache counts a
  stream carries)

## Summary

Callers get one way to turn on prompt caching and to mark where a cached prefix ends, on every mapping. A
new declared `RuntimeConfig` field, `prompt_cache: {automatic?, ttl?}`, turns automatic caching on or off
and picks a lifetime. A `cache_breakpoint` marker on a message, a text or image block, or a tool marks the
end of a prefix to cache. Anthropic and OpenAI send both. Gemini caches by itself and sends neither. The
Anthropic mapping also fixes `usage.prompt_tokens`, which today leaves out every cached token, and reports
how many of its cache writes used the longer, more expensive lifetime. The Langfuse mapping reports cache
reads and writes as their own usage keys, so Langfuse prices them at their own rates. Traces record the
caller's cache settings and where its markers sit.

## Motivation

Caching is the main cost lever on long prompts. A system prompt, tool definitions or a document that
repeats on every call is billed at a fraction of the input price when it is read from the cache. 0047 made
OA's wire bytes stable so that automatic caches hit, and added `usage.cached_tokens` and
`usage.cache_creation_tokens`. It left explicit caching out.

That leaves four gaps.

1. **Anthropic caches nothing unless asked.** Its automatic caching needs a top-level `cache_control` in the
   request, and a cache breakpoint needs `cache_control` on a block. Today a caller can send the top-level
   field through extras, but has no way to put a breakpoint on a block.
2. **OpenAI now offers explicit breakpoints on Chat Completions.** The API reference adds
   `prompt_cache_breakpoint` on content parts and `prompt_cache_options` on the request, for `gpt-5.6` and
   later. OA has no way to send either.
3. **Anthropic's `prompt_tokens` is wrong whenever caching is on.** Anthropic's `input_tokens` counts only
   the tokens after the last breakpoint. Its total input is `input_tokens + cache_read_input_tokens +
   cache_creation_input_tokens`. §8.2.2 maps `prompt_tokens` from `input_tokens` alone, so token budgets,
   metrics and Langfuse cost undercount by the cached prefix. OpenAI's `prompt_tokens` and Gemini's
   `promptTokenCount` already include cached tokens. Anthropic is the one mapping that does not.
4. **Langfuse prices cached tokens at the full input rate.** Langfuse counts each usage key as its own
   bucket and prices each at its own rate. The observability §8.4.3 mapping sends `prompt_tokens` as
   `input` and sends no cache keys, so for an OpenAI or Gemini call that hits the cache, Langfuse prices
   the cached tokens as ordinary input and overstates the cost. Fixing gap 3 alone would bring the same
   error to Anthropic.

A portable surface lets a caller write the cache layout once and keep it when they switch providers.

## Detailed design

### llm-provider §6: the `prompt_cache` field

`RuntimeConfig` gains one declared field:

| Field | Description |
|---|---|
| `prompt_cache` | Record, optional. `{automatic?: bool, ttl?: "short" \| "long"}`. Prompt-caching settings for the call. `automatic` turns on (`true`) or off (`false`) the provider's automatic caching, which places one breakpoint at the end of the cacheable prompt and moves it forward as a conversation grows. `ttl` is the lifetime of the cache entries the call writes, as one of two portable classes; each §8.X mapping names the vendor value each class maps to. Each subfield follows the null-skip rule: an absent subfield sends nothing, and the provider's own default applies. |

A mapping whose provider has no such setting sends nothing for the field, as §8.3 does. The field is a
cost setting: it does not change what the model answers, so a mapping that cannot honor a well-formed
`prompt_cache` MUST NOT reject it. A malformed one is rejected before sending (*Malformed settings*, below).

**Managed while produced.** §6 *Managed-field collision* manages a clause (b) field "only while the mapping
is producing it", then glosses that as "while the declared field is set", and frees the field when the
declared field is absent. A `prompt_cache` can be set and still produce no wire key, as `{ttl: "long"}` does
under §8.1. So the gloss goes, and the absent branch widens: when the mapping emits no such key, because the
declared field is absent or because its value produces none, the field is not managed and a colliding
extras key rides untouched. §6's carve-out for a field whose value is always determined, such as `stream`,
covers both branches: such a field is managed on every call, including a call whose value produces no key,
so an extras `stream: true` on a call without `stream` is still rejected, as §8.2.1 and fixture 078 already
require. The *Declared-field realizations* paragraphs of §8.1.1, §8.2.1 and §8.3.1 each call their fields
"managed while the caller sets it", and each becomes "managed while the mapping produces it".
retrieval-provider §10 restates the rule for its own realizations, with the same "while the declared field
is set" gloss, and TEI's `prompt_name` is a realization that can be set and not produced (its §8.1, on the
client-side prefix path). Its restatement changes the same way, and so does retrieval fixture 054's md,
which quotes the gloss as §6's rule.

**TTL classes.** `short` and `long` stand for each vendor's two documented lifetimes:

| | `short` | `long` |
|---|---|---|
| §8.1 OpenAI | `"30m"` | `"12h"` on a breakpoint; not sent on the request |
| §8.2 Anthropic | `"5m"` | `"1h"` |
| §8.3 Gemini | (not sent) | (not sent) |

The vendors' lifetimes do not overlap, so a duration field would need rounding rules that differ by vendor.
Two classes give a caller the choice that matters, a cheap short cache or a longer one, and keep the wire
values exact.

### llm-provider §3, §3.1.1, §3.1.2 and §4: the `cache_breakpoint` marker

A message, a text block, an image block and a `Tool` each gain an optional field:

| Field | Description |
|---|---|
| `cache_breakpoint` | Record, optional. `{ttl?: "short" \| "long"}`. Marks the end of a prompt prefix the provider should cache: everything in the request up to and including the marked element. `ttl` is this breakpoint's lifetime class (§6); when absent, the call's `prompt_cache.ttl` applies, and when that is absent too, the provider's default. |

A thinking or redacted-thinking block has no marker field: no provider caches one directly, and both are
replayed exactly as received.

**Where a message marker lands.** A marker on a message MUST go on the last element the mapping sends for
that message that can carry a breakpoint, after any strip and drop the mapping applies (§3.1.7). Each §8.X
mapping names those elements: on §8.2 they include the message's `tool_use` blocks and exclude its thinking and
redacted-thinking blocks, and on §8.1 they are the message's content parts, which tool calls are not.
When the message sends no such element, as a tool-call-only message under §8.1 or a thinking-only message
under §8.2, the mapping sends nothing for the marker.

**Markers on one element.** Two markers can land on the same wire element, as when a marked message's
last block is marked too. Markers that land on one element MUST make one breakpoint there. A marker's
lifetime class is its own `ttl`, else the call's `prompt_cache.ttl`, and a marker with neither has none.
The breakpoint MUST carry the longest class any of its markers has, and none when none has one, so the
provider's default applies. So `long` beats `short`, and either beats no class. A long-lived entry also
serves reads within the short lifetime, so both markers are honored, and taking `short` would shorten a
cache a marker asked to keep.

**A marker that lands nowhere.** A marker affects cost only, so a mapping MUST NOT reject a request because
a marker has nowhere to go on its wire, as §6 rules for `prompt_cache`. A marker on a `Tool` under §8.1, on
a message as above, or on a block the mapping drops, such as an empty signed text block under §3.1.7, sends
nothing. The request is otherwise sent as the same request unmarked would be, and the span still records
the marker's locator (observability §5.5.16).

The marker is request-side only. A mapping MUST NOT set it on a `Response`.

**Malformed settings.** A `ttl`, on a marker or on `prompt_cache`, that is present and not `null` MUST be
`"short"` or `"long"`, and a `prompt_cache.automatic` that is present and not `null` MUST be a boolean. A
`null` counts as absent, as §6's null-skip rule has it for declared fields: a `null` `ttl` or `automatic`
is as if unset, and a `null` `cache_breakpoint` is no marker. A call that breaks either rule MUST be
rejected at pre-send validation with `provider_invalid_request` (§7), as an image block's out-of-range
`detail` is (fixture 019). §3 *Validation timing* covers message shape only, so the rule is stated where
each field is defined: in §3, §3.1.1 and §3.1.2 for a marker on a message or block, in §4 for a marker on
a `Tool`, and in §6 for `prompt_cache`. The rejected call's typed event still records its other settings,
without the malformed value, and so does its span when one is emitted (observability §5.5.16). This
proposal adds no rule for an unknown subkey, or for a marker or `prompt_cache` that is neither a record nor
`null`, and leaves both unspecified.

The marker belongs to the request the caller builds. Beyond a malformed `ttl`, it does not change §3's
validation: a message with a well-formed marker is valid exactly when the same message unmarked is. The
one other pre-send rejection a marker can cause is §8.2's four-breakpoint limit. The managed-field rules
can still reject an extras key that conflicts with a field `prompt_cache` produces (§8.1, §8.2), as for
any declared field.

The marker is not payload. Observability §5.5.1 serializes a message and its blocks by closed field lists,
which already leave it out. The typed event's `input_messages` row (graph-engine §6) gains the same
rule: its records MUST NOT carry the marker on a message or a block. So neither payload surface changes
when a message is marked, and the positions are recorded by `cache_breakpoints` (§5.5.16, below).

### llm-provider §6: `usage.prompt_tokens`

The §6 `usage` description gains two sentences:

> `prompt_tokens` counts every input token the call sent, including tokens read from a cache and tokens
> written to one. `cached_tokens` and `cache_creation_tokens` break out those two parts, so each is at most
> `prompt_tokens`.

Both cache fields cover a read or write under any caching mode. The §6 `usage` row describes
`cache_creation_tokens` as "typically populated by providers with explicit cache-control surfaces; absent
or `0` otherwise". That parenthetical becomes "populated when the provider reports a cache-write count;
absent when it does not", matching observability §5.5.3.1 (below), since OpenAI now reports writes under its
implicit mode. §8.3.2 still calls the two fields "the §6 implicit-cache fields" and says explicit caches are "out of scope for" them; both phrases go, and its
reason for leaving `cache_creation_tokens` absent becomes that Gemini's `usageMetadata` reports no
cache-write count.

The record gains one optional field, `cache_creation_long_ttl_tokens`:

> `cache_creation_long_ttl_tokens` is the part of `cache_creation_tokens` written with the `long` lifetime
> class, so it is at most `cache_creation_tokens`. It is absent when the provider does not report its cache
> writes by lifetime, and `0` is a reported zero. A malformed value is not reported (§7 *Malformed usage
> counter*).

Both bounds describe a consistent provider report, and the row says so:

> These bounds hold for a consistent provider report. A mapping does not clamp, adjust or reject a
> well-formed counter because the provider's counts break one; observability §8.4.3 says what the Langfuse
> mapping does with such counts.

A long-lived write costs more than a short one: 2× the input price against 1.25× on Anthropic, and 2.5×
against 1.25× on OpenAI. A total alone cannot be priced, so a cost tool needs the split. One field is enough,
since the short part is the total less the long part.

### llm-provider §8.1: OpenAI

**`prompt_cache`.** The field realizes as the request-body object `prompt_cache_options`:

| `prompt_cache` subfield | `prompt_cache_options` key |
|---|---|
| `automatic: true` | (not sent) |
| `automatic: false` | `mode: "explicit"` |
| `ttl: "short"` | `ttl: "30m"` |
| `ttl: "long"` | (not sent) |

The mapping sends `prompt_cache_options` only when the subfields produce at least one key, and then with
only those keys. `automatic: true` asks for OpenAI's default, implicit caching, so it sends nothing, and a
call that sets only it sends the same request as one with no `prompt_cache`. Under `mode: "explicit"`
OpenAI caches only at the request's breakpoints, so a call with `automatic: false` and no markers is not
cached.

**Servers without the feature.** OpenAI documents `prompt_cache_options` and `prompt_cache_breakpoint` for
`gpt-5.6` and later. The mapping sends what the caller asked for whatever the bound model: `mode:
"explicit"`, `ttl: "30m"` and each marker's breakpoint go to the server as written. A server that does not
accept them, an older OpenAI model or an OpenAI-compatible server, may reject the request, which maps by
§8.1.3. The mapping itself MUST NOT reject them (§6). A caller whose config serves several providers can
set `automatic: true` freely, since §8.1 sends nothing for it.

`ttl: "short"` is different. `automatic: true` asks for OpenAI's default behavior, so sending nothing is
what it asks for. `ttl: "short"` asks for a lifetime, so the mapping sends the value it names. `"30m"` is
OpenAI's current default, but sending it keeps the lifetime the caller chose if that default changes, and
§8.2 likewise sends `"5m"` for `short`, which is Anthropic's default. Of the `prompt_cache`
settings, only `automatic: true` and `ttl: "long"` are therefore safe in a config shared with a server that
rejects `prompt_cache_options`; a marker's breakpoint is sent whatever the server.

**The `long` class.** Chat Completions accepts only `"30m"` for the request-level `ttl`, while a
breakpoint's `ttl` accepts `"12h"`. So `long` reaches the breakpoints only: a marker with no `ttl` of its
own takes `"12h"` from the call (*The marker*, below), and `{ttl: "long"}` alone sends no
`prompt_cache_options`. OpenAI's automatic breakpoint keeps its 30-minute default, so a call with
`automatic: true`, `ttl: "long"` and no markers sends no `prompt_cache_options` and writes 30-minute
entries.

`prompt_cache_options` is a **conditionally managed, non-additive** field (§6 *Managed-field collision*,
clause (b)): while the mapping produces it, an extras `prompt_cache_options` equal to the produced object
is a no-op and a conflicting one is rejected before sending. While the mapping does not produce it, as when
`prompt_cache` is absent or is `{automatic: true}`, an extras `prompt_cache_options` rides untouched. So do `prompt_cache_key` and the deprecated
`prompt_cache_retention`, which older models still use; neither is managed.

**The marker.** A marked text or image block maps to its OpenAI content part with
`prompt_cache_breakpoint: {mode: "explicit", ttl?}` added, `ttl` from the marker or the call by the §6
table. A marked message whose `content` is a non-empty string goes out with its content as a one-element
array, `[{type: "text", text: <content>, prompt_cache_breakpoint: {...}}]`; an unmarked message keeps the
string form. This applies to every role whose OpenAI form accepts a text part: `system`, `user`, `assistant`
and `tool`. Empty or absent content adds no part. A marked message whose `content` is a list of blocks takes
the breakpoint on its last content part after the §8.1.1 thinking strip and the §3.1.7 drop. Tool calls are
not content parts, so a marked tool-call-only `assistant` message, with empty or absent content, or one the
strip leaves with tool calls and no part, sends nothing for the marker (§3 *A marker that lands nowhere*).
A marker on a `Tool` has no OpenAI wire form and sends nothing.

**Marked assistant messages.** §8.1.1's assistant rows say only that `content` becomes OpenAI's `content`,
and no text or fixture fixes how several surviving text blocks become one string. The rows gain that rule: when at least
one text block survives the strip and drop, the surviving blocks join in order into one string, with no
separator, since a provider that splits one reply into several blocks wrote no characters between them.
When none survives, the content goes out as §8.1.1 sends it today. Joined, every marker on the message
would land at the end of the whole text, past the point a marker on an earlier block names. So when at
least one breakpoint lands on the message by the rules above, the assistant rows send its content as an
array instead: one text part per surviving text block, in order, each breakpoint on the part it lands on.
When none lands, as when the only marker sits on a block the drop removes or no text block is left, the
message goes out as it would unmarked. An unmarked `assistant` message keeps the joined string.

OpenAI writes at most four breakpoints per request. With more, it keeps the latest ones, so the mapping
MUST send every breakpoint its markers make (§3) and MUST NOT reject a request for carrying more than four.

**The prompt-augmentation fallback.** §8.1.5.1 adds its schema directive by appending a system message or
by extending the existing system message's content, and leaves the choice to the implementation. On this
mapping, when the caller marked a system message, the directive MUST go in a system message of its own,
directly after the last system message the caller marked. So it never extends a marked system message or
comes before one, and the prefix each marked system message caches is the one the caller built. The
caller's messages keep their order and go out as they would without the fallback. With no marked system
message, the directive goes where §8.1.5.1 allows today. §8.2.5.1 gets a rule of its own (below).
§8.3.5.1 follows §8.1.5.1's pattern but does not take this rule, since §8.3 sends nothing for a marker.

**Usage.** §8.1.2's `usage.cache_creation_tokens` row changes from "left absent" to:

> `usage.cache_creation_tokens` ← `usage.prompt_tokens_details.cache_write_tokens` when present, with the
> same reported-zero and absent semantics as `cached_tokens`.

`prompt_tokens` maps as today; OpenAI's count already includes cached and written tokens. Chat Completions
usage does not split cache writes by lifetime, so `usage.cache_creation_long_ttl_tokens` is left absent.

### llm-provider §8.2: Anthropic

**`prompt_cache`.** `automatic: true` realizes as the top-level request field
`cache_control: {type: "ephemeral", ttl?}`, `ttl` from `prompt_cache.ttl` by the §6 table. `automatic:
false` and an absent `automatic` send no top-level `cache_control`; Anthropic does not cache automatically
by default. A `ttl` with no `automatic: true` sends nothing at the top level, and serves as the default
lifetime for markers.

The top-level `cache_control` is a **conditionally managed, non-additive** field, under the same rule as
§8.1's `prompt_cache_options`. While `automatic` is not `true`, an extras `cache_control` rides untouched.

**The marker.** A marker realizes as `cache_control: {type: "ephemeral", ttl?}` on the wire element it
marks:

| Marked element | Where `cache_control` goes |
|---|---|
| `Tool` | its `tools` entry |
| text or image block | its content block (§8.2.1.1) |
| `user` or `assistant` message | the last block of the message's wire content that can carry it (below) |
| `tool` message | its `tool_result` block (§8.2.1.2) |
| `system` message | its own block in the `system` array (below) |

**Marked user and assistant messages.** A message's wire content is its content blocks after the §3.1.7
strip and drop, followed by one `tool_use` block per tool call (§8.2.1.1). A marked message whose content is
a non-empty string goes out with that string as a one-element text-block array, so there is a block to
mark; an unmarked message keeps the string form. Empty or absent content adds no block, since an
empty unsigned text block is invalid (§3.1.1). `cache_control` goes on the last block of the wire content,
skipping thinking and redacted-thinking blocks, which cannot carry it. So a marked assistant message with
tool calls caches through its last `tool_use` block, whatever its content holds. A marked message with no
block left to carry it, an assistant message holding only thinking blocks, sends nothing for the marker
(§3 *A marker that lands nowhere*).

**Marked system messages.** When any `system` message carries the marker, the `system` field goes out as
an array with one text block per system message, in order. Each block holds that message's text, and the
block of every system message but the last ends with `\n\n`, so the blocks' texts concatenate to the string
§8.2.1 *System extraction* sends today. A block the prompt-augmentation fallback adds after them (below)
does not change this. `cache_control` goes on the block of each marked message. With no marked system
message, `system` keeps the string form, so an unmarked request's wire bytes do not change.

One block per message keeps each breakpoint where the caller put it. A single joined block would move the
breakpoint to the end of the last system message, so a fixed system prompt that is marked and followed by
a system message that changes per call would write a new cache entry on every call and never read one.

§8.2.5.1's prompt-augmentation fallback adds a schema directive to the `system` field or the message list.
The directive MUST NOT go into a block or message the caller marked. When the caller marked a system
message, the directive MUST go in a text block of its own at the end of the `system` array, after the
caller's blocks, with no `cache_control`. So it never goes into a caller's block or comes before a marked
one. That block's text SHOULD begin with `\n\n`, the separator between the caller's blocks, so the
directive does not run into the last system message's text. When the place the directive would otherwise
go is inside a marked message, as when an implementation that extends the last message finds a marked
`user` message there, it MUST go in `system`, which every request can carry. A directive in a message of
its own after a marked message is not inside it, so this rule does not move it. The elements the caller
marked then go out as they would without the fallback, and the prefix a marked system message caches is
the one the caller built. §8.1.5.1 gets a rule of its own (above).

**The breakpoint limit.** Anthropic accepts at most four breakpoints per request, and automatic caching
takes one of them. The mapping counts the `cache_control` entries it would send for markers, plus one when
`prompt_cache.automatic` is `true`, and MUST reject a request whose count exceeds four before sending, with
`provider_invalid_request`. A top-level `cache_control` supplied through extras is not counted: the mapping
does not interpret an extras value, and Anthropic decides what it does with it. The count is of entries,
not markers: markers merged onto one element count once, and a marker that lands nowhere counts zero.
Anthropic's other limits stay with Anthropic and map by §8.2.3, among them its rule that a longer-lived
breakpoint precede a shorter one and its rule that, with automatic caching, an explicit breakpoint on the
last block carry the automatic one's `ttl`.

**Usage.** §8.2.2's `usage` bullet changes to:

> - `usage.prompt_tokens` ← `input_tokens` + `cache_read_input_tokens` + `cache_creation_input_tokens`. A
>   cache counter the response does not carry adds nothing. A counter that is present but malformed makes
>   `prompt_tokens`, and so `total_tokens`, not reported (§7 *Malformed usage counter*).
> - `usage.cached_tokens` ← `cache_read_input_tokens`, and `usage.cache_creation_tokens` ←
>   `cache_creation_input_tokens`, each when present; `0` is a reported zero.
> - Anthropic types both cache counters as a number or `null`. A cache counter whose value is `null` is
>   treated as not carried: it adds nothing to `prompt_tokens` and leaves its §6 field absent.
> - `usage.cache_creation_long_ttl_tokens` ← `cache_creation.ephemeral_1h_input_tokens` when present;
>   absent when it or the `cache_creation` object is absent or `null`.
> - `usage.completion_tokens` ← `output_tokens`, and `usage.total_tokens` ← `prompt_tokens` +
>   `completion_tokens`, as today.

The cache-token note that leaves both cache fields absent is removed. On a streamed call the counts come
from the usage §8.2.6 merges. `message_start` carries the cache counters and the `cache_creation` object,
and `message_delta` usage carries no `cache_creation` object, so the merge keeps the one `message_start`
sent. §8.2.6's merge gains the `null` rule: a `message_delta` counter whose value is `null` is not carried,
so it does not replace the count `message_start` sent. The rule covers `input_tokens` as well as the two
cache counters, since `message_delta` usage types all three as nullable; `output_tokens` is always a
number. Without it, a `null` `input_tokens` would leave `prompt_tokens`, and so `total_tokens`, not
reported.

**§7.** *Malformed usage counter* says a derived total whose addend is not reported is itself not reported.
It gains a sentence for the derived `prompt_tokens`: the same holds, except that a §8.2 cache counter the
response does not carry adds nothing. Anthropic's responses normally carry both counters, as `0` when
nothing was cached, but a server or proxy that leaves them out still sends a usable input count. A malformed cache
counter still makes `prompt_tokens` not reported, and a mapping MUST NOT substitute `input_tokens` alone.

### llm-provider §8.3: Gemini

Gemini caches implicitly on its 2.5 and later models and has no request field to turn that on, off, or
give it a lifetime. Its explicit cache is a separate resource the caller creates and then references, out
of scope here. The §8.3 mapping therefore sends nothing for `prompt_cache` and nothing for a marker, and
says so in §8.3.1. Nor does a marker change the request §8.3.5.1's prompt-augmentation fallback sends: the
placement rule §8.1 adds for a marked system message is §8.1's own, and §8.3.5.1 says so. Its usage
mapping is unchanged.

### observability §5.5.3.1

The two cache attributes keep their names and sources. Two phrases in their descriptions no longer hold:

- The cache-read attribute's absence example, "any provider with no implicit-cache reporting", becomes "any
  provider with no cache reporting".
- The cache-creation attribute is described as "populated primarily by providers with explicit
  cache-control surfaces" and "absent for providers that only report implicit cache reads". OpenAI now
  reports writes made under its implicit mode. The description becomes: populated when the provider
  reports a cache-write count, as §8.1 and §8.2 do, and absent when it does not, as §8.3 does.

A third attribute joins them:

- `openarmature.llm.cache_creation.long_ttl.input_tokens`: int, optional. Sourced from
  `Response.usage.cache_creation_long_ttl_tokens`: the part of the cache-creation count written with the
  `long` lifetime class. Emitted only when the §6 field is populated; absent otherwise. It follows the same
  `disable_genai_semconv` opt-out as the other two.

No upstream OTel attribute splits cache writes by lifetime, so this one has no `gen_ai.*` counterpart to
wait for.

### observability §5.5.16 and graph-engine §6: the cache settings

The usage counts show what a call's caching did. They do not show what the caller asked for, which is what
explains a miss, such as a breakpoint placed after a message that changes on every call. A new observability
§5.5.16 adds three attributes to the LLM provider span:

| Attribute | Type | Source |
|---|---|---|
| `openarmature.llm.request.prompt_cache.automatic` | bool | `prompt_cache.automatic`, when set |
| `openarmature.llm.request.prompt_cache.ttl` | string, `"short"` or `"long"` | `prompt_cache.ttl`, when set |
| `openarmature.llm.request.cache_breakpoints` | string array | one locator per `cache_breakpoint` marker on the request; absent when the request carries none |

A locator names a marked element of the request, with zero-based indices:

- `tools[i]`: the `i`-th `Tool` in the tool list the caller passed to `complete()`.
- `messages[i]`: the `i`-th message, marked as a whole.
- `messages[i].content[j]`: the `j`-th content block of the `i`-th message.

Message indices count in the message list as sent, the list the typed event's `input_messages` carries, so
a locator names the same message there. Under call-level retry that is the attempt's list, and on the
prompt-augmentation path it includes the message the mapping added (graph-engine §6), so a marked message
after it counts it. Locators appear in the order their elements end in the request:
tools in list order, then messages in order, and within a message its marked blocks in order, then the
message itself when it is marked.

The attributes describe the request in OA's own terms, not any mapping's wire form. A marker that lands
nowhere on the wire, such as one on a `Tool` under §8.1, still has a locator, and a Gemini call still carries all three. A marker's own `ttl` is
not recorded. A `prompt_cache` subfield that is malformed (llm-provider §6) is not recorded either. The
call is rejected before sending, its typed event's `prompt_cache` leaves the subfield out, and a span
emitted for the call carries no attribute for it. This proposal does not settle whether a call rejected
before sending gets a span.

The attributes are settings and positions, not content, so `disable_provider_payload` does not gate them,
as it does not gate the tool-call identity attributes (§5.5.10). `disable_genai_semconv` gates the §5.5.2
request-parameter attributes and the §5.5.3 response set, and these are in neither, so it does not gate
them either. As with §5.5.2's attributes, absence means the setting was
not supplied, or was malformed on a call rejected before sending, and under call-level retry each attempt's span records its own request after any
per-attempt override.

**graph-engine §6.** The span renders from the typed event, so `LlmCompletionEvent` and `LlmFailedEvent`
each gain two fields:

| Field | Type | Description |
|---|---|---|
| `prompt_cache` | mapping | The `prompt_cache` subfields the caller supplied, keyed `automatic` and `ttl`. Absence is meaningful, as for `request_params`. Empty when the call supplied none. A malformed subfield, on a call rejected before sending, is left out too. |
| `cache_breakpoints` | list of strings | The observability §5.5.16 locators, in its order. Empty when the request carries no marker. |

Both describe the request the event's outcome came from, under the retry rule `request_params` follows.
For a call rejected before sending, they describe the caller's request. Neither is payload, so
`disable_provider_payload` gates neither. Observability §5.5.7's list of what the typed event carries
gains both. The `usage` row's list of cache fields gains `cache_creation_long_ttl_tokens`.

Conformance-adapter §5.5 and §8.4 add an event's `prompt_cache` to the exact positions, beside
`request_params`, so a subfield a fixture omits MUST be absent and a default an implementation fills in
fails the match.

### observability §8.4.3: the Langfuse usage keys

Langfuse treats each key of a generation's usage as a separate bucket and counts each token in exactly one.
It stores a usage map as sent, without subtracting anything, and prices each bucket at the model's price
for that key. So `input` MUST leave out the tokens read from or written to a cache, which have buckets of
their own.

The keys travel in the Generation's `usageDetails`, Langfuse's open usage map. Its older `usage` field,
which the Langfuse API marks deprecated, defines its token counts as `input`, `output` and `total` and has
no cache key. So the Generation's usage MUST be sent as `usageDetails` and MUST NOT be sent as `usage`, as
§8.4.5 and §8.4.7 already send theirs. Each `generation.usage` in §8.4.3 becomes `generation.usageDetails`:
the rows below, the omission rule, the failed-Generation paragraph and the call-level retry paragraph.
Observability §8.2's list of Generation fields, and the list of fields §8.7 emits regardless of the payload
flag, name `usageDetails` in place of `usage`. §8.10's cost bullet, which says the mapping "uses Langfuse's
standard `usage` shape only", becomes "uses Langfuse's `usageDetails` map, with the key names its built-in
price definitions carry".

The §8.4.3 usage rows change to:

| OA attribute (per §5.5) | Langfuse Generation field |
|---|---|
| `openarmature.llm.usage.prompt_tokens` (and `gen_ai.usage.input_tokens`), less `openarmature.llm.cache_read.input_tokens` and `openarmature.llm.cache_creation.input_tokens` | `generation.usageDetails.input` |
| `openarmature.llm.cache_read.input_tokens` | `generation.usageDetails.input_cache_read` |
| `openarmature.llm.cache_creation.input_tokens`, less `openarmature.llm.cache_creation.long_ttl.input_tokens` | `generation.usageDetails.input_cache_creation` |
| `openarmature.llm.cache_creation.long_ttl.input_tokens` | `generation.usageDetails.input_cache_creation_1h` |
| `openarmature.llm.usage.completion_tokens` (and `gen_ai.usage.output_tokens`) | `generation.usageDetails.output` |
| `openarmature.llm.usage.total_tokens` | `generation.usageDetails.total` |

`output` and `total` keep their sources. `total` is always the provider's `total_tokens`, never a sum of
the buckets: a provider's total can count tokens no bucket holds, as Gemini's can, and a bucket can be
omitted (below). The omission rule after the table covers the three new keys: each is omitted
when its source counter is not reported. A counter that is not reported subtracts nothing. When the
counter a key starts from is not reported, that key is omitted and the others are still sent. A key whose
subtraction comes out negative, because the provider reported more cached tokens than input tokens or
more long-lifetime writes than writes, is omitted too. The paragraph's "Langfuse `Usage` record" becomes "Langfuse usage map", since the
Generation's usage now carries more than the three fixed counters.

`input_cache_read` and `input_cache_creation` are the key names Langfuse's built-in price definitions carry
for every OpenAI chat, Anthropic and Gemini model that prices a cache read or write, so one pair serves every
mapping. `input_cache_creation` carries the short-lifetime write price. `input_cache_creation_1h` carries the
long-lifetime price, and only Anthropic definitions have it. That matches the mappings: only §8.2 reports
the long part, so the key reaches Langfuse only for Anthropic calls.

An OpenAI call that writes with the `long` class is priced at the short rate. Chat Completions reports its
writes without a lifetime split, and Langfuse's OpenAI definitions carry no one-hour price, so no key the
mapping could send would price them right. The mapping does not infer the split from the request: §6's
usage fields carry what the provider reports.

### observability §8.4.3: the cache settings in Langfuse

The §8.4.3 table gains three rows for the §5.5.16 attributes:

| OA attribute (per §5.5) | Langfuse Generation field |
|---|---|
| `openarmature.llm.request.prompt_cache.automatic` | `generation.modelParameters.prompt_cache_automatic` |
| `openarmature.llm.request.prompt_cache.ttl` | `generation.modelParameters.prompt_cache_ttl` |
| `openarmature.llm.request.cache_breakpoints` | `generation.metadata.cache_breakpoints` |

Each is emitted only when its source attribute is set. The two settings sit in `modelParameters` beside the
§5.5.2 request settings. The locators describe the request's layout rather than a model setting, so they go
to `metadata`. None of the three is gated by `disable_provider_payload`.

`cache_breakpoints` is a new top-level key of `generation.metadata`, where caller metadata also lands, so
observability §3.4 adds it to the reserved set, and fixture 028 gains
`rejects_reserved_oa_name_cache_breakpoints`. The two `modelParameters` keys need no reservation; caller
metadata does not reach `modelParameters`.

### conformance-adapter §5.1: tools on `calls_llm`

Observability fixtures 061 and 113 already pass `tools` under `calls_llm`, but §5.1 does not define the
key, and the two write it differently: 113 uses §4 fields and 061 uses OpenAI's wire shape. A fixture that
marks a `Tool` needs the key defined, so §5.1's `calls_llm` gains a fifth optional key:

> **`tools: [<Tool>]`**: the tool list the call passes to `complete()` (llm-provider §4), each entry written
> as its §4 fields.

Fixture 061 moves to the §4 form and gains the `description` it lacks today, which §4 lists as a field of
the record. Its assertions do not read the tool list, so its outcome does not change.

### conformance-adapter §5.5: an Anthropic mock for observability fixtures

The observability `mock_llm` presents an OpenAI-compatible provider, so no observability fixture can
produce `cache_creation_long_ttl_tokens`. Its mapping form gains one key:

> **`mapping: openai | anthropic`**: the llm-provider §8 wire mapping the mock presents. Its `responses`
> carry that mapping's real response shapes, and `calls_llm` binds a provider using that mapping. Absent,
> it is `openai`, as today. `capabilities` keeps its meaning under `openai`; a fixture under `anthropic`
> does not set it.

### conformance-adapter §5.16: asserting one element of a request

The two prompt-augmentation rules fix the elements the caller marked and, when the caller marked something
the directive would touch, where the directive goes. The directive's text stays the implementation's own.
§5.16's wire lists compare complete and in order, even inside an includes body, so an assertion on the
whole of `system`, or of `messages` when the directive is there, would also fix the directive's text.
§5.16 gains a directive that reaches one element:

> **`expected_wire_request_at: {<path>: <value>, ...}`** sits where `expected_wire_request` does, and asserts
> that exactly one request was sent.
>
> - **Paths.** Each key is a path into the request body: a top-level member name, then any number of
>   steps. `.name` reads the member `name` of an object, and `[i]` reads the element at zero-based index
>   `i` of an array, `i` a non-negative integer, as in `system[0]` or `messages[1].content[0]`. A step
>   applied to any other kind of value finds nothing. A member name holding `.`, `[` or `]` cannot be
>   addressed. A path does not enter a JSON-encoded string; the decoding rule applies to the value it
>   reaches. A key that is not a path by these steps, such as `messages[-1]` or an empty key, is
>   `fixture_schema_invalid` (§9).
> - **Matching.** The element at each path MUST exist and MUST equal the written value exactly (§8.4).
>   Elements no path reaches are not asserted.
> - **Shared rules.** It takes the exact form's Gemini `model` rule, decoding rule and repeated-member rule,
>   as `expected_wire_request_includes` does.
> - **Combining.** Beside `expected_wire_request` it is `fixture_schema_invalid`, since the exact body
>   already fixes every element. The other §5.16 directives may sit beside it.
> - **Writing it.** `[` is a YAML flow indicator, so a fixture writes the mapping in block style or quotes
>   each path:
>
>   ```yaml
>   expected_wire_request_at:
>     system[0]: {type: text, text: "You are terse.", cache_control: {type: ephemeral}}
>   ```

§5.16's count rule gains it: when `expected_wire_request_at` is written, `expected_wire_request_count`
MUST agree with it, as with the other two forms. §8.4's exact positions gain the values it asserts,
beside the wire request bodies. Fixtures 109, 115 and 118 use it. The two placement rules above are what let
109 and 118 assert positions: on §8.1 the directive's own message goes directly after the last marked system
message, and on §8.2 it goes in `system`, after the caller's blocks. Fixture 115 uses it to assert Gemini's
signed block.

### prompt-management §3 and harness-chat §3

Two capabilities restate the shapes this proposal extends. prompt-management §3's `SamplingConfig` mirrors
`RuntimeConfig`'s seven sampling fields, and §12 says the shape mirrors `RuntimeConfig` exactly. A prompt's
sampling settings are not where a cache setting belongs: prompt caching depends on how the caller lays out
the request, and cache markers in prompt templates are out of scope (below). So `SamplingConfig` leaves out
`prompt_cache`, which a caller sets on the call, and §12 says the shape mirrors the sampling fields.

harness-chat §3 says a `ChatMessage` mirrors llm-provider §3's message shape unchanged, and lists its
fields. Its table gains `cache_breakpoint`, which a `ChatMessage` carries as it carries the other fields. A
marker kept in a conversation's history is sent on every call that sends the history, so on §8.2 it enters
§8.2.1's breakpoint count on each of those calls.

### Vendor facts

Checked on 2026-11-17, and again on 2026-12-03 for the cache-write facts, OpenAI's request-level `ttl` and
its `assistant` content forms, Anthropic's stream usage types, and everything under Langfuse. Every fact
below was re-checked for the accept on 2026-12-05, and `docs/compatibility.md` records it:

- **Anthropic** ([prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching),
  [Messages reference](https://platform.claude.com/docs/en/api/messages/create)):
  - The top-level `cache_control: {type: "ephemeral", ttl?}` turns on automatic caching. It places the
    breakpoint on the last cacheable block and moves it forward as a conversation grows.
  - `cache_control` goes on tool definitions, `system` blocks and message content blocks, including tool
    use and tool results.
  - There are at most four breakpoints, and the automatic one uses a slot; with four explicit breakpoints,
    automatic caching returns a 400. With automatic caching, an explicit breakpoint on the last block with
    a different `ttl` also returns a 400, and one with the same `ttl` makes automatic caching a no-op. The
    guide does not say which rule wins when the last of four explicit breakpoints has the same `ttl`.
  - `ttl` is `"5m"`, the default, or `"1h"`: the Messages reference and the
    [Python SDK](https://github.com/anthropics/anthropic-sdk-python/blob/main/src/anthropic/types/cache_control_ephemeral_param.py)
    list both values. Longer-lived entries must come before shorter ones; the guide names no error for
    the order.
  - Thinking blocks and empty text blocks cannot carry `cache_control`.
  - `system` takes a string or an array of text blocks. The Messages reference and the caching guide do
    not say whether Anthropic adds anything between several `system` blocks.
  - `input_tokens` counts only the tokens after the last breakpoint, and total input is
    `cache_read_input_tokens + cache_creation_input_tokens + input_tokens`.
  - `usage.cache_creation` splits the writes by lifetime into `ephemeral_5m_input_tokens` and
    `ephemeral_1h_input_tokens`, which sum to `cache_creation_input_tokens`. A five-minute write costs
    1.25× the base input price, a one-hour write 2×, and a cache read 0.1× (less on some models).
  - On a stream, the guide reads the usage from `message_start`. The
    [Python SDK](https://github.com/anthropics/anthropic-sdk-python/blob/main/src/anthropic/types/message_delta_usage.py)
    types `MessageDeltaUsage`'s `input_tokens`, `cache_read_input_tokens` and
    `cache_creation_input_tokens` as optional and its `output_tokens` as required, and gives it no
    `cache_creation` object. Its `output_tokens_details` and `server_tool_use` are outside this proposal.
  - A prompt below the model's minimum cacheable length is processed without caching and no error.
- **OpenAI** ([Chat Completions reference](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create),
  [prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)):
  - `prompt_cache_options: {mode?: "implicit" | "explicit", ttl?}` on the request, for `gpt-5.6` and later.
    The Chat Completions reference lists `ttl: "30m"` only: "Defaults to `30m`, which is currently the
    only supported value." The guide documents a request-level `"12h"` for the Responses API only.
  - `prompt_cache_breakpoint: {mode: "explicit", ttl?: "30m" | "12h"}` on content parts: text parts in
    every role, and the image, audio and file parts that only `user` messages take.
  - At most four breakpoints are written per request. In implicit mode, that is the latest three explicit
    ones plus the implicit one.
  - `prompt_cache_retention` is deprecated in favor of `prompt_cache_options.ttl`.
  - Neither page says whether a model before `gpt-5.6` rejects or ignores `prompt_cache_options` and
    `prompt_cache_breakpoint`. The reference says only that parameter support can differ by model.
  - `assistant` content takes a string or an array of text parts. Neither page says whether the model
    sees several text parts exactly as it sees one string of their joined text, so *Open questions* 1
    stays open.
  - Usage adds `prompt_tokens_details.cache_write_tokens` beside `cached_tokens`. The Chat Completions
    `prompt_tokens_details` has no split of writes by lifetime. The guide documents one for the Responses
    API only, as `input_tokens_details.cache_write_tokens_details`, so §8.1.2 maps no long part.
  - For `gpt-5.6` and later, a 30-minute write costs 1.25× the uncached input rate and a 12-hour write
    2.5×. These are the whole rate for the token, not a fee on top of input.
  - The guide describes breakpoints for the Responses API only, and the reference lists them on Chat
    Completions. This proposal follows the reference.
- **Gemini** ([context caching](https://aistudio.google.com/docs/caching?generate-content=true)):
  implicit caching is on by default for 2.5 and later, and the guide describes no request field to turn it
  off. Explicit caching uses the `cachedContents` resource.
- **Langfuse** ([token and cost tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking),
  [built-in model prices](https://github.com/langfuse/langfuse/blob/main/worker/src/constants/default-model-prices.json)):
  - Usage keys are mutually exclusive buckets: `input` excludes every `input_*` value, and overlapping
    buckets count usage and inferred cost twice.
  - A flat usage map is stored unchanged, so its values must already be exclusive. Langfuse subtracts
    cache counts from `input` itself only for a usage object holding only OpenAI's usage fields, for OTel
    `gen_ai.usage.*` or `llm.token_count.*` attributes, and in its own integrations, such as its OpenAI
    wrapper.
  - Inferred cost prices each bucket at the model definition's price for that exact key.
  - The built-in OpenAI chat, Anthropic and Gemini definitions that price a cache read carry
    `input_cache_read`, and those that price a cache write carry `input_cache_creation`. Other key names
    for the same bucket carry the same price. No Gemini definition prices a write.
  - Anthropic definitions that price a write also carry `input_cache_creation_5m` and
    `input_cache_creation_1h`. `input_cache_creation` has the five-minute price, and
    `input_cache_creation_1h` the one-hour price. No OpenAI or Gemini definition carries a one-hour key,
    and the `gpt-5.6` and later definitions price `input_cache_creation` at 1.25× input, the 30-minute
    rate.
  - The [API definition](https://cloud.langfuse.com/generated/api/openapi.yml) marks the observation's
    `Usage` object "Deprecated. Use usageDetails and costDetails instead." It defines `input`, `output`,
    `total`, `unit` and three cost fields, and no cache key. `usageDetails` maps any usage-type name to an
    integer count, and the cost docs match a model definition's price keys against its keys.

## Conformance test impact

Two harness changes: the observability `mock_llm` takes `mapping: anthropic`, and §5.16 gains
`expected_wire_request_at`. `calls_llm`'s `tools` key, already in use, gets a definition (above). The
llm-provider cases use `expected_wire_request`, `expected_wire_request_count`,
`expected_wire_request_absent_keys`, `expected_wire_request_at`, `expected_wire_bytes_identical`,
`expected.response.usage` and `usage_absent_keys`, `raw_check`, and `raises`.

Fixtures 110, 113 and 115 each check that some markers send nothing. Each puts every such marker in one
request and compares it with the same request without them, two calls under
`expected_wire_bytes_identical`, so the check does not pin a form the spec leaves open. That directive
takes one group of calls at the root of a `calls:` document, so each of the three is a `calls:` document
with one group. A case gated by `requires_capability` needs the `cases:` form, so the gated OpenAI
augmentation cases and their ungated twins sit in fixture 118 rather than in 113.

| # | Mapping | Cases |
|---|---|---|
| 108 | anthropic | `prompt_cache: {automatic: true}` sends `cache_control: {type: "ephemeral"}` at the top level; with `ttl: "short"`, `{type: "ephemeral", ttl: "5m"}`; with `ttl: "long"`, `{type: "ephemeral", ttl: "1h"}`. `automatic: false`, and `ttl` alone, send no top-level `cache_control`. A call with `prompt_cache: {ttl: "medium"}`, one with a marker `{ttl: "medium"}` on a text block, and one with `prompt_cache: {automatic: "true"}`, a string, each raise `provider_invalid_request` and send nothing. A `null` counts as absent and the call is sent: `{automatic: true, ttl: null}` sends exactly `{type: "ephemeral"}` at the top level, and on a call with `prompt_cache: {ttl: "long"}`, a marker `{ttl: null}` carries `ttl: "1h"`. |
| 109 | anthropic | Markers on a `Tool`, a `system` message, a string-content `user` message, a text block and a `tool` message: each realizes as `cache_control` where the §8.2 table puts it, and a marker's `ttl` overrides the call's. No case carries more than four markers. An unmarked string-content message keeps the string form. A marked assistant message ending in a thinking block takes the breakpoint on its last text block, and one ending in a redacted-thinking block likewise. A marked assistant message with two tool calls takes it on the second `tool_use` block, both with string content and with `[thinking, text]` content. A marked tool-call-only assistant message with `content: ""` and two tool calls takes it on the second `tool_use` block and sends no text block. A marked `user` message with a text block and then an image block takes it on the image block. A marked assistant message `[text "a", text "" signed]` takes it on `a`, since the drop removes the signed empty block. A marked message whose last block is also marked sends one `cache_control` on that block, with `ttl: "1h"`, in both orientations: the message's marker `short` and the block's `long`, and the message's `long` and the block's `short`. On a call with no `ttl`, a `short` marker merged with a marker that has none gives `ttl: "5m"`, and two markers with none give `{type: "ephemeral"}` alone. On a call with `prompt_cache: {ttl: "long"}`, a message marked with no `ttl` whose last block is marked `short` gives `ttl: "1h"`, since the message's marker takes the call's class. Two system messages with only the first marked send `system` as two text blocks: the first holds its text plus `\n\n` and carries `cache_control`, and the second holds its text alone. With no marked system message, `system` is a string, and so it is when a system message's `cache_breakpoint` is `null`. Three prompt-augmentation cases run for every adapter. In each, the mock's capability metadata says the model lacks native structured output, and the call passes a `response_schema` and a tool of its own, so tool coercion is unavailable; each asserts `expected_wire_request_absent_keys: [output_config, tool_choice]`, so neither the native nor the coercion path ran. In the first, a marked system message is followed by a `user` message, and `expected_wire_request_at` asserts that `system[0]` is the marked block exactly, text and `cache_control`, that `system[1]` is a text block, and that `messages` is the caller's list exactly, so the directive is in a block of its own, not in the message list or in the marked block. In the second, a marked system message is followed by an unmarked one and a `user` message: `system[0]` is the marked block exactly, its text plus `\n\n` and `cache_control`, `system[1]` is the unmarked message's block exactly, and `messages` is the caller's list exactly, so the directive comes after the caller's blocks. In the third, the only message is a marked string-content `user` message, and `expected_wire_request_at` asserts that `messages[0]` is exactly that message as a one-block array carrying `cache_control`, so the directive is not in the marked message. None asserts the directive's text. |
| 110 | anthropic | Four markers with no automatic caching are sent. Three markers with `prompt_cache: {automatic: true, ttl: "short"}` make four entries and are sent, the top-level `cache_control` and each marker's carrying `ttl: "5m"`. Four markers with `automatic: true` are rejected before sending. Five markers that make four entries, because a marked message's last block is also marked, are sent, with one `cache_control` on that block. One request holds four other markers, a marked assistant message holding only a thinking block, placed after an unmarked message, and a marked signed empty text block in an assistant message. The last two send no `cache_control` and do not count: the request is sent, and its bytes equal those of the same request with those two markers removed. |
| 111 | anthropic | Every case asserts the whole usage record: `prompt_tokens`, `completion_tokens`, `total_tokens`, `cached_tokens`, `cache_creation_tokens` and `cache_creation_long_ttl_tokens`, each by value or by absence. `input_tokens: 20`, `cache_read_input_tokens: 1000`, `cache_creation_input_tokens: 500` give `prompt_tokens: 1520`, `cached_tokens: 1000`, `cache_creation_tokens: 500`. A response with no cache counters keeps `prompt_tokens` equal to `input_tokens`, with both cache fields absent. `cache_read_input_tokens: null` counts as not carried: `prompt_tokens` is `input_tokens` plus the write count, `total_tokens` follows from it, `cached_tokens` is absent and `cache_creation_tokens` stands. A malformed cache counter makes `prompt_tokens` and `total_tokens` not reported and its own §6 field absent, while `completion_tokens` and the sound cache field stand. With `cache_creation: {ephemeral_5m_input_tokens: 200, ephemeral_1h_input_tokens: 300}`, `cache_creation_long_ttl_tokens` is `300`; with no `cache_creation` object, with `cache_creation: null`, or with an object that has no `ephemeral_1h_input_tokens`, it is absent. A streamed case takes the counts and the `cache_creation` object from `message_start`. In a second streamed case `message_delta` carries `input_tokens: null` and `cache_read_input_tokens: null`, and the record equals the first streamed case's; its `raw_check` asserts the merged `raw.usage` keeps `message_start`'s counts, as fixture 084's does, so an implementation that writes the nulls into `raw` fails. |
| 112 | openai | Each case that sends a request asserts the exact `prompt_cache_options` object or its absence. `prompt_cache: {automatic: false, ttl: "short"}` sends `{mode: "explicit", ttl: "30m"}`. `{ttl: "short"}` alone sends `{ttl: "30m"}`, with no `mode`. `{automatic: false, ttl: "long"}` sends `{mode: "explicit"}`, with no `ttl`. `{ttl: "long"}` alone sends no `prompt_cache_options`. `{automatic: true}` and `{automatic: true, ttl: "long"}` send no `prompt_cache_options`, and `{automatic: true, ttl: "short"}` sends `{ttl: "30m"}`, with no `mode`. No `prompt_cache` sends no `prompt_cache_options`. A call with `prompt_cache: {ttl: "medium"}`, and one with `prompt_cache: {automatic: "true"}`, a string, each raise `provider_invalid_request` and send nothing. |
| 113 | openai | A marked text block and a marked image block carry `prompt_cache_breakpoint: {mode: "explicit"}`, with `ttl: "30m"` where the marker says `short`. In a call with `prompt_cache: {ttl: "long"}`, a marker with no `ttl` of its own carries `ttl: "12h"`, and so does a marker `{ttl: null}`. A marked string-content message goes out as a one-part array, for each of `system`, `user`, `assistant` and `tool`. An assistant message with two text blocks, `"a"` and `"b"`, the first marked, sends two text parts with the breakpoint on the first only, and the same message unmarked sends `content: "ab"`. The same message marked as a whole sends two parts with the breakpoint on the second. A marked assistant message with a text block and two tool calls takes the breakpoint on its text part. A marked assistant message `[text "a", text "" signed]`, and one `[text "a", thinking]`, each take the breakpoint on `a`'s part. A marked message whose last block is also marked sends one `prompt_cache_breakpoint` on that part, with `ttl: "12h"`, in both orientations of `short` and `long`. On a call with no `ttl`, a `short` marker merged with a marker that has none gives `ttl: "30m"`, and two markers with none give `{mode: "explicit"}` alone. On a call with `prompt_cache: {ttl: "long"}`, a message marked with no `ttl` whose last block is marked `short` gives `ttl: "12h"`. Five markers on five parts are all sent, and the request is not rejected. One request holds a marked tool-call-only assistant message with `content: ""`, a marked assistant message holding only a thinking block and tool calls, a marker on a `Tool`, and a marker on a signed empty text block followed by an unmarked text block. None of them sends anything: the request's bytes equal those of the same request with those markers removed, so an assistant message on which no breakpoint lands keeps its unmarked form. A call whose only marker sits on a `Tool`, with `{ttl: "medium"}`, raises `provider_invalid_request` and sends nothing. |
| 114 | openai | Usage: `prompt_tokens_details: {cached_tokens: 800, cache_write_tokens: 200}` gives `cached_tokens: 800` and `cache_creation_tokens: 200`, with `cache_creation_long_ttl_tokens` absent. `cache_write_tokens: 0` gives `cache_creation_tokens: 0`. |
| 115 | gemini | One request carries `prompt_cache` with both subfields, markers on a message, a block and a tool, and a marker on a signed empty text block. Its bytes equal those of the same request with no `prompt_cache` and no markers, so nothing changes on the wire, and the signed block is sent with its signature as unmarked. A call with `prompt_cache: {ttl: "medium"}`, one with `prompt_cache: {automatic: "true"}`, a string, and one with a marker `{ttl: "medium"}` each raise `provider_invalid_request` and send nothing, though Gemini sends nothing for any of these settings. |
| 116 | anthropic | Managed fields. With `automatic: true`, an extras `cache_control` equal to the produced one is a no-op, and a conflicting one is rejected before sending. With no `prompt_cache`, with `{automatic: false}`, and with `{ttl: "short"}` alone, the mapping produces no top-level `cache_control`, and an extras `cache_control` is sent verbatim. With no `prompt_cache`, an extras `cache_control` and four markers that land are sent: the extras value does not count toward the four-breakpoint limit. |
| 117 | openai | Managed fields. With `{automatic: false}`, an extras `prompt_cache_options` equal to the produced one is a no-op, and a conflicting one is rejected before sending. With no `prompt_cache`, with `{automatic: true}` alone, and with `{ttl: "long"}` alone, the mapping produces no `prompt_cache_options`, and an extras one is sent verbatim. An extras `prompt_cache_key` rides untouched. |
| 118 | openai | Six cases, in three pairs on the same inputs, as fixture 027 has. In each, the mock's capability metadata says the server lacks `response_format`, and the call passes a `response_schema`. The first pair's call passes a marked string-content system message and then a `user` message. Its case gated on `llm_prompt_augmentation_fallback` asserts `expected_wire_request_absent_keys: [response_format]`, so the native path did not run, and asserts with `expected_wire_request_at` that `messages[0]` is the marked message exactly, a one-part array carrying its breakpoint, that `messages[1]` is a system message, and that `messages[2]` is the `user` message exactly, so the directive's own system message sits directly after the marked one. Its ungated case asserts the same `messages[0]`, which holds on either path. The second pair's call passes an unmarked string-content system message, a marked one, and a `user` message. Its gated case asserts the same absent key, that `messages[0]` is the unmarked message exactly as its string and `messages[1]` the marked one exactly as a one-part array carrying its breakpoint, that `messages[2]` is a system message, and that `messages[3]` is the `user` message, so the directive neither extended the unmarked message nor went before the marked one. Its ungated case asserts the same `messages[0]` and `messages[1]`. The third pair's call passes a marked system message, an unmarked one, and a `user` message. Its gated case asserts the same absent key, that `messages[0]` is the marked message exactly as a one-part array carrying its breakpoint, `messages[1]` a system message, `messages[2]` the unmarked message exactly as its string, and `messages[3]` the `user` message, so the directive sits directly after the last marked system message, not after the last system message. Its ungated case asserts the same `messages[0]`. |
| observability 028 | (none) | Adds `rejects_reserved_oa_name_cache_breakpoints`: caller metadata with the bare key `cache_breakpoints` is rejected at the `invoke()` boundary. |
| observability 162 | openai, anthropic | Langfuse usage keys, asserted on the Generation's `usageDetails`, and every case lists `usage` in the Generation's `absent_keys`. Under `mapping: openai`: `prompt_tokens: 1000` with `cached_tokens: 600` and `cache_write_tokens: 300`, and `completion_tokens: 5`, render `{input: 100, input_cache_read: 600, input_cache_creation: 300, output: 5, total: 1005}`, with `input_cache_creation_1h` absent, and the span carries `openarmature.llm.usage.prompt_tokens: 1000`, `openarmature.llm.cache_read.input_tokens: 600` and `openarmature.llm.cache_creation.input_tokens: 300`. With `cached_tokens: 800` alone, `input` is `200`, `input_cache_read` is `800`, and `input_cache_creation` is absent. With `prompt_tokens` not reported, `cached_tokens: 800`, `completion_tokens: 5` and `total_tokens: 1005`, `input` is absent, `input_cache_read` is `800`, `output` is `5` and `total` is `1005`. With `prompt_tokens: 100` and `cached_tokens: 800`, `input` is omitted and `input_cache_read` is `800`. With no cache counters at all, `prompt_tokens: 100` and `completion_tokens: 5` render `{input: 100, output: 5, total: 105}`, and `usageDetails_absent_keys` lists `input_cache_read`, `input_cache_creation` and `input_cache_creation_1h`, so a mapping that sends a not-reported count as `0` fails. With `prompt_tokens: 100`, `cached_tokens: 0`, `cache_write_tokens: 0` and `completion_tokens: 5`, the Generation renders `{input: 100, input_cache_read: 0, input_cache_creation: 0, output: 5, total: 105}`, so a mapping that drops a reported zero fails. A call with `prompt_cache: {automatic: false, ttl: "long"}` and a marked message, whose mock reports `prompt_tokens: 1000`, `cache_write_tokens: 300` and `completion_tokens: 5`, renders `{input: 700, input_cache_creation: 300, output: 5, total: 1005}`, with `input_cache_read` and `input_cache_creation_1h` absent, so the mapping does not infer a lifetime split the provider did not report. Every OpenAI case asserts `openarmature.llm.cache_creation.long_ttl.input_tokens` absent from the span, and every case lists `input_cache_creation_5m` among the Generation's absent `usageDetails` keys, so a mapping that sends the same writes under a second key fails. Under `mapping: anthropic`, `input_tokens: 20`, `cache_read_input_tokens: 1000` and `cache_creation_input_tokens: 500` split as `{ephemeral_5m_input_tokens: 200, ephemeral_1h_input_tokens: 300}`, and `output_tokens: 5`, render `{input: 20, input_cache_read: 1000, input_cache_creation: 200, input_cache_creation_1h: 300, output: 5, total: 1525}`, and the span carries `openarmature.llm.usage.prompt_tokens: 1520`, `openarmature.llm.cache_read.input_tokens: 1000`, `openarmature.llm.cache_creation.input_tokens: 500` and `openarmature.llm.cache_creation.long_ttl.input_tokens: 300`. A second Anthropic case reports more long-lifetime writes than writes: `cache_creation_input_tokens: 300` with `ephemeral_1h_input_tokens: 500`. `input_cache_creation` is omitted, since its subtraction comes out negative, and `input_cache_creation_1h` is `500`. |
| observability 163 | openai | Cache settings. A call with `config: {prompt_cache: {automatic: false, ttl: "long"}}`, a marked `Tool` at index 0, a marked message at index 0 and a marked text block at `messages[1].content[1]` emits `openarmature.llm.request.prompt_cache.automatic: false`, `openarmature.llm.request.prompt_cache.ttl: "long"` and `openarmature.llm.request.cache_breakpoints: ["tools[0]", "messages[0]", "messages[1].content[1]"]` with `disable_provider_payload` at its default. Its Langfuse generation carries `modelParameters.prompt_cache_automatic: false`, `modelParameters.prompt_cache_ttl: "long"` and `metadata.cache_breakpoints` with the same list, and its `LlmCompletionEvent` carries `prompt_cache: {automatic: false, ttl: "long"}` and the same `cache_breakpoints`. A call with `{ttl: "short"}` alone emits the `ttl` attribute and `modelParameters.prompt_cache_ttl` only, and its event's `prompt_cache` is exactly `{ttl: "short"}`. A call with `{automatic: true, ttl: null}` emits the `automatic` attribute and `modelParameters.prompt_cache_automatic` only, and its event's `prompt_cache` is exactly `{automatic: true}`, since a `null` subfield counts as absent. A call marking `messages[1].content[0]` and `messages[1]` lists `["messages[1].content[0]", "messages[1]"]`. A call with neither settings nor markers emits none of the three attributes and none of the three Langfuse fields, and its event carries `prompt_cache: {}` and `cache_breakpoints: []`. A call with `disable_genai_semconv: true` and a `temperature` still emits all three attributes, and its span carries no `gen_ai.request.temperature`, which shows the flag took effect. A call whose only marker sits on a `Tool` still emits `cache_breakpoints: ["tools[0]"]`; fixture 113 covers what the wire carries for it. With `disable_provider_payload: false`, a call with a marked message and a marked block leaves the marker out of both payload surfaces: each entry of its event's `input_messages`, and each message of its span's `openarmature.llm.input.messages` (`attribute_parses_as_messages`), lists `cache_breakpoint` in `absent_keys`, on the message and on each content block. A marked call whose mock returns HTTP 400 fails; its error span and failed generation still carry its settings and locators, and its `LlmFailedEvent` carries its `prompt_cache` and `cache_breakpoints`. A call with `prompt_cache: {automatic: false, ttl: "medium"}` is rejected before sending, and its `LlmFailedEvent`'s `prompt_cache` is exactly `{automatic: false}`. Whether a call rejected before sending gets a span is open, so this case asserts only the event, as fixture 161's pre-send case does. A case gated on `llm_prompt_augmentation_fallback` runs with a mock whose capability metadata says the server lacks `response_format`. Its call passes a `response_schema`, a marked string-content system message and then a marked string-content `user` message. The span and the `LlmCompletionEvent` carry `cache_breakpoints: ["messages[0]", "messages[2]"]`, and the event's `input_messages` is exactly the system message, a system message whose content is `<any-string>`, and the `user` message, so each locator names the message it marked in the list as sent. |

Fixture 084 changes: its mock usage carries both Anthropic cache counters at `0`, so it now asserts
`cached_tokens: 0` and `cache_creation_tokens: 0`, and its `usage_absent_keys` becomes
`[cache_creation_long_ttl_tokens]`, since the mock carries no `cache_creation` object. Its header's "not
promoted to the §6 cache fields" is rewritten, and in its md so are the *Cases* paragraph, which lists the
usage without the cache fields, the sections-exercised bullet that says the counts are not promoted, and
the matching failure bullet: the counts are now promoted.

Fixture 090's `usage_absent_keys` gains `cache_creation_long_ttl_tokens`, which §8.3.2 leaves absent.
Fixture 001's harness note says that in a `calls:` document the root mock responses serve every call's
requests in call order, and a call rejected before sending consumes none; fixtures 110, 113 and 115 put
their rejected calls last on that basis.

Observability fixtures 040 and 042 keep their assertions. Their notes that §8.1.2 leaves
`cache_creation_tokens` absent change to say the mock reports no `cache_write_tokens`, and 040's
`cache_creation_attribute_absent_for_openai_compatible` predicate becomes
`cache_creation_attribute_absent_without_write_count`. Fixture 041 needs no change: its mock carries no
cache field, and its notes say nothing about §8.1.2's write count.

Five Langfuse fixtures assert a Generation's `usage`: 023, 117, 123, 148 and 155. Each moves to
`usageDetails`, the Generation field §8.4.3 now names and the harness already records, which the embedding
and rerank fixtures already assert. 148's `usage_absent_keys: [input]` becomes
`usageDetails_absent_keys: [input]`, and its header, comments, case description and md, which call the
Generation's usage a fixed record of three counters, are rewritten for the usage map. The YAML headers and
case descriptions of 023 and 123, and the mds of 023 and 123, name the field and change with it. The named
predicates of 123 (`failed_generation_carries_output_usage_finish_reason`,
`usage_finish_reason_and_error_level_unchanged_under_payload_disabled`) and of 148
(`generation_usage_input_omitted_when_prompt_tokens_null`,
`generation_usage_output_and_total_present_when_sound`) keep their names, in which "usage" names the
counts rather than the field, and now read `usageDetails`. 147's md, which points at 148 for
`generation.usage.input`, names `generation.usageDetails.input`. Fixture 023, whose usage has no cache
counters, still renders `input` equal to `prompt_tokens`.

Fixture 028's md numbers its cases and lists the `invoke()`-boundary ones by number, so it takes the new
case in both places.

## Versioning

MINOR. The new field and marker are additive. Two reported numbers change for the Anthropic mapping:
`prompt_tokens` now includes cache reads and writes, and the two cache fields are populated. A caller that
already sent `cache_control` through extras sees a larger, correct `prompt_tokens`, and a larger
`total_tokens`, which is derived from it. Every surface that reads them moves with them: a token budget's
input and total bounds (observability §5.5.15) can now be exceeded by a cached call that stayed under them
before, and the input-token histogram (§11.2) records the larger count. One OpenAI number changes:
`cache_creation_tokens` is populated where it was absent. In Langfuse, a Generation's usage moves from
`usage` to `usageDetails`, and a generation that read or wrote a cache reports a smaller `input` beside the
new `input_cache_read` and `input_cache_creation` keys, so its inferred cost drops to the provider's cache
prices. An Anthropic generation that wrote with the `long` class also reports `input_cache_creation_1h`,
priced at the one-hour rate. The new usage field, the span attributes, the typed-event fields and the
Langfuse fields are additive.

One OpenAI wire form is pinned where the spec left it open. §8.1.1 never said how an `assistant` message's
text blocks become one string, and it now says they join with no separator. An implementation that joined
them with a separator changes its wire bytes for an `assistant` message with more than one surviving text
block.

Of the conformance changes, the harness's `mapping` key and `expected_wire_request_at` are additive, and
`calls_llm.tools` gains a definition for a key fixtures already use. Four changes are visible to an
adapter: fixture 040's predicate is renamed, fixture 061's tool moves to the §4 form, five Langfuse fixtures
assert `usageDetails` where they asserted `usage`, and the four named predicates of 123 and 148 read
`usageDetails`.

## Alternatives considered

- **Do nothing.** Callers keep reaching Anthropic's automatic caching through extras, have no way to place
  a breakpoint on a block, and keep an undercounted `prompt_tokens`. The undercount alone needs a fix.
- **The knob only, with no marker.** It covers the automatic case, but Anthropic's automatic breakpoint
  sits at the end of the prompt. A change late in a conversation then misses a cache that a breakpoint after
  the tools or the system prompt would still hit. Breakpoints are how a caller caches parts that change at
  different rates.
- **A dedicated explicit-cache usage surface.** 0047's §8.2.2 note anticipated mapping Anthropic's counts
  onto a separate surface, not onto `cached_tokens` and `cache_creation_tokens`. But §6 already defines
  `cache_creation_tokens` as the input tokens written to the cache during the call, whatever placed the
  write, and a cache read is a cache read whichever mode placed the breakpoint. A second pair of fields would split one
  quantity in two and leave consumers to add them.
- **Two lifetime fields, short and long.** Symmetric, but the short part is always the total less the long
  part, so a second field would only restate it and add a way for the two to disagree.
- **A duration TTL.** A field such as `ttl_seconds` reads as portable but is not: no vendor accepts an
  arbitrary duration, and each would round differently. The two classes state the real choice.
- **Sending OpenAI's `long` on the request as `"12h"`.** Chat Completions documents only `"30m"` there, so
  the call would likely fail until OpenAI adds the value. Rejecting `long` before sending would fail it too,
  against §6's rule that a mapping does not reject a cost setting it cannot honor. Applying `long` to the
  breakpoints honors it wherever OpenAI accepts it.
- **Rejecting a marker that has nowhere to land.** A request would then fail the same way on every
  mapping. But OpenAI would have to reject a marked tool-call-only message that Anthropic caches through
  its `tool_use` block, and a marker affects cost only, which §6 says a mapping does not reject. Sending
  nothing keeps the call working, and the span still shows the marker's locator.
- **The more specific marker sets a merged breakpoint's lifetime.** A block's own marker would win over
  its message's. But when the message's marker asks for `long`, that request would be dropped without a
  trace, while `long` serves both.
- **One joined `system` block for a marked request.** Simpler, but markers on several system messages
  would make one breakpoint at the end of the last, caching past the point the caller marked.
- **Keeping a marked OpenAI `assistant` message's joined string, sent as one part.** The model would see
  the same text marked or unmarked, whatever OpenAI does with several parts. But every marker on the
  message would land at the end of the joined text, so a marker on an earlier block would cache past the
  point the caller marked. The mapping does what the caller marked, and whether OpenAI shows several parts
  as it shows their joined text is left open (*Open questions*).
- **Fixing where the prompt-augmentation directive goes in every request.** Requiring it in `system` would
  let fixtures assert its position, but would take away the message-list placement §8.2.5.1 allows today
  and give the caller nothing. What a caller needs is that the elements it marked go out as written, and
  that a marked system prompt caches the prefix the caller built. The rules fix the directive's place only
  when the caller marked something it would touch: after the last marked system message on §8.1, and at
  the end of the `system` array or in `system` on §8.2. Elsewhere it goes where §8.1.5.1 and §8.2.5.1
  allow today.
- **Only forbidding the directive from going into or before a marked system message.** It would leave the
  implementation the most choice. But two marked system messages, or an unmarked one before a marked one,
  would then need further rules to say where the directive may go, and placing it directly after the
  marked message it would have extended breaks "never before a marked one" once two are marked. One fixed
  place answers every layout, and a fixture can check it.
- **An "any element equals" form for `expected_wire_request_at`.** It would let fixtures assert the marked
  element without fixing anything about the directive's place. But the placement rules fix that place
  whenever a marked element is in the way, so the plain index form asserts what the rules require.
- **Recording each marker's own `ttl` on the span.** It would need a second array kept index-aligned with
  the locators. The call's `ttl` is recorded, and `cache_creation_long_ttl_tokens` shows whether any long
  entries were written, so only a marker that overrides the call's class goes unrecorded.
- **Sending `mode: "implicit"` for `automatic: true` on OpenAI.** It states the setting on the wire, but
  implicit caching is OpenAI's default, so it changes nothing there, and a server that does not accept
  the field would reject every call from a config that sets `automatic: true` for Anthropic.
- **Sending nothing for `ttl: "short"` on OpenAI.** `"30m"` is OpenAI's current default and only
  request-level value, so the request would behave the same, and a shared config would also work on
  servers that reject `prompt_cache_options`. But the call's lifetime would then follow OpenAI's default if
  it changed, though the caller chose a class, and §8.2 sends `"5m"` for `short` though that is
  Anthropic's default too.
- **A model allowlist for OpenAI's `prompt_cache_options`.** It would go stale with each model release. The
  mapping sends the field when the caller asks for it, and the provider decides.
- **Rejecting more than four markers on OpenAI.** OpenAI does not reject them; it keeps the latest four. A
  pre-send rejection would refuse a request the provider accepts.
- **Gemini explicit caching (`cachedContents`).** It is a resource with its own lifecycle, created and
  deleted outside `complete()`, and Google documents it on the legacy `generateContent` surface. It needs
  its own design.

## Open questions

1. **If OpenAI shows several assistant text parts differently from their joined text.** An `assistant`
   message on which a breakpoint lands goes out as parts, and an unmarked one as the joined string (§8.1).
   No OpenAI page says whether the model sees the two the same (*Vendor facts*, re-checked on
   2026-12-05). If it does not, marking would change what the model reads, against §3's rule that a marker
   affects cost only. Two ways out, to be chosen only if a difference is shown: send every `assistant`
   message with a block list as parts, marked or not, so the form never depends on a marker, at the cost
   of changing unmarked wire bytes and fixtures 043, 053 and 107; or revisit how a marked `assistant`
   message goes out.

## Out of scope

- Gemini explicit caching (`cachedContents`).
- OpenAI's Responses API and its `prompt_cache_options.prewarm`.
- Anthropic on Amazon Bedrock, which rejects the top-level `cache_control`.
- A portable form of `prompt_cache_key`; it rides as an OpenAI extras key.
- Cache markers in prompt management, such as a template marking its own breakpoints.
