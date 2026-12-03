# 0129: Prompt Caching Across Providers

- **Status:** Draft
- **Author:** Chris Colinsky
- **Created:** 2026-11-17
- **Targets:**
  - spec/llm-provider/spec.md: modifies §3 (a message MAY carry a `cache_breakpoint` marker, which lands on the
    last element the mapping sends for the message that can carry it; markers on one element make one
    breakpoint, and `long` wins; a marker with nowhere to land sends nothing); modifies §3.1.1 and §3.1.2 (a text or image block MAY carry the marker);
    modifies §4 (a `Tool` MAY carry the marker); modifies §6 (a new declared `RuntimeConfig` field
    `prompt_cache`; the two portable TTL classes; `usage.prompt_tokens` counts every input token, cached and
    written included, in every mapping; a new optional `usage.cache_creation_long_ttl_tokens` counts the
    cache writes made with the `long` class; clause (b) manages a field only while the mapping produces
    it); modifies §7 (*Malformed usage counter*'s derived-value rule covers a derived `prompt_tokens`);
    modifies §8.1.1 (`prompt_cache` realizes as `prompt_cache_options`, a managed field;
    `automatic: true` sends nothing, and the `long` class reaches only the breakpoints; a server without
    the feature may reject what is sent; a marker realizes as `prompt_cache_breakpoint` on a content part,
    and a marked string-content message goes out as a one-part array; a message marker goes on the
    message's last content part; a marker on a `Tool` has no wire form); modifies §8.1.2 (`usage.cache_creation_tokens` ←
    `prompt_tokens_details.cache_write_tokens`); modifies §8.2.1 (`prompt_cache.automatic` realizes as the
    top-level `cache_control`, a managed field; a marker realizes as `cache_control` on the marked tool or
    block, or on a marked message's last block that can carry it, `tool_use` blocks included; a marked `system` message sends `system` as one text block per system message; a
    request with more than four breakpoints is rejected before sending); modifies §8.2.1.1 (a marked
    string-content message goes out as a one-block array); modifies §8.2.2 (`usage` counts cache reads and
    writes in `prompt_tokens` and maps them to `cached_tokens` and `cache_creation_tokens`, and the
    one-hour writes to `cache_creation_long_ttl_tokens`, replacing the cache-token note; a `null` cache
    counter counts as not carried); modifies §8.2.5.1 (the prompt-augmentation directive is its own unmarked
    `system` block when `system` is an array); modifies §8.2.6 (a `null` cache counter in `message_delta`
    replaces nothing); modifies §8.3.1 (Gemini sends nothing for `prompt_cache` or a marker); modifies
    §8.3.2 (its cache fields are no longer called implicit-cache fields); modifies §10 (adds the
    out-of-scope items below)
  - spec/observability/spec.md: modifies §3.4 (reserves `cache_breakpoints`); modifies §5.5.3.1 (the
    cache-creation attribute's description no longer limits it to explicit cache-control providers; adds
    `openarmature.llm.cache_creation.long_ttl.input_tokens`); adds §5.5.16 (the span records the caller's
    `prompt_cache` settings and where its markers sit); modifies §5.5.7 (the typed event carries both);
    modifies §8.4.3 (the Langfuse Generation's usage reports cache reads and writes as their own keys,
    `input_cache_read`, `input_cache_creation` and, for long-lifetime writes, `input_cache_creation_1h`,
    sent in `usageDetails`, and `input` leaves them out; the cache settings map to
    `generation.modelParameters` and the marker locators to `generation.metadata`)
  - spec/graph-engine/spec.md: modifies §6 (`LlmCompletionEvent` and `LlmFailedEvent` gain `prompt_cache`
    and `cache_breakpoints`; the `input_messages` row leaves the marker out; the `usage` row names
    `cache_creation_long_ttl_tokens`)
  - spec/conformance-adapter/spec.md: modifies §5.1 (defines the `tools` key observability fixtures
    already pass to `calls_llm`); modifies §5.5 (the observability `mock_llm` mapping form takes
    `mapping: openai | anthropic`, so a fixture can drive the §8.2 wire; an event's `prompt_cache` is an
    exact position); modifies §8.4 (lists `prompt_cache` among the exact positions)
  - docs/compatibility.md: the *OpenAI Chat Completions API* and *Anthropic Messages API* rows record the
    prompt-caching facts under *Vendor facts*, and the *Langfuse SDK* row records the usage-bucket rule,
    the key names and the `usageDetails` field, each re-verified on the accept day
  - spec/llm-provider/conformance/084-anthropic-stream-text.{yaml,md} (its usage now reports
    `cached_tokens: 0` and `cache_creation_tokens: 0`; its header and failure list no longer say the
    cache counts stay unpromoted)
  - spec/llm-provider/conformance/108 to 117 (new)
  - spec/observability/conformance/028-caller-metadata-namespace-rejection.yaml (adds
    `rejects_reserved_oa_name_cache_breakpoints`)
  - spec/observability/conformance/040-llm-cache-attribute-emission.{yaml,md} and
    042-llm-cache-attribute-reported-zero.{yaml,md} (their notes, and 040's
    `cache_creation_attribute_absent_for_openai_compatible` predicate, now say the mock reports no
    `cache_write_tokens`, not that §8.1.2 leaves the field absent)
  - spec/observability/conformance/061-llm-completion-event-output-content-populated.yaml (its `tools`
    entry moves from OpenAI's wire shape to §4 fields)
  - spec/observability/conformance/148-langfuse-generation-usage-omits-input-on-null-counter.yaml (its
    header no longer calls the Generation's usage a fixed record)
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
cost setting: it does not change what the model answers, so a mapping that cannot honor it MUST NOT reject
it.

**Managed while produced.** §6 *Managed-field collision* manages a clause (b) field "while the declared
field is set". A `prompt_cache` can be set and still produce no wire key, as `{ttl: "long"}` does under
§8.1. The gloss changes to "while the mapping produces it": when the mapping emits no such key, because the
declared field is absent or because its value produces none, the field is not managed and a colliding
extras key rides untouched.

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
last block is marked too. Markers that land on one element MUST make one breakpoint there. When their
lifetime classes differ, `long` applies: a long-lived entry also serves reads within the short lifetime, so
both markers are honored, and taking `short` would shorten a cache a marker asked to keep.

**A marker that lands nowhere.** A marker affects cost only, so a mapping MUST NOT reject a request because
a marker has nowhere to go on its wire, as §6 rules for `prompt_cache`. A marker on a `Tool` under §8.1, on
a message as above, or on a block the mapping drops, such as an empty signed text block under §3.1.7, sends
nothing. The request is otherwise sent as the same request unmarked would be, and the span still records
the marker's locator (observability §5.5.16).

The marker is request-side only. A mapping MUST NOT set it on a `Response`.

The marker belongs to the request the caller builds. It does not change §3's validation: a marked message
is valid exactly when the same message unmarked is. The one new pre-send rejection is §8.2's
four-breakpoint limit.

The marker is not payload. Observability §5.5.1 serializes a message and its blocks by closed field lists,
which already leave it out. The typed event's `input_messages` row (graph-engine §6) gains the same
rule: its records MUST NOT carry the marker on a message or a block. So neither payload surface changes
when a message is marked, and the positions are recorded by `cache_breakpoints` (§5.5.16, below).

### llm-provider §6: `usage.prompt_tokens`

The §6 `usage` description gains one sentence:

> `prompt_tokens` counts every input token the call sent, including tokens read from a cache and tokens
> written to one. `cached_tokens` and `cache_creation_tokens` break out those two parts, so each is at most
> `prompt_tokens`.

Both cache fields cover a read or write under any caching mode. §8.3.2 still calls them "the §6
implicit-cache fields" and says explicit caches are "out of scope for" them; both phrases go, and its
reason for leaving `cache_creation_tokens` absent becomes that Gemini's `usageMetadata` reports no
cache-write count.

The record gains one optional field, `cache_creation_long_ttl_tokens`:

> `cache_creation_long_ttl_tokens` is the part of `cache_creation_tokens` written with the `long` lifetime
> class, so it is at most `cache_creation_tokens`. It is absent when the provider does not report its cache
> writes by lifetime, and `0` is a reported zero. A malformed value is not reported (§7 *Malformed usage
> counter*).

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
table. A marked message whose `content` is a string goes out with its content as a one-element array,
`[{type: "text", text: <content>, prompt_cache_breakpoint: {...}}]`; an unmarked message keeps the string
form. This applies to every role whose OpenAI form accepts a text part: `system`, `user`, `assistant` and
`tool`. A marked message whose `content` is a list of blocks takes the breakpoint on its last content part
after the §8.1.1 thinking strip and the §3.1.7 drop. Tool calls are not content parts, so a marked
tool-call-only `assistant` message, or one the strip leaves with tool calls and no part, sends nothing for
the marker (§3 *A marker that lands nowhere*). An `assistant` message's text blocks map one to one onto
text parts (§8.1.1.1), so a marked text block marks its own part, and the blocks after it stay outside that
prefix. A marker on a `Tool` has no OpenAI wire form and sends nothing.

OpenAI writes at most four breakpoints per request. With more, it keeps the latest ones, so the mapping
MUST send every marker and MUST NOT reject a request for carrying more than four.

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
a string goes out with that string as a one-element text-block array, so there is a block to mark; an
unmarked message keeps the string form. `cache_control` goes on the last block of the wire content,
skipping thinking and redacted-thinking blocks, which cannot carry it. So a marked assistant message with
tool calls caches through its last `tool_use` block, whatever its content holds. A marked message with no
block left to carry it, an assistant message holding only thinking blocks, sends nothing for the marker
(§3 *A marker that lands nowhere*).

**Marked system messages.** When any `system` message carries the marker, the `system` field goes out as
an array with one text block per system message, in order. Each block holds that message's text, and every
block but the last ends with `\n\n`, so the blocks' texts concatenate to the string §8.2.1 *System
extraction* sends today. `cache_control` goes on the block of each marked message. With no marked system
message, `system` keeps the string form, so an unmarked request's wire bytes do not change.

One block per message keeps each breakpoint where the caller put it. A single joined block would move the
breakpoint to the end of the last system message, so a fixed system prompt that is marked and followed by
a system message that changes per call would write a new cache entry on every call and never read one.

§8.2.5.1's prompt-augmentation fallback appends a schema directive to `system`. When `system` goes out as
an array, the directive MUST be a text block of its own after the system messages' blocks, with no
`cache_control`. Those blocks keep the text they have without it, so a breakpoint on any of them caches
the same prefix whether or not the fallback runs.

**The breakpoint limit.** Anthropic accepts at most four breakpoints per request, and automatic caching
takes one of them. The mapping counts the `cache_control` entries it would send, plus one when it sends the
top-level field, and MUST reject a request whose count exceeds four before sending, with
`provider_invalid_request`. The count is of entries, not markers: markers merged onto one element count
once, and a marker that lands nowhere counts zero. Anthropic's other limits stay with Anthropic and map by §8.2.3, among them its
rule that a longer-lived breakpoint precede a shorter one.

**Usage.** §8.2.2's `usage` bullet changes to:

> - `usage.prompt_tokens` ← `input_tokens` + `cache_read_input_tokens` + `cache_creation_input_tokens`. A
>   cache counter the response does not carry adds nothing. A counter that is present but malformed makes
>   `prompt_tokens`, and so `total_tokens`, not reported (§7 *Malformed usage counter*).
> - `usage.cached_tokens` ← `cache_read_input_tokens`, and `usage.cache_creation_tokens` ←
>   `cache_creation_input_tokens`, each when present; `0` is a reported zero.
> - Anthropic types both cache counters as a number or `null`. A cache counter whose value is `null` is
>   treated as not carried: it adds nothing to `prompt_tokens` and leaves its §6 field absent.
> - `usage.cache_creation_long_ttl_tokens` ← `cache_creation.ephemeral_1h_input_tokens` when the
>   `cache_creation` object is present; absent when the object is absent or `null`.
> - `usage.completion_tokens` ← `output_tokens`, and `usage.total_tokens` ← `prompt_tokens` +
>   `completion_tokens`, as today.

The cache-token note that leaves both cache fields absent is removed. On a streamed call the counts come
from the usage §8.2.6 merges. `message_start` carries the cache counters and the `cache_creation` object,
and `message_delta` usage carries no `cache_creation` object, so the merge keeps the one `message_start`
sent. §8.2.6's merge gains the `null` rule: a `message_delta` cache counter whose value is `null` is not
carried, so it does not replace the count `message_start` sent.

**§7.** *Malformed usage counter* says a derived total whose addend is not reported is itself not reported.
It gains a sentence for the derived `prompt_tokens`: the same holds, except that a §8.2 cache counter the
response does not carry adds nothing, because a response with no caching carries none. A malformed cache
counter still makes `prompt_tokens` not reported, and a mapping MUST NOT substitute `input_tokens` alone.

### llm-provider §8.3: Gemini

Gemini caches implicitly on its 2.5 and later models and has no request field to turn that on, off, or
give it a lifetime. Its explicit cache is a separate resource the caller creates and then references, out
of scope here. The §8.3 mapping therefore sends nothing for `prompt_cache` and nothing for a marker, and
says so in §8.3.1. Its usage mapping is unchanged.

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
a locator names the same message there. Locators appear in the order their elements end in the request:
tools in list order, then messages in order, and within a message its marked blocks in order, then the
message itself when it is marked.

The attributes describe the request in OA's own terms, not any mapping's wire form. A marker that lands
nowhere on the wire, such as one on a `Tool` under §8.1, still has a locator, and a Gemini call still carries all three. A marker's own `ttl` is
not recorded.

The attributes are settings and positions, not content, so `disable_provider_payload` does not gate them,
as it does not gate the tool-call identity attributes (§5.5.10). `disable_genai_semconv` gates the §5.5.2
request-parameter attributes and the §5.5.3 response set, and these are in neither, so it does not gate
them either. As with §5.5.2's attributes, absence means the setting was
not supplied, and under call-level retry each attempt's span records its own request after any
per-attempt override.

**graph-engine §6.** The span renders from the typed event, so `LlmCompletionEvent` and `LlmFailedEvent`
each gain two fields:

| Field | Type | Description |
|---|---|---|
| `prompt_cache` | mapping | The `prompt_cache` subfields the caller supplied, keyed `automatic` and `ttl`. Absence is meaningful, as for `request_params`. Empty when the call supplied none. |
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

The keys travel in the Generation's `usageDetails`, Langfuse's open usage map. Its older `usage` field is a
fixed record of `input`, `output` and `total`, deprecated in the Langfuse API, and drops any other key. The
§8.4.3 rows keep their `generation.usage` labels and gain a sentence: the Generation's usage MUST be sent
as `usageDetails`, as §8.4.5 and §8.4.7 already send theirs.

The §8.4.3 usage rows change to:

| OA attribute (per §5.5) | Langfuse Generation field |
|---|---|
| `openarmature.llm.usage.prompt_tokens` (and `gen_ai.usage.input_tokens`), less `openarmature.llm.cache_read.input_tokens` and `openarmature.llm.cache_creation.input_tokens` | `generation.usage.input` |
| `openarmature.llm.cache_read.input_tokens` | `generation.usage.input_cache_read` |
| `openarmature.llm.cache_creation.input_tokens`, less `openarmature.llm.cache_creation.long_ttl.input_tokens` | `generation.usage.input_cache_creation` |
| `openarmature.llm.cache_creation.long_ttl.input_tokens` | `generation.usage.input_cache_creation_1h` |

`output` and `total` map as today, from `completion_tokens` and `total_tokens`. When every counter is
reported, `total` equals the sum of the buckets. When one is not, `total` is still the provider's
`total_tokens`, not a sum. The omission rule after the table covers the three new keys: each is omitted
when its source counter is not reported. A counter that is not reported subtracts nothing. When the
counter a key starts from is not reported, that key is omitted and the others are still sent. A key whose
subtraction comes out negative, because the provider reported more cached tokens than input tokens or
more long-lifetime writes than writes, is omitted too. The paragraph's "Langfuse `Usage` record" becomes "Langfuse usage map", since the
Generation's usage now carries more than the three fixed counters.

`input_cache_read` and `input_cache_creation` are the key names Langfuse's built-in price definitions carry
for every OpenAI, Anthropic and Gemini model that prices a cache read or write, so one pair serves every
mapping. `input_cache_creation` carries the short-lifetime write price. `input_cache_creation_1h` carries the
long-lifetime price, and only Anthropic definitions have it. That matches the mappings: only §8.2 reports
the long part, so the key reaches Langfuse only for Anthropic calls.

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

Fixture 061 moves to the §4 form. Its assertions do not read the tool list, so its outcome does not
change.

### conformance-adapter §5.5: an Anthropic mock for observability fixtures

The observability `mock_llm` presents an OpenAI-compatible provider, so no observability fixture can
produce `cache_creation_long_ttl_tokens`. Its mapping form gains one key:

> **`mapping: openai | anthropic`**: the llm-provider §8 wire mapping the mock presents. Its `responses`
> carry that mapping's real response shapes, and `calls_llm` binds a provider using that mapping. Absent,
> it is `openai`, as today. `capabilities` keeps its meaning under `openai`; a fixture under `anthropic`
> does not set it.

### Vendor facts

Checked on 2026-11-17, with the cache-write facts and OpenAI's request-level `ttl` checked on 2026-12-03.
All are to be re-checked on the accept day:

- **Anthropic** ([prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)):
  - The top-level `cache_control: {type: "ephemeral", ttl?}` turns on automatic caching. It places the
    breakpoint on the last cacheable block and moves it forward as a conversation grows.
  - `cache_control` goes on tool definitions, `system` blocks and message content blocks, including tool
    use and tool results.
  - There are at most four breakpoints, and the automatic one uses a slot; with four explicit breakpoints,
    automatic caching returns a 400.
  - `ttl` is `5m`, the default, or `1h`. Longer-lived entries must precede shorter ones.
  - Thinking blocks and empty text blocks cannot carry `cache_control`.
  - `system` takes a string or an array of text blocks. The Messages reference and the caching guide do
    not say whether Anthropic adds anything between several `system` blocks.
  - `input_tokens` counts only the tokens after the last breakpoint, and total input is
    `cache_read_input_tokens + cache_creation_input_tokens + input_tokens`.
  - `usage.cache_creation` (nullable) splits the writes by lifetime into `ephemeral_5m_input_tokens` and
    `ephemeral_1h_input_tokens`, which sum to `cache_creation_input_tokens`. A five-minute write costs
    1.25× the base input price, a one-hour write 2×, and a cache read 0.1× (less on some models).
  - On a stream, `message_start` carries a `Message`, whose usage type includes `cache_creation`.
    `message_delta` usage (`MessageDeltaUsage`) has the flat counters only.
  - A prompt below the model's minimum cacheable length is processed without caching and no error.
- **OpenAI** ([Chat Completions reference](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create),
  [prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)):
  - `prompt_cache_options: {mode?: "implicit" | "explicit", ttl?}` on the request, for `gpt-5.6` and later.
    The Chat Completions reference lists `ttl: "30m"` only: "Defaults to `30m`, which is currently the
    only supported value."
  - `prompt_cache_breakpoint: {mode: "explicit", ttl?: "30m" | "12h"}` on text, image, audio and file
    content parts of any role.
  - At most four breakpoints are written per request. In implicit mode, that is the latest three explicit
    ones plus the implicit one.
  - `prompt_cache_retention` is deprecated in favor of `prompt_cache_options.ttl`.
  - Neither page says whether a model before `gpt-5.6` rejects or ignores `prompt_cache_options` and
    `prompt_cache_breakpoint`. To be checked on the accept day.
  - Usage adds `prompt_tokens_details.cache_write_tokens` beside `cached_tokens`. The Chat Completions
    `prompt_tokens_details` has no split of writes by lifetime; the guide documents one for the Responses
    API only.
  - For `gpt-5.6` and later, a 30-minute write costs 1.25× the uncached input rate and a 12-hour write
    2.5×. These are the whole rate for the token, not a fee on top of input.
  - The guide describes breakpoints for the Responses API only, and the reference lists them on Chat
    Completions. This proposal follows the reference.
- **Gemini** ([context caching](https://aistudio.google.com/docs/caching?generate-content=true)):
  implicit caching is on by default for 2.5 and later, with no request control. Explicit caching uses the
  `cachedContents` resource.
- **Langfuse** ([token and cost tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking),
  [built-in model prices](https://github.com/langfuse/langfuse/blob/main/worker/src/constants/default-model-prices.json)),
  checked on 2026-12-03:
  - Usage keys are mutually exclusive buckets: `input` excludes every `input_*` value, and overlapping
    buckets count usage and inferred cost twice.
  - A flat usage map is stored unchanged, so its values must already be exclusive. Langfuse subtracts
    cache counts from `input` itself only for an OpenAI-shaped usage object or OTel `gen_ai.usage.*`
    attributes.
  - Inferred cost prices each bucket at the model definition's price for that key.
  - Every built-in OpenAI, Anthropic and Gemini definition that prices a cache read carries
    `input_cache_read`, and every one that prices a cache write carries `input_cache_creation`. Other key
    names for the same bucket carry the same price.
  - Anthropic definitions also carry `input_cache_creation_5m` and `input_cache_creation_1h`.
    `input_cache_creation` has the five-minute price, and `input_cache_creation_1h` the one-hour price. No
    OpenAI or Gemini definition carries a one-hour key.

## Conformance test impact

One harness change: the observability `mock_llm` takes `mapping: anthropic`. `calls_llm`'s `tools` key,
already in use, gets a definition (above). The llm-provider cases use `expected_wire_request` and
`expected_wire_request_includes`, `expected_wire_request_absent_keys`, `expected.response.usage` and
`usage_absent_keys`, and `raises`.

| # | Mapping | Cases |
|---|---|---|
| 108 | anthropic | `prompt_cache: {automatic: true}` sends `cache_control: {type: "ephemeral"}` at the top level; with `ttl: "short"`, `{type: "ephemeral", ttl: "5m"}`; with `ttl: "long"`, `{type: "ephemeral", ttl: "1h"}`. `automatic: false`, and `ttl` alone, send no top-level `cache_control`. |
| 109 | anthropic | Markers on a `Tool`, a `system` message, a string-content `user` message, a text block and a `tool` message: each realizes as `cache_control` where the §8.2 table puts it, and a marker's `ttl` overrides the call's. No case carries more than four markers. An unmarked string-content message keeps the string form. A marked assistant message ending in a thinking block takes the breakpoint on its last text block, and one ending in a redacted-thinking block likewise. A marked assistant message with tool calls takes it on its last `tool_use` block, both with string content and with `[thinking, text]` content. A marked tool-call-only assistant message takes it on its last `tool_use` block. A marked `user` message with a text block and then an image block takes it on the image block. A marked message whose last block is also marked, one marker `short` and the other `long`, sends one `cache_control` on that block, with `ttl: "1h"`. Two system messages with only the first marked send `system` as two text blocks: the first holds its text plus `\n\n` and carries `cache_control`, and the second holds its text alone. With no marked system message, `system` is a string. Under `llm_prompt_augmentation_fallback`, a call with a marked system message keeps that block's text and `cache_control`, and the schema directive follows in a block with no `cache_control`; the directive's text is not asserted. |
| 110 | anthropic | Four markers with no automatic caching are sent. Four markers with `automatic: true` are rejected before sending. Five markers that make four entries, because a marked message's last block is also marked, are sent, with one `cache_control` on that block. A marked assistant message holding only a thinking block, and a marked signed empty text block in an assistant message, send no `cache_control` and do not count: with four other markers, each request is sent, and equals the same request with those two markers removed. |
| 111 | anthropic | Usage: `input_tokens: 20`, `cache_read_input_tokens: 1000`, `cache_creation_input_tokens: 500` give `prompt_tokens: 1520`, `cached_tokens: 1000`, `cache_creation_tokens: 500`. A response with no cache counters keeps `prompt_tokens` equal to `input_tokens`, with both cache fields absent. `cache_read_input_tokens: null` counts as not carried: `prompt_tokens` is `input_tokens` plus the write count, and `cached_tokens` is absent. A malformed cache counter makes `prompt_tokens` and `total_tokens` not reported, while `completion_tokens` and the sound cache field stand. With `cache_creation: {ephemeral_5m_input_tokens: 200, ephemeral_1h_input_tokens: 300}`, `cache_creation_long_ttl_tokens` is `300`; with no `cache_creation` object, or `cache_creation: null`, it is absent. A streamed case takes the counts and the `cache_creation` object from `message_start`. In a second streamed case `message_delta` carries `cache_read_input_tokens: null`, and `cached_tokens` keeps `message_start`'s count. |
| 112 | openai | Each case asserts the exact `prompt_cache_options` object or its absence. `prompt_cache: {automatic: false, ttl: "short"}` sends `{mode: "explicit", ttl: "30m"}`. `{ttl: "short"}` alone sends `{ttl: "30m"}`, with no `mode`. `{automatic: false, ttl: "long"}` sends `{mode: "explicit"}`, with no `ttl`. `{ttl: "long"}` alone sends no `prompt_cache_options`. `{automatic: true}` and `{automatic: true, ttl: "long"}` send no `prompt_cache_options`, and `{automatic: true, ttl: "short"}` sends `{ttl: "30m"}`, with no `mode`. No `prompt_cache` sends no `prompt_cache_options`. |
| 113 | openai | A marked text block and a marked image block carry `prompt_cache_breakpoint: {mode: "explicit"}`, with `ttl: "30m"` where the marker says `short`. In a call with `prompt_cache: {ttl: "long"}`, a marker with no `ttl` of its own carries `ttl: "12h"`. A marked string-content message goes out as a one-part array, for each of `system`, `user`, `assistant` and `tool`. An assistant message with two text blocks, the first marked, sends two parts with the breakpoint on the first only. A marked assistant message with a text block and tool calls takes the breakpoint on its text part. A marked message whose last block is also marked, one marker `short` and the other `long`, sends one `prompt_cache_breakpoint` on that part, with `ttl: "12h"`. A marked tool-call-only assistant message, a marked assistant message holding only a thinking block and tool calls, a marker on a `Tool`, and a marker on a signed empty text block each send nothing: the request equals the same request with that marker removed. |
| 114 | openai | Usage: `prompt_tokens_details: {cached_tokens: 800, cache_write_tokens: 200}` gives `cached_tokens: 800` and `cache_creation_tokens: 200`, with `cache_creation_long_ttl_tokens` absent. `cache_write_tokens: 0` gives `cache_creation_tokens: 0`. |
| 115 | gemini | `prompt_cache` with both subfields, and markers on a message, a block and a tool, change nothing on the wire: the request equals the unmarked one. So does a marker on a signed empty text block, which is sent with its signature as unmarked. |
| 116 | anthropic | Managed fields. With `automatic: true`, an extras `cache_control` equal to the produced one is a no-op, and a conflicting one is rejected before sending. With no `prompt_cache`, with `{automatic: false}`, and with `{ttl: "short"}` alone, the mapping produces no top-level `cache_control`, and an extras `cache_control` is sent verbatim. |
| 117 | openai | Managed fields. With `{automatic: false}`, an extras `prompt_cache_options` equal to the produced one is a no-op, and a conflicting one is rejected before sending. With no `prompt_cache`, with `{automatic: true}` alone, and with `{ttl: "long"}` alone, the mapping produces no `prompt_cache_options`, and an extras one is sent verbatim. An extras `prompt_cache_key` rides untouched. |
| observability 028 | (none) | Adds `rejects_reserved_oa_name_cache_breakpoints`: caller metadata with the bare key `cache_breakpoints` is rejected at the `invoke()` boundary. |
| observability 162 | openai, anthropic | Langfuse usage keys, sent in `usageDetails`. Under `mapping: openai`: `prompt_tokens: 1000` with `cached_tokens: 600` and `cache_write_tokens: 300`, and `completion_tokens: 5`, render `{input: 100, input_cache_read: 600, input_cache_creation: 300, output: 5, total: 1005}`, with `input_cache_creation_1h` absent, and the span carries `openarmature.llm.usage.prompt_tokens: 1000`, `openarmature.llm.cache_read.input_tokens: 600` and `openarmature.llm.cache_creation.input_tokens: 300`. With `cached_tokens: 800` alone, `input` is `200`, `input_cache_read` is `800`, and `input_cache_creation` is absent. With `prompt_tokens` not reported, `cached_tokens: 800`, `completion_tokens: 5` and `total_tokens: 1005`, `input` is absent, `input_cache_read` is `800`, `output` is `5` and `total` is `1005`. With `prompt_tokens: 100` and `cached_tokens: 800`, `input` is omitted and `input_cache_read` is `800`. Every OpenAI case asserts `openarmature.llm.cache_creation.long_ttl.input_tokens` absent from the span. Under `mapping: anthropic`, `input_tokens: 20`, `cache_read_input_tokens: 1000` and `cache_creation_input_tokens: 500` split as `{ephemeral_5m_input_tokens: 200, ephemeral_1h_input_tokens: 300}`, and `output_tokens: 5`, render `{input: 20, input_cache_read: 1000, input_cache_creation: 200, input_cache_creation_1h: 300, output: 5, total: 1525}`, and the span carries `openarmature.llm.usage.prompt_tokens: 1520`, `openarmature.llm.cache_read.input_tokens: 1000`, `openarmature.llm.cache_creation.input_tokens: 500` and `openarmature.llm.cache_creation.long_ttl.input_tokens: 300`. |
| observability 163 | openai | Cache settings. A call with `config: {prompt_cache: {automatic: false, ttl: "long"}}`, a marked `Tool` at index 0, a marked message at index 0 and a marked text block at `messages[1].content[1]` emits `openarmature.llm.request.prompt_cache.automatic: false`, `openarmature.llm.request.prompt_cache.ttl: "long"` and `openarmature.llm.request.cache_breakpoints: ["tools[0]", "messages[0]", "messages[1].content[1]"]` with `disable_provider_payload` at its default. Its Langfuse generation carries `modelParameters.prompt_cache_automatic: false`, `modelParameters.prompt_cache_ttl: "long"` and `metadata.cache_breakpoints` with the same list, and its `LlmCompletionEvent` carries `prompt_cache: {automatic: false, ttl: "long"}` and the same `cache_breakpoints`. A call with `{ttl: "short"}` alone emits the `ttl` attribute and `modelParameters.prompt_cache_ttl` only, and its event's `prompt_cache` is exactly `{ttl: "short"}`. A call marking `messages[1].content[0]` and `messages[1]` lists `["messages[1].content[0]", "messages[1]"]`. A call with neither settings nor markers emits none of the three attributes and none of the three Langfuse fields, and its event carries `prompt_cache: {}` and `cache_breakpoints: []`. A call with `disable_genai_semconv: true` still emits all three attributes. A call whose only marker sits on a `Tool` sends no breakpoint and still emits `cache_breakpoints: ["tools[0]"]`. A marked call whose mock returns HTTP 400 fails; its error span and failed generation still carry its settings and locators, and its `LlmFailedEvent` carries its `prompt_cache` and `cache_breakpoints`. |

Fixture 084 changes: its mock usage carries both Anthropic cache counters at `0`, so it now asserts
`cached_tokens: 0` and `cache_creation_tokens: 0`, and its `usage_absent_keys` becomes
`[cache_creation_long_ttl_tokens]`, since the mock carries no `cache_creation` object. Its header's "not
promoted to the §6 cache fields" and its md's matching failure bullet are rewritten: the counts are now
promoted.

Observability fixtures 040 and 042 keep their assertions. Their notes that §8.1.2 leaves
`cache_creation_tokens` absent change to say the mock reports no `cache_write_tokens`, and 040's
`cache_creation_attribute_absent_for_openai_compatible` predicate becomes
`cache_creation_attribute_absent_without_write_count`. Fixture 041 needs no change: its mock carries no
cache field, and its notes say nothing about §8.1.2's write count. Fixture 148's header, which calls the
Generation's usage a fixed record of three counters, is rewritten for the usage map. Fixture 023, whose
usage has no cache counters, still renders `input` equal to `prompt_tokens`.

## Versioning

MINOR. The new field and marker are additive. Two reported numbers change for the Anthropic mapping:
`prompt_tokens` now includes cache reads and writes, and the two cache fields are populated. A caller that
already sent `cache_control` through extras sees a larger, correct `prompt_tokens`. Every surface that
reads it moves with it: a token budget's input bound (observability §5.5.15) can now be exceeded by a
cached call that stayed under it before, and the input-token histogram (§11.2) records the larger count.
One OpenAI number
changes: `cache_creation_tokens` is populated where it was absent. In Langfuse, a generation that read or
wrote a cache reports a smaller `input` beside the new `input_cache_read` and `input_cache_creation` keys,
so its inferred cost drops to the provider's cache prices. An Anthropic generation that wrote with the
`long` class also reports `input_cache_creation_1h`, priced at the one-hour rate. The new usage field, the
span attributes, the typed-event fields, the Langfuse fields and the two harness keys are additive.

## Alternatives considered

- **Do nothing.** Callers keep reaching Anthropic's automatic caching through extras, have no way to place
  a breakpoint on a block, and keep an undercounted `prompt_tokens`. The undercount alone needs a fix.
- **The knob only, with no marker.** It covers the automatic case, but Anthropic's automatic breakpoint
  sits at the end of the prompt. A change late in a conversation then misses a cache that a breakpoint after
  the tools or the system prompt would still hit. Breakpoints are how a caller caches parts that change at
  different rates.
- **A dedicated explicit-cache usage surface.** 0047's §8.2.2 note anticipated mapping Anthropic's counts
  onto a separate surface, not onto `cached_tokens` and `cache_creation_tokens`. But §6 already describes
  `cache_creation_tokens` as typically populated by providers with explicit cache-control surfaces, and a
  cache read is a cache read whichever mode placed the breakpoint. A second pair of fields would split one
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
- **Recording each marker's own `ttl` on the span.** It would need a second array kept index-aligned with
  the locators. The call's `ttl` is recorded, and `cache_creation_long_ttl_tokens` shows whether any long
  entries were written, so only a marker that overrides the call's class goes unrecorded.
- **Sending `mode: "implicit"` for `automatic: true` on OpenAI.** It states the setting on the wire, but
  implicit caching is OpenAI's default, so it changes nothing there, and a server that does not accept
  the field would reject every call from a config that sets `automatic: true` for Anthropic.
- **A model allowlist for OpenAI's `prompt_cache_options`.** It would go stale with each model release. The
  mapping sends the field when the caller asks for it, and the provider decides.
- **Rejecting more than four markers on OpenAI.** OpenAI does not reject them; it keeps the latest four. A
  pre-send rejection would refuse a request the provider accepts.
- **Gemini explicit caching (`cachedContents`).** It is a resource with its own lifecycle, created and
  deleted outside `complete()`, and Google documents it on the legacy `generateContent` surface. It needs
  its own design.

## Open questions

None.

## Out of scope

- Gemini explicit caching (`cachedContents`).
- OpenAI's Responses API and its `prompt_cache_options.prewarm`.
- Anthropic on Amazon Bedrock, which rejects the top-level `cache_control`.
- A portable form of `prompt_cache_key`; it rides as an OpenAI extras key.
- Cache markers in prompt management, such as a template marking its own breakpoints.
