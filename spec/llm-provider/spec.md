# LLM Provider

Canonical behavioral specification for the OpenArmature LLM provider abstraction.

- **Capability:** llm-provider
- **Introduced:** spec version 0.4.0

This specification is language-agnostic. Each implementation (Python, TypeScript, …) maps its own idioms
onto the behavioral contract described here. Conformance is verified by the fixtures under `conformance/`.

Normative keywords follow BCP 14 ([RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119), [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)): MUST, SHOULD, MAY and the rest are normative **only when in all capitals** — a lowercase use is prose, not a requirement.

---

## 1. Purpose

The LLM provider capability defines a uniform request/response surface for sending messages to a
Large Language Model and receiving its response. It is the substrate every higher-level LLM
capability composes against — tool systems, prompt management, evaluation harnesses, agent loops.

The substrate is intentionally narrow:

- A provider is **stateless**. It does not maintain conversation history; the caller passes the full
  message list on every call.
- A provider does **not** loop on tool calls. If the assistant returns tool calls, the caller is
  responsible for executing the tools and making a follow-on `complete()` with the results.
- A provider does **not** handle retry, rate limiting, fallback, or routing. Those are pipeline-
  utilities concerns and compose above the provider via middleware.
- A provider is **bound to a single model identifier**. Switching models means constructing a new
  provider, not passing a different argument per call. (Implementations MAY offer convenience
  factories that produce per-model providers from shared credentials; that is a constructor concern,
  not a behavioral one.)

Every constraint above is a deliberate scope cut. The narrower the provider surface, the easier it is
to swap implementations, mock for tests, and stack pipeline utilities on top.

**Transparency.** Per charter §3.1 principle 8 ("Transparency over abstraction"), the provider
abstraction surfaces a normalized shape — `Message`, `Tool`, `Response` — without hiding what the
underlying provider returned. The `Response` record carries the parsed provider response verbatim
alongside the normalized fields (§6 `raw`), and the §7 error categories preserve the underlying
provider exception as cause. Users who need provider-specific fields (logprobs, content-filter
details, vendor-specific extensions) reach through the abstraction directly; structure is added,
never removed.

## 2. Concepts

**Message.** A typed entry in a conversation. The four message kinds are `system`, `user`,
`assistant`, and `tool`. Each kind carries kind-specific content as defined in §3.

**Tool.** A function the model may request the user execute. A tool definition is a record of `name`,
`description`, and `parameters` (a JSON Schema describing the argument shape).

**Tool call.** A request from an assistant message to invoke a named tool with structured arguments.
The user is responsible for executing the tool and returning the result via a `tool` message bearing
the corresponding `tool_call_id`.

**Provider.** An object that, given a sequence of messages and an optional set of tools, returns a
single assistant message wrapped in a `Response`. A provider is bound to a specific model identifier.

**Response.** The result of a provider call: the assistant message, a finish reason, and usage
information.

## 3. Message shape

A message is a record with the following fields:

| Field | Required | Description |
|---|---|---|
| `role` | yes | One of `"system"`, `"user"`, `"assistant"`, `"tool"`. Discriminator. |
| `content` | conditional (see below) | Text content of the message, OR a non-empty ordered sequence of content blocks per §3.1. `user` messages MAY carry text or image blocks; `assistant` messages MAY carry text, thinking, and redacted-thinking blocks (per the per-role constraints below). |
| `tool_calls` | only on `assistant` | Ordered list of `ToolCall` records the model is requesting. |
| `tool_call_id` | required on `tool` | The `id` of the matching `assistant` tool call. |
| `cache_breakpoint` | optional | A cache breakpoint marker, a record `{ttl?: "short" \| "long"}` (*Cache breakpoints*, below). Marks the end of a prompt prefix the provider should cache: everything in the request up to and including the marked element. `ttl` is this breakpoint's lifetime class (§6 *Prompt caching*); when absent, the call's `prompt_cache.ttl` applies, and when that is absent too, the provider's default. |

Per-role constraints:

- `system`: `content` MUST be a non-empty string. `tool_calls` MUST be absent. `tool_call_id` MUST be
  absent.
- `user`: `content` MUST be one of:
  - a non-empty string (text-only message), OR
  - a non-empty ordered sequence of content blocks (per §3.1).

  `tool_calls` MUST be absent. `tool_call_id` MUST be absent.
- `assistant`: `tool_calls` MAY be present. If `tool_calls` is present and non-empty, `content` MAY
  be empty (the assistant is purely calling tools); if `tool_calls` is absent or empty, `content`
  MUST be one of:
  - a non-empty string (text-only message), OR
  - a non-empty ordered sequence of content blocks containing `TextBlock` and/or
    `ThinkingBlock` / `RedactedThinkingBlock` entries (per §3.1). `ImageBlock` MUST NOT appear in
    an `assistant` message (image blocks are user-only). Thinking and redacted-thinking blocks
    appear only when a provider mapping surfaces provider-emitted reasoning content (per §3.1.4 /
    §3.1.5).

  `tool_call_id` MUST be absent.

  **An empty response.** In a `Response` (§6) whose `finish_reason` is `"content_filter"`, `"length"`
  or `"error"`, the `assistant` message's content MAY be the empty string with no tool calls. These are
  the finish reasons that report a response cut short: a filter blocked it, the token budget ran out, or
  the provider failed while producing it. A mapping that produces no content for such a response MUST
  use the empty string, not an empty block sequence. A response with any other `finish_reason` and no
  content and no tool calls is malformed and raises `provider_invalid_response` (§7). In a request, an
  `assistant` message with empty content and no tool calls remains invalid and is rejected before
  sending with `provider_invalid_request` (§7); a caller that keeps an empty response in a
  conversation's history decides what that turn says.
- `tool`: `content` MUST be a string (the tool's textual result; serialize structured results to a
  string at the call boundary). `tool_call_id` MUST be present and MUST match the `id` of an
  `assistant` `ToolCall` earlier in the message list. `tool_calls` MUST be absent.

A `ToolCall` record:

| Field | Description |
|---|---|
| `id` | String identifier, unique within the message. The matching `tool` message bears this `id` as `tool_call_id`. For provider-returned tool calls, implementations MUST preserve the provider's `id` verbatim — neither rewriting nor normalizing it. Ids are opaque correlators within a single message list; preserving the original lets users correlate with provider-side logs/billing and persists naturally as conversations are stored, replayed, or routed. |
| `name` | The tool name. MUST match a `Tool.name` declared in the call's `tools` argument under non-error responses; on `finish_reason: "error"`, an unmatched `name` MAY appear (see below). |
| `arguments` | A JSON-serializable mapping of argument names to values. Under non-error responses, MUST be a parsed mapping conforming to the tool's `parameters` schema. Under `finish_reason: "error"`, MAY be `null` (the implementation could not parse the provider's bytes as JSON) or a parsed mapping that does not conform to the schema. |
| `signature` | Optional. An opaque provider-issued reasoning-continuity token, present only when a provider attaches reasoning-continuity signatures to tool calls (e.g. Gemini's `thoughtSignature`). Implementations MUST preserve it verbatim and pass it back to the same provider on round-trip; spec callers MUST NOT construct, modify, or interpret it. Provider-bound (§3.1.7); absent for providers that do not attach signatures to tool calls. |

**Validation timing.** Implementations MUST validate message-shape constraints (per-role required
fields, `tool_call_id` matching, etc.) no later than the `complete()` boundary — before sending to the
provider, and on the response before returning. A constraint over a single message (e.g. a per-role
*required field's presence*) MAY be enforced earlier, at message construction, in implementations
whose message types make it a required field; what MUST hold is that no message-shape-invalid request
reaches the provider. Constraints that span the message list (e.g. a `tool` message's `tool_call_id`
matching the `id` of an earlier assistant `ToolCall`) are enforced at the `complete()` boundary and
raise `provider_invalid_request` (§7). Tool argument validation against the parameters schema happens
at the same boundaries; under non-error responses, a malformed assistant `ToolCall` from the provider
raises `provider_invalid_response` (§7).

**Validation under `finish_reason: "error"`.** A degraded response MAY carry `tool_calls`, and
those tool calls MAY be partially constructed: malformed argument JSON (truncated, syntactically
invalid), `arguments` that don't match the parameters schema, or unmatched `name`. Implementations
MUST NOT raise `provider_invalid_response` in this case — the partial response is the response.
The implementation surfaces what it could parse:

- Tool calls with parseable JSON arguments populate `arguments` as a mapping (whether or not it
  matches the schema).
- Tool calls with unparseable arguments populate `arguments` as `null`. The original bytes are
  available verbatim via `Response.raw`.
- Tool calls with missing or unknown `name` are still surfaced.

Callers iterating `tool_calls` after a successful (non-error) `complete()` can rely on validated
arguments. Callers handling `finish_reason: "error"` SHOULD inspect each tool call before
executing — argument repair (parsing partial JSON, completing truncated braces) is an application
concern, performed against `Response.raw` for the original bytes. The spec deliberately surfaces
malformed data rather than dropping it, so applications can repair-and-continue.

**Cross-provider id round-tripping.** A conversation MAY traverse multiple providers within a
single application — for example, behind an LLM gateway / router that applies fallback strategies
across providers, or when an application explicitly switches providers between conversation rounds.
Tool-call ids are opaque correlators within the message list, not provider-side references;
providers accept arbitrary id strings on inbound requests and only verify that subsequent
`tool_call_id` values match earlier tool calls in the same conversation. Because implementations
preserve provider-supplied ids verbatim (per the `id` field rule above), message lists round-trip
across providers cleanly without id rewriting. Applications that need a unified internal id format
MAY rewrite ids at their own boundary; the spec keeps the abstraction transparent and leaves that
choice to the application.

**Cache breakpoints.** A message, a text block (§3.1.1), an image block (§3.1.2) and a `Tool` (§4) MAY
carry a `cache_breakpoint` marker. A thinking or redacted-thinking block has no marker field: no provider
caches one directly, and both are replayed exactly as received. The marker is request-side only, and a
mapping MUST NOT set it on a `Response`. It affects what the provider caches, and so what the call costs,
never what the model answers.

- **Where a message marker lands.** A marker on a message MUST go on the last element the mapping sends
  for that message that can carry a breakpoint, after any strip and drop the mapping applies (§3.1.7).
  Each §8.X mapping names those elements: on §8.2 they include the message's `tool_use` blocks and
  exclude its thinking and redacted-thinking blocks, and on §8.1 they are the message's content parts,
  which tool calls are not. When the message sends no such element, as a tool-call-only message under
  §8.1 or a thinking-only message under §8.2, the mapping sends nothing for the marker.
- **Markers on one element.** Two markers can land on the same wire element, as when a marked message's
  last block is marked too. Markers that land on one element MUST make one breakpoint there. A marker's
  lifetime class is its own `ttl`, else the call's `prompt_cache.ttl`, and a marker with neither has
  none. The breakpoint MUST carry the longest class any of its markers has, and none when none has one,
  so the provider's default applies. So `long` beats `short`, and either beats no class: a long-lived
  entry also serves reads within the short lifetime, so every marker is honored. The longest-class rule
  holds where the mapping's breakpoints take a lifetime. Where they take none, as on §8.1, the mapping
  MUST NOT send a lifetime on the breakpoint, whatever class the markers have.
- **A marker that lands nowhere.** A mapping MUST NOT reject a request because a marker has nowhere to
  go on its wire, as §6 *Prompt caching* rules for `prompt_cache`. A marker on a `Tool` under §8.1, a
  message marker as above, or a marker on a block the mapping drops, such as an empty signed text block
  under §3.1.7, sends nothing. The request is otherwise sent as the same request unmarked would be, and
  the span still records the marker's locator (observability §5.5.16).
- **A malformed marker.** A marker's `ttl` that is present and not `null` MUST be `"short"` or
  `"long"`. A `null` counts as absent, as §6's null-skip rule has it for declared fields: a `null` `ttl`
  is as if unset, and a `null` `cache_breakpoint` is no marker. A call carrying a marker, on a message, a
  block or a `Tool`, that breaks this rule MUST be rejected at pre-send validation with
  `provider_invalid_request` (§7), as an image block's out-of-range `detail` is. A marker with a subkey
  other than `ttl`, or one that is neither a record nor `null`, is unspecified.
- **Validation.** Beyond a malformed `ttl`, a marker does not change this section's validation: a
  message with a well-formed marker is valid exactly when the same message unmarked is. The one other
  pre-send rejection a marker can cause is §8.2's four-breakpoint limit.
- **Not payload.** A marker is not part of a message's payload. Observability §5.5.1 serializes a message
  and its blocks by closed field lists, which leave it out, and the typed event's `input_messages`
  (graph-engine §6) carries no marker on a message or a block. The span records where the markers sit
  instead (observability §5.5.16).

### 3.1 Content blocks

A **content block** is a typed record with a discriminator field identifying the block type.
The spec defines four block types: text, image, thinking, and redacted-thinking. Text and image
blocks appear in `user` messages (and text blocks in `assistant` messages); thinking and
redacted-thinking blocks appear only in `assistant` messages when a provider mapping surfaces
provider-emitted reasoning content (per §3.1.4 / §3.1.5).

#### 3.1.1 Text block

A text block is a record:

| Field | Required | Description |
|---|---|---|
| `type` | yes | The literal string `"text"`. |
| `text` | yes | A non-empty string, or the empty string when the block carries a `signature` (below). |
| `signature` | optional | An opaque provider-issued reasoning-continuity token, present only when the provider attaches one to a text block (e.g. Gemini's `thoughtSignature` on a text part). Same semantics as `ToolCall.signature`: preserved verbatim, passed back to the same provider, never constructed / modified / interpreted by callers; provider-bound (§3.1.7). |
| `cache_breakpoint` | optional | A cache breakpoint marker (§3 *Cache breakpoints*), under §3's rule for a malformed marker. |

A text block is the content-array equivalent of the text-string form. A user message containing
exactly one text block with text `T` is normatively equivalent to a user message with
`content: T`.

**An empty signed block.** A text block's `text` MAY be the empty string when the block carries a
`signature`. Gemini, streaming a response without a function call, may deliver its thought signature
on a part with empty text (§8.3.6). Implementations MUST keep such a block on
`Response.message.content` and MUST send it back unchanged with the message, as for any signed block
(§3.1.7). An empty text block without a signature is invalid.

#### 3.1.2 Image block

An image block is a record:

| Field | Required | Description |
|---|---|---|
| `type` | yes | The literal string `"image"`. |
| `source` | yes | One of `url` or `inline` (per §3.1.3). |
| `media_type` | conditional | Required when `source` is `inline`; ignored when `source` is `url` (the provider infers the media type from the URL's payload). Implementations MUST accept the IANA media types `image/png`, `image/jpeg`, and `image/webp` at minimum, and MAY accept additional `image/*` media types they document support for. Portable users SHOULD restrict to the three guaranteed types. |
| `detail` | optional | A hint to the provider about the desired image-processing fidelity. One of `"auto"`, `"low"`, `"high"`. Default is `"auto"`. Providers that do not honor a detail hint MUST ignore it without error. |
| `cache_breakpoint` | optional | A cache breakpoint marker (§3 *Cache breakpoints*), under §3's rule for a malformed marker. |

#### 3.1.3 Image source

The `source` field on an image block carries one of two variants:

- **`url`** — the image is referenced by a URL: `{ type: "url", url: <string> }`. The URL MAY
  be `http(s)://`, `data:` (RFC 2397 inline data URI), or another scheme the provider
  documents support for. Implementations MUST pass the URL through to the wire unchanged; the
  spec does not mandate fetching, caching, or transforming URL-form images.
- **`inline`** — the image is provided as base64-encoded bytes:
  `{ type: "inline", base64_data: <string> }`. The `media_type` field on the image block
  (§3.1.2) MUST be present for inline images. Implementations MUST NOT inspect, transcode, or
  re-encode the bytes; they pass through to the wire encoded as the provider's wire format
  expects (§8.1.1.1).

A single image block carries exactly one source — `url` XOR `inline`. The discriminator is
the `type` field on the source itself.

#### 3.1.4 Thinking block

A thinking block is a record:

| Field | Required | Description |
|---|---|---|
| `type` | yes | The literal string `"thinking"`. |
| `text` | yes | The reasoning content the provider emitted. A non-empty string, or the empty string when the block carries a `signature` (below). |
| `signature` | optional | An opaque provider-issued token used by the provider to verify the block on round-trip. Present when the provider attaches the signature to the thinking block itself (e.g. Anthropic). Usually absent when the provider carries reasoning-continuity signatures on sibling parts instead: Gemini's thought summary usually maps to a thinking block with no signature of its own, the signature riding on the adjacent `TextBlock` or `ToolCall`. A Gemini thought part that does carry a signature maps to a thinking block with that signature (§8.3.2). Implementations MUST pass the value through unchanged when present; spec callers MUST NOT construct, modify, or fabricate the field. |

Thinking blocks represent provider-emitted reasoning content. They MAY appear in `assistant`
message content sequences. They MUST NOT appear in `user`, `system`, or `tool` message content.
Implementations MUST surface thinking blocks a provider emits on the `Response.message.content`
block list (per §6) and MUST preserve them verbatim when the same `assistant` message is sent
back to that provider in a subsequent `complete()` call.

**An empty signed block.** A thinking block's `text` MAY be the empty string when the block carries a
`signature`. Anthropic sends one when the request asks for thinking display to be omitted, and its
signature is what lets the next turn continue the reasoning. Implementations MUST keep such a block on
`Response.message.content` and MUST send it back unchanged with the message (§3.1.7). An empty thinking
block without a signature is invalid.

Provider mappings that do not surface reasoning content (e.g., the §8.1 OpenAI mapping) MUST
strip thinking blocks from outbound `assistant` messages (per §8.1.1's strip-on-send rule) and
MUST NOT emit thinking blocks on inbound responses. Each provider's §8.X mapping specifies its
wire-level handling. Thinking-block `signature` values are provider-bound — a signature issued
by one provider is not portable to another; routing thinking-bearing conversation history to a
different provider's mapping strips the blocks rather than forwarding signatures the target
provider cannot verify. Stripping raises no error unless it leaves the message empty (§3.1.7).

#### 3.1.5 Redacted thinking block

A redacted thinking block is a record:

| Field | Required | Description |
|---|---|---|
| `type` | yes | The literal string `"redacted_thinking"`. |
| `data` | yes | An opaque provider-issued blob preserving the structural slot for reasoning content the provider has redacted from caller view. Implementations MUST pass the value through unchanged. |

The redacted variant covers cases where a provider's policy withholds reasoning text from the
caller while preserving the structural slot so subsequent conversation turns can round-trip
without breaking the provider's reasoning continuity. Same scope and round-trip rules as
`ThinkingBlock` (§3.1.4): `assistant`-message-content only; preserved verbatim on round-trip;
provider-bound; stripped when routed to a non-surfacing provider mapping, with no error unless
stripping leaves the message empty (§3.1.7).

#### 3.1.6 Mixing blocks

A user message MAY mix text and image blocks freely. An assistant message MAY contain thinking
and redacted-thinking blocks (per §3.1.4 / §3.1.5) alongside text blocks when the provider
mapping surfaces them; thinking blocks SHOULD precede text blocks in an assistant message's
content sequence, matching the order providers emit them. Implementations MUST preserve the
emitted block order on round-trip. The wire format preserves block order; providers vary in
whether they treat block order as semantically meaningful (e.g., "image appearing before its
describing text" vs. "image after"), so application code SHOULD construct the block sequence in
the order it wants the model to perceive it.

A content-block sequence MUST NOT be empty (per the §3 per-role constraint). A content-block
sequence consisting entirely of text blocks is valid (and is the multi-text-block shape some
applications prefer for prompt-composition reasons).

#### 3.1.7 Reasoning-continuity signatures

Reasoning-continuity signatures — `ThinkingBlock.signature`,
`RedactedThinkingBlock.data`, and the optional `ToolCall.signature` /
`TextBlock.signature` fields — are **provider-bound**. A signature
produced by one provider is meaningful only to that provider's wire
mapping; it is NOT portable across providers. When a message list
carrying reasoning-continuity signatures is routed through a §8.X
mapping for a different provider than the one that produced them, that
mapping MUST strip the signatures (and any `ThinkingBlock` /
`RedactedThinkingBlock` entries) before emitting the wire request —
the same strip-on-send behavior the §8.1 OpenAI mapping applies to
thinking blocks. Thinking-bearing conversations are thus
single-provider for round-trip purposes.

A mapping that strips the signature from an empty signed block (§3.1.1,
§3.1.4) drops the whole block, since the block carries nothing else. If
stripping, of any kind of block, leaves an `assistant` message with no
content and no tool calls, the call MUST be rejected before sending
with `provider_invalid_request` (§7). The mapping does not drop the message
or merge the turns around it: the caller owns the conversation's
history, as for any empty `assistant` message in a request (§3).

The OA-level use of reasoning content — reading `ThinkingBlock.text`,
branching on it, logging it — is uniform across providers; only the
wire-level capture and round-trip of signatures is provider-specific.

## 4. Tool definition

A `Tool` record:

| Field | Description |
|---|---|
| `name` | String identifier. MUST be unique within a single `complete()` call's `tools` list. |
| `description` | String describing the tool's behavior. Sent to the model. |
| `parameters` | A JSON Schema (object schema) describing the argument record. MUST be a valid JSON Schema; implementations SHOULD validate at call time. |
| `cache_breakpoint` | Optional. A cache breakpoint marker (§3 *Cache breakpoints*): the prefix it marks ends with this tool's definition. §3's rule for a malformed marker applies. |

The `parameters` field is JSON Schema, not a language-native schema type. This keeps the spec
provider-agnostic (every supported wire format expects JSON Schema) and language-agnostic
(implementations may offer ergonomic constructors that compile from native types into JSON Schema —
e.g., Pydantic's `model_json_schema()`, Zod's `zod-to-json-schema` — but the spec surface is JSON
Schema regardless).

## 5. Provider interface

A provider MUST expose the following operations:

### `ready()`

Async. Verifies that the bound model is reachable and serving — i.e., that the next `complete()`
call is expected to succeed. A successful return MUST imply that `complete()` would not raise any
of the §7 categories that surface mismatched configuration or unloaded state
(`provider_authentication`, `provider_invalid_model`, `provider_model_not_loaded`,
`provider_unavailable`). Raises one of the §7 categories on failure.

For hosted APIs this typically means credentials are valid, the base URL is reachable, and the
model is in the provider's catalog. For local servers (vLLM, LM Studio, llama.cpp),
this additionally means the model is loaded into memory and ready to serve — not just
configured. Implementations SHOULD distinguish these by raising `provider_invalid_model` when the
model is unknown to the provider versus `provider_model_not_loaded` when the model is known but
not yet serving (see §7).

Implementations SHOULD make this operation idempotent and inexpensive — a `GET /models`-style
probe is RECOMMENDED for hosted APIs; for local servers, a server-specific health endpoint that
distinguishes "model in registry" from "model loaded" SHOULD be preferred over a no-op
`complete()`.

`ready()` is a pre-flight check intended for fail-fast on startup or warmup polling. It MUST NOT
be called automatically by `complete()`; callers decide when (or whether) to invoke it.

### `complete(messages, tools?, config?, response_schema?, tool_choice?, retry?, stream?)`

Async. Performs a single completion call. When `response_schema` is supplied, the call
additionally requests output that conforms to the schema and validates the response against it (§6
`parsed`, §7 `structured_output_invalid`); whether the provider constrains decoding to the schema
depends on the path the mapping takes and on the vendor's own limits (§8). When `tool_choice` is
supplied, the call additionally constrains the model's tool-calling behavior. When `retry` is
supplied, the call additionally performs an in-call retry loop on transient failures per §7.1. When
`stream` is set, the provider additionally consumes the model's streaming wire response and emits an
`LlmTokenEvent` (graph-engine §6) for each non-empty delta as it arrives. The return type is unchanged
(still a `Response`); see *Streaming* below.

- `messages` — non-empty ordered sequence of messages. The first message MAY be `system`; otherwise
  the message list begins with `user`. The last message before the call MUST be `user` or `tool` (the
  request to the model). Implementations MUST validate this ordering; violations raise
  `provider_invalid_request` (§7).
- `tools` — optional ordered sequence of `Tool` records. When present and non-empty, the model is
  permitted to return `tool_calls`. Tool names MUST be unique within the list.
  Default is `null` / absent.
- `config` — optional `RuntimeConfig` (§6). Per-call sampling parameters and budget hints.
  Default is `null` / absent.
- `response_schema`: optional JSON Schema describing the expected output shape. When `null` /
  absent (the default), the call behaves as in v0.4.0: free-form text content; no parsed value. When present,
  MUST be a valid JSON Schema. A `response_schema` that declares no `$schema` **MUST** be interpreted as
  JSON Schema draft 2020-12, so that validation, and the violations §7 reports, do not depend on which
  validator an implementation uses. The top-level schema MUST be an object schema (`type: "object"` at
  the root) — this matches §4 `Tool.parameters` and OpenAI's strict-mode wire format. Non-object
  top-level schemas are out of scope for this version; a follow-on MAY relax this if cross-provider
  demand warrants. Implementations SHOULD validate at call time. The JSON Schema convention matches
  §4 — see §4's note on language-native schema constructors compiling to JSON Schema.
- `tool_choice` — optional tool-choice constraint. One of:
  - `"auto"` — the model decides whether to call tools. Equivalent to the no-`tool_choice`
    default behavior when `tools` is non-empty; with `tools` empty / absent, the model has no
    tools to call regardless.
  - `"required"` — the model MUST return at least one tool call. `tools` MUST be non-empty when
    `tool_choice` is `"required"`; violations raise `provider_invalid_request` (§7) at pre-send
    validation.
  - `"none"` — the model MUST NOT call tools, even if `tools` is supplied. Useful for guarded
    LLM calls or for explicitly disabling tool-calling on a per-call basis without constructing
    a tools-less request.
  - `{type: "tool", name: <string>}` — the model MUST call the named tool (and no other). The
    named tool MUST appear in the supplied `tools` list; violations raise `provider_invalid_request`
    (§7) at pre-send validation. (`tools` MUST be non-empty in this case, by transitivity.)

  Default is `null` / absent. When `tool_choice` is `null` / absent, the engine MUST omit the
  wire-level `tool_choice` field — the provider's own default applies. This preserves the
  v0.4.0 behavior exactly (no wire-shape change for callers who don't supply `tool_choice`).

  The discriminated-union shape (three string literals plus one record form) is described
  abstractly; per-language ergonomics decide the type (e.g., Python could use
  `Literal["auto", "required", "none"] | ToolChoiceForce`; TypeScript could use a string union
  with the record form discriminated by `type`). Implementations MUST validate the shape at
  call time before sending.
- `retry` — optional. Accepts an instance of the pipeline-utilities §6.1 retry middleware
  configuration record (four-field `max_attempts` / `classifier` / `backoff` / `on_retry` shape),
  an **llm-provider retry-config** that extends that record with three optional adaptive fields
  (`per_attempt_override`, `reask` and `accept`, §7.1), or `null` / absent. Default is `null` / absent: the
  v0.4.0 behavior is preserved verbatim (no in-call retry; transient errors raise to the caller).
  When supplied, the call performs an in-call retry loop per §7.1 *Call-level retry*; the same
  configuration-record instance a caller would pass to pipeline-utilities §6.1's retry middleware
  is accepted here (cross-spec re-use of the framework-agnostic shape), and the adaptive fields add
  the §7.1 opt-in behaviors below.
- `stream`: optional boolean (passed by name, or per-language idiomatic equivalent). Default `false`
  / absent — the v0.4.0 atomic behavior is preserved exactly. When set, the provider consumes the
  model's streaming wire response and emits an `LlmTokenEvent` (graph-engine §6) for each non-empty
  delta as it arrives; the call STILL returns the atomic `Response` (the flag controls token event
  emission, not the return shape). See *Streaming* below.

Returns: a `Response` (§6).

When `response_schema` is set and the model returns content (not tool calls):

- `Response.parsed` is the parsed-and-validated structured value per `response_schema`.
- `Response.message.content` is the JSON-serialized string form of the structured output (preserved
  verbatim from the provider per §6).

When `response_schema` is set and `finish_reason` is `"tool_calls"`, `Response.parsed` MUST be
absent regardless of whether `message.content` is also populated (the §3 contract allows assistant
messages to carry both `tool_calls` and non-empty `content`, and this section does not change that).
`message.content` preserves the model's output verbatim per §6; the `parsed` slot only populates
when the model returned structured content (typically `finish_reason: "stop"`).

When `tools` and `response_schema` are both supplied, the model decides which path to take,
signaled by `finish_reason`. If `finish_reason` is `"tool_calls"`, the user handles tool execution
and may make a follow-on `complete()`; if `finish_reason` is `"stop"`, the user reads `parsed`
and/or `message.content`.

When `response_schema` is `null` / absent, `Response.parsed` is absent regardless of content. The
v0.4.0 behavior is preserved exactly.

Operation semantics:

- `complete()` MUST NOT mutate `messages`, `tools`, `config`, `response_schema`, or `tool_choice`.
- `complete()` MUST be reentrant: multiple concurrent calls on the same provider are permitted.
  Implementations MUST NOT serialize concurrent calls internally.
- `complete()` does NOT loop on tool calls. If the response's `finish_reason` is `"tool_calls"`,
  the caller is responsible for executing the tools, appending `tool` messages, and making a
  follow-on `complete()`.
- `complete()` does NOT retry on transient errors by default. Errors propagate; retry policy
  belongs above this layer — either at the node level via pipeline-utilities §6.1
  `RetryMiddleware`, or at the call level via the optional `retry` parameter (above) per §7.1.
- When `response_schema` is set and the model produces output that successfully parses as JSON but
  fails to validate against `response_schema`, OR fails to parse as JSON at all, OR validates and is
  rejected by the caller's `accept` hook (§7.1), `complete()` raises `structured_output_invalid` (§7).
- `complete()` MUST validate `tool_choice` against `tools` before sending. The validation rules:
  1. `tool_choice: "required"` requires `tools` non-empty.
  2. `tool_choice: {type: "tool", name: X}` requires `tools` non-empty AND X to be a `Tool.name`
     in the supplied list.
  3. `tool_choice: "auto"` and `tool_choice: "none"` have no `tools`-related preconditions.

  Violations of rules 1–2 raise `provider_invalid_request` (§7) at pre-send validation, before
  the implementation contacts the provider.

When `tool_choice: "none"` is supplied AND the provider returns tool calls anyway, the
implementation MUST surface what the provider returned (per the §6 transparency principle)
without re-validating against the constraint post-hoc. The constraint is a request-side hint
the implementation passes to the wire; whether the model honored it is observable via the
returned `finish_reason` (`"tool_calls"` means the model called tools regardless of the
`"none"` hint) but is not enforced by the framework. Providers vary in whether they honor
`"none"` strictly; provider compliance is a provider-quality concern, not a framework-policed
contract.

**Streaming.** When `stream` is set:

- The provider MUST consume the model's **streaming wire response** (SSE / chunked transfer per the
  provider's API) rather than awaiting a single atomic response body, and MUST emit a `LlmTokenEvent`
  (graph-engine §6) on the observer delivery queue **for each non-empty delta, as it arrives**, which
  is genuinely incremental. A delta whose text is empty emits no event (§6 *Streaming assembly*). Implementations MUST NOT satisfy the contract by awaiting the full response and then
  emitting synthesized chunks; the first-token-latency benefit is the contract's purpose. (This MUST
  states behavioral intent. Conformance verifies the testable proxy — that the assembled `Response`
  equals the ordered concatenation of the streamed deltas, per §6 *Streaming assembly* — not that
  chunks crossed the wire incrementally; a faked implementation passes conformance while violating
  the contract's purpose.)
- The call STILL returns the atomic `Response` (§6) at completion. **The return type is unchanged** —
  `complete()` returns `Response` whether or not `stream` is set. The flag governs token event
  emission, not the return shape; node bodies, reducers, retry middleware, and the terminal
  `LlmCompletionEvent` all see the same atomic `Response` either way.
- With no observer attached (direct provider use outside an invocation), `stream` set is **observably
  identical** to `stream` unset — the same atomic `Response` returns and there is no consumer for the
  token events. Implementations MAY still consume the wire incrementally for latency.

**Provider streaming support.** Streaming is a per-§8.X-mapping capability, not a guaranteed property
of every provider. A wire-format mapping that does NOT implement streaming MUST reject a `stream`-set
call at pre-send validation, raising `provider_invalid_request` (§7) with a message identifying that
the mapping does not support streaming. It MUST NOT silently fall back to an atomic call (which would
hide that the requested mode was unavailable) and MUST NOT fail opaquely mid-call. This is the same
mold as `tool_choice` validation — a request shape a mapping cannot satisfy is a pre-send
`provider_invalid_request`. The §8.1 OpenAI-compatible, §8.2 Anthropic and §8.3 Gemini mappings
implement streaming (§8.1.6, §8.2.6, §8.3.6), so this rule applies to any future mapping that does
not.

## 6. Response and configuration

A `Response` record:

| Field | Description |
|---|---|
| `message` | The assistant message returned by the model. Always `role: "assistant"`. May carry `tool_calls`. When the bound provider's §8.X mapping surfaces provider-emitted reasoning content, `message.content` is a content-block sequence that MAY include `ThinkingBlock` / `RedactedThinkingBlock` entries (per §3.1.4 / §3.1.5); mappings that do not surface reasoning content return text-only content. |
| `finish_reason` | One of `"stop"`, `"length"`, `"tool_calls"`, `"content_filter"`, `"error"`. See below. |
| `usage` | A record `{prompt_tokens, completion_tokens, total_tokens, cached_tokens?, cache_creation_tokens?, cache_creation_long_ttl_tokens?}`. Each declared field is a non-negative integer or `null`. The first three (`prompt_tokens`, `completion_tokens`, `total_tokens`) MUST be `null` together when the provider does not report usage. `prompt_tokens` counts every input token the call sent, including tokens read from a cache and tokens written to one. The optional fields surface prefix-cache statistics when the provider returns them, for a read or write under any caching mode: `cached_tokens` is the count of input tokens that hit a prefix cache ("reported miss" is `0`, distinct from absent — see below); `cache_creation_tokens` is the count of input tokens written to the cache during the call (populated when the provider reports a cache-write count; absent when it does not); `cache_creation_long_ttl_tokens` is the part of `cache_creation_tokens` written with the `long` lifetime class (*Prompt caching*, below), absent when the provider does not report its cache writes by lifetime, with `0` a reported zero. `cached_tokens` and `cache_creation_tokens` break out parts of `prompt_tokens`, so each is at most `prompt_tokens`, and `cache_creation_long_ttl_tokens` is at most `cache_creation_tokens`. These bounds hold for a consistent provider report. A mapping does not clamp, adjust or reject a well-formed counter because the provider's counts break one; observability §8.4.3 says what the Langfuse mapping does with such counts. Each §8.X wire-format mapping documents the provider response field these values are sourced from. Absent (`null` / `None` / `undefined`, per the language's idiom) when the provider does not report the corresponding cache statistic. A counter **present on the wire but malformed** (a non-integer, a negative, a boolean) is treated as *not reported* — that counter is `null`, the others stand, never raised or repaired (§7 *Malformed usage counter*). |
| `raw` | The parsed provider response, as a language-idiomatic representation of deserialized JSON (Python: `dict[str, Any]`; TypeScript: `Record<string, unknown>`). MUST be populated on every successful return. Carries everything the provider returned — including fields the spec does not normalize (logprobs, content-filter details, provider-specific extensions). The normalized fields above are derived from `raw`; the two views MUST be consistent (modifying one does not affect the other, since both are immutable from the caller's perspective). |
| `parsed` | The parsed and validated structured value when the call supplied a `response_schema` and the model returned structured content. The value conforms to the supplied `response_schema`. Absent (`null` / `None` / `undefined`, per the language's idiom) on calls that did not supply a `response_schema`, and on responses whose `finish_reason` is `"tool_calls"` (regardless of whether `message.content` is also populated, per the §3 assistant-message contract). |

`finish_reason` semantics:

- `stop` — the model produced a complete response and stopped naturally.
- `length` — the model hit `max_tokens` (or the equivalent provider budget).
- `tool_calls` — the model returned tool calls and is awaiting their results.
- `content_filter` — the provider's content filter blocked or truncated the response.
- `error` — the provider reported an internal error mid-stream and could not return a complete
  response. This is distinct from a `complete()` exception (which signals a request-level failure
  per §7); `finish_reason: "error"` signals a degraded but parseable response. The response MAY
  carry `tool_calls`, possibly with malformed `arguments`; see §3 "Validation under
  `finish_reason: \"error\"`" for handling. A mapping whose wire delivers an error as an event inside
  a stream (§8.2.6, §8.3.6) does not return an `"error"` response for it: the call raises the §7
  category that event maps to.

`parsed` semantics. The `parsed` field is the language-idiomatic deserialized form of the
structured value (e.g., a Python `dict[str, Any]` populated per the JSON Schema, or a TypeScript
`unknown` typed at the call site via a generic). Implementations MAY offer ergonomic typed
accessors on top (e.g., Python users supplying a Pydantic model class instead of a raw JSON
Schema and receiving a validated model instance, surfaced via per-language overloads or generics
so that the static type of `parsed` reflects the supplied schema) — those are per-language
ergonomics, not normative spec.

`message.content` carries the provider's content string preserved verbatim — the bytes the model
returned, UTF-8 decoded. Implementations MUST NOT re-serialize `parsed` back into
`message.content`; doing so would mask formatting differences (whitespace, key ordering, number
representation) and break conformance assertions that rely on byte-level equivalence. `parsed`
and `message.content` MUST be consistent in the following sense: deserializing `message.content`
as JSON and validating against `response_schema` produces `parsed`. The reverse operation
(serializing `parsed` and comparing) is NOT required to round-trip bytewise, because the model's
serialization may differ from the framework's.

When `finish_reason: "tool_calls"`, `parsed` is absent regardless of whether `response_schema`
was supplied. The tool-call path and the structured-content path are mutually exclusive at the
response level.

A `RuntimeConfig` record:

| Field | Description |
|---|---|
| `temperature` | Float, optional. Provider-specific range; commonly `[0.0, 2.0]`. |
| `max_tokens` | Int, optional. Maximum completion tokens. |
| `top_p` | Float, optional. Nucleus sampling probability. |
| `seed` | Int, optional. Best-effort determinism for providers that support it. Setting `seed` does NOT guarantee determinism; see §9. |
| `frequency_penalty` | Float, optional. Penalty on token frequency; commonly `[-2.0, 2.0]` per the OpenAI reference. Cross-vendor: OpenAI, Mistral, Cohere, and most OpenAI-compatible servers accept this name directly; Anthropic and Gemini map to vendor-specific equivalents at the wire layer. |
| `presence_penalty` | Float, optional. Penalty on token presence; commonly `[-2.0, 2.0]`. Same cross-vendor framing as `frequency_penalty`. |
| `stop_sequences` | List of strings, optional. Stop sequences. When any string in the list appears in the generated text, generation halts. The OA declared name matches the OpenTelemetry GenAI semconv (`gen_ai.request.stop_sequences`) and the wire-key convention used by most cross-vendor providers (Anthropic uses `stop_sequences`, Gemini uses `stopSequences`). The OpenAI-compatible wire mapping (§8.1) translates this field to OpenAI's request-body key `stop`. Per-provider limits MAY differ (OpenAI accepts up to four; others vary) and are enforced at the wire layer by the provider, not by the framework. |
| `prompt_cache` | Record, optional. `{automatic?: bool, ttl?: "short" \| "long"}`. Prompt-caching settings for the call. `automatic` turns on (`true`) or off (`false`) the provider's automatic caching, which places one breakpoint at the end of the cacheable prompt and moves it forward as a conversation grows. `ttl` is the lifetime of the cache entries the call writes, as one of two portable classes (*Prompt caching*, below), and the lifetime class of a cache breakpoint marker (§3) that has no `ttl` of its own. Each subfield follows the null-skip rule: an absent subfield sends nothing, and the provider's own default applies. |

**Prompt caching.** `prompt_cache` is a cost setting: it does not change what the model answers. A
mapping whose provider has no such setting sends nothing for it (§8.3), and a mapping that cannot honor a
well-formed `prompt_cache` MUST NOT reject it. The two lifetime classes stand for each vendor's two
documented lifetimes, and each §8.X mapping sends the vendor value its class maps to, where the vendor's
request takes one:

| | `short` | `long` |
|---|---|---|
| §8.1 OpenAI | `"30m"` on the request, for `prompt_cache.ttl`; not sent on a breakpoint | (not sent) |
| §8.2 Anthropic | `"5m"` | `"1h"` |
| §8.3 Gemini | (not sent) | (not sent) |

A `prompt_cache.ttl` that is present and not `null` MUST be `"short"` or `"long"`, and a
`prompt_cache.automatic` that is present and not `null` MUST be a boolean. A `null` subfield counts as
absent, per *Null-skip semantics* below. A call that breaks either rule MUST be rejected at pre-send
validation with `provider_invalid_request` (§7). The same `ttl` rule binds a cache breakpoint marker (§3).
A `prompt_cache` with a subkey other than these two, or one that is neither a record nor `null`, is
unspecified. Beyond a malformed value, `prompt_cache` can cause a rejection only through §8.2.1's
four-breakpoint limit, which counts the automatic breakpoint, and through the managed-field rules, when an
extras key conflicts with a field it produces (§8.1.1, §8.2.1), as for any declared field.

**Extras container.** Implementations **MUST** carry a call's undeclared fields in a container on the
config record that is distinct from, and addressable separately from, its declared fields, so that a caller
**MAY** set a declared field and supply an extras key of the same name in one call. A key in that container
is undeclared by virtue of being there, so a key whose name matches a declared field, or matches the wire
name a mapping realizes a declared field under, is a legitimate extras key and is governed by
*Managed-field collision* below.

The container's ergonomics are implementation-defined (a constructor argument, a builder method, a
mapping-valued field); its **name MUST be `extras`**, normative for cross-implementation consistency, so a
caller moving between implementations writes the same key.

**Extras pass-through.** `RuntimeConfig` is extensible. Implementations MUST accept undeclared keys in
the extras container without erroring at the API boundary; those keys MUST be preserved
in the container on the config record and forwarded to the wire request body untouched, subject
to the wire-format mapping (§8). Whether an implementation additionally tolerates an undeclared key
supplied at the record's top level, rather than in the container, is implementation-defined; only the
container is the spec's surface, and only keys in it are governed here. The pass-through MUST NOT translate, rename, or otherwise transform
undeclared fields. A caller supplying `repetition_penalty: 1.05` as an extras-container key MUST see
`repetition_penalty: 1.05` in the wire
body under whatever placement the wire-format mapping defines (e.g., §8.1's OpenAI-compatible
mapping places undeclared keys at the request-body root). Undeclared fields are NOT validated by
the spec; the provider's backend is the source of truth on what extra parameters it recognizes.

**Managed-field collision.** The untouched pass-through above governs an undeclared key the wire-format
mapping (§8) does **not** touch. A mapping MAY additionally **manage** a wire-body field for either of two reasons: **(a)** it **sets the field
for its own correctness** — because its response consumer reads a value keyed to that field, or because it
enforces a mapping-level contract (a managed-internal key the caller does not otherwise set); or **(b)** it
**produces the field as the wire realization of a declared OA field** — a `RuntimeConfig` or `complete()`
parameter the caller sets through the sanctioned declared path, which the mapping emits under the field's **wire**
name (which may be renamed from the declared name, e.g. `stop_sequences` → `stop`). A field managed under **(b)**
is managed **only while the mapping is producing it**. When the mapping emits no such key, because the declared
field is **absent** or because its value produces none (as §8.1 sends no `prompt_cache_options` for
`prompt_cache: {ttl: "long"}`), the field is **not** managed, and a colliding extras key keeps the untouched
pass-through above, preserving the escape hatch for a raw wire value the declared field does not model.
A declared field whose value is **always determined** (a mode switch such as `stream`) is never unmanaged by
either branch: each mapping that realizes it on the wire, **or** whose own consumer a
colliding extras value would break, manages it on **every** call, including a call whose value produces no key
(see the per-mapping §8.x enumerations; a
mapping that neither realizes it nor is broken by it — e.g. §8.3 Gemini, which selects streaming by endpoint
rather than a body field — has nothing to manage). A §8.x mapping that manages a field **MUST** enumerate the
keys it manages (and, under **(b)**, the declared field each one realizes).
When an undeclared extras key **names a managed field**, the untouched pass-through does **not** apply; the
mapping resolves the collision by the managed field's shape:

- **Additive / list-shaped** managed field — the mapping's mandatory value(s) and the caller's value(s) are
  **merged** in a deterministic order (the mapping's value(s) first), de-duplicated with first occurrence
  winning, so a matching entry collapses to one. A caller's value that is **malformed for the merge** — not
  the field's expected list shape, or a list containing **any** element not of the field's expected element
  type/shape — **MUST** be treated as **absent** — the mapping sends only the value(s) it would send with no
  such extra present (all-or-nothing — the well-formed elements of a partially-malformed list are **not**
  salvaged), and
  **MUST NOT** raise or emit a diagnostic. Malformation is judged **structurally**; the mapping does **not**
  semantically validate element *values* against a provider vocabulary (none is enumerated), so a well-typed
  but provider-unrecognized member is not malformed — it merges, and the provider rejects it if unsupported.
  This is the request-side counterpart of §7's treatment of a malformed *ancillary* figure as not-reported: a
  malformed optional extra is treated as not-supplied, not as a request error.
- **Non-additive** managed field whose override would break the mapping's contract or its response consumer —
  a scalar mode-switch, or an object the mapping constructs wholesale (e.g. a structured-output `response_format`).
  The caller's value and the mapping's are mutually exclusive, so there is nothing to merge: an extras value
  **equal** to the managed value is a redundant no-op; a **conflicting** value is **rejected pre-send** with
  `provider_invalid_request` (§7). A field the mapping constructs **only conditionally** (e.g. `response_format`
  only when a `response_schema` is supplied, `stream_options` only when streaming) is managed **only when the
  mapping is producing it**; when it is not, the field is unmanaged and keeps untouched pass-through.
  "Equal" and "conflicting" **MUST** be judged by **decoded-value deep equality**: the caller's and the managed
  value are compared as parsed values, structurally — **objects** member-wise (member/key order
  irrelevant), **arrays** element-wise in order (array order IS significant), and **scalars** by value
  (numbers compared numerically, so `1` and `1.0` are equal). Insignificant serialization differences do
  not matter; comparison is not by byte-level JSON or language-level object identity.

A mapping **MUST NOT** silently drop a conflicting extras value, and **MUST NOT** silently let it override the
managed value. A key the mapping does **not** manage is unaffected — it keeps the untouched pass-through above
verbatim. The managed set is **opt-in per mapping**; the default for every other undeclared key is unchanged.

**Null-skip semantics.** A declared `RuntimeConfig` field with a value of `null` (Python `None`,
TypeScript `undefined`, the language's equivalent "unset" sentinel) MUST be omitted from the wire
request body. Such a value denotes "field not supplied for this call," distinct from "field
supplied with an explicit null value." Implementations MUST NOT serialize `null`-valued declared
fields as JSON `null` in the wire body. The null-skip rule applies to declared fields only;
undeclared fields supplied in `RuntimeConfig`'s extras container are forwarded per the
extras-pass-through contract
above (the implementation's wire-format mapping determines whether an undeclared-field `null`
appears as `null` in the request body or is omitted — implementation-defined, since the spec does
not constrain undeclared-field types).

**Streaming assembly.** When `complete()` is called with `stream` set (§5), the atomic `Response` is
assembled from the streamed chunks so the streamed and non-streamed paths produce structurally
identical `Response` records:

- **Content**: `message.content` is the ordered concatenation of the streamed content deltas. Each
  content delta is also emitted live as `LlmTokenEvent(delta_kind: "content")` (graph-engine §6).
- **Empty deltas**: a delta whose text is the empty string MUST NOT emit an `LlmTokenEvent`, in every mapping.
  Vendors send empty deltas as carriers for other fields, such as a Gemini part that carries only a
  signature, or an Anthropic thinking block with its display omitted.
- **Reasoning**: when the provider streams reasoning / thinking content (§3.1.4 / §3.1.5), the
  reasoning deltas assemble into their `ThinkingBlock` / `RedactedThinkingBlock` entries on the
  terminal `Response` AND are emitted live as `LlmTokenEvent(delta_kind: "reasoning")`. Whether a
  provider streams reasoning is a per-§8.X-mapping capability (§8.1.6, §8.2.6, §8.3.6); a mapping that does not
  surface streamed reasoning simply emits no `reasoning`-kind token events.
- **Tool calls**: streamed tool-call argument deltas are reassembled into complete `ToolCall`
  records (`id`, `name`, `arguments`) on `message.tool_calls`, in the order the provider streamed
  them; the reassembled `arguments` MUST parse identically to the non-streamed case: a mapping when
  valid JSON; when unparseable, `null` under `finish_reason: "error"`, and otherwise the response raises
  `provider_invalid_response` (§3). This reassembly is provider-internal: tool-call
  argument deltas are NOT emitted as `LlmTokenEvent`s in this version (only the complete `tool_calls`
  on the terminal `LlmCompletionEvent` is surfaced).
- **Usage / finish_reason**: each §8.X mapping defines its stream's terminal usage and finish reason.
  §8.1.6 takes usage from the terminal usage chunk and the finish reason from the last content-bearing chunk
  (or `"content_filter"` for a refusal),
  §8.2.6 merges usage across `message_start` and `message_delta` and takes `stop_reason` from
  `message_delta`, and §8.3.6 takes the last `usageMetadata` and the last `finishReason` any chunk carried.
- **`raw`**: the parsed provider response; for a streamed call, the assembled representation of the
  streamed events, MUST be populated per the `raw` contract above. The assembly is implementation-defined
  unless the §8.X mapping defines it, as §8.2.6 and §8.3.6 do. It MUST keep the mapping's terminal usage
  **verbatim**, so a malformed counter nulled on the normalized `Response.usage` remains inspectable on
  `raw` (§7 *Malformed usage counter*). Within-implementation wire-byte stability (§8) applies to the
  assembled form.
- **Structural identity**: a `Response` assembled from a stream MUST be indistinguishable in shape
  from a `Response` returned atomically for the equivalent non-streamed call. This is the contract
  that lets every downstream consumer (node bodies, reducers, the terminal typed events, the OTel /
  Langfuse mappings) ignore whether streaming was used. One exception: where a Gemini response's parts
  carry thought signatures, the streamed `Response` MAY hold more `TextBlock`s and more `ThinkingBlock`s
  than the atomic one, because §8.3.6 never joins a signed part, and a signature MAY sit on a different
  block of the same kind. The concatenated text of each kind of block is identical, and every other
  element of the shape is unchanged.

## 7. Error semantics

A provider call (`ready()` or `complete()`) may raise one of the following canonical category errors:

- `provider_authentication` — auth failed (invalid key, expired token, missing credentials).
- `provider_unavailable` — provider is unreachable (network failure, 5xx error, connection timeout,
  DNS failure).
- `provider_invalid_model` — the bound model does not exist on this provider (unknown to the
  provider's model catalog). Terminal: retry will not succeed without changing the bound model.
- `provider_model_not_loaded` — the bound model is known to the provider but is not currently
  serving requests (e.g., a local vLLM, LM Studio, or llama.cpp server has the model configured
  but has not yet loaded it into memory, or has unloaded it under memory pressure). Distinct from
  `provider_invalid_model` because retry MAY succeed once loading completes; warmup-polling
  callers SHOULD treat this as a transient signal.
- `provider_rate_limit` — provider returned a rate-limit response (e.g., HTTP 429). Implementations
  SHOULD expose a `retry_after` accessor when the provider supplies one (e.g., `Retry-After` header).
- `provider_invalid_response` — provider returned a malformed response that cannot be parsed into
  the §6 shape (missing required fields, invalid `tool_calls` structure, invalid JSON). This is a
  **payload** category: a malformed **usage counter** — an accounting figure beside the message — is
  *not* one; it is treated as not reported (see *Malformed usage counter* below).
- `provider_invalid_request` — the request was malformed before sending (per-role message
  constraints violated, `tool_call_id` does not match an earlier `assistant` tool call, duplicate
  tool names, etc.). This category is raised by the implementation's pre-send validation — except
  that a per-role *required field's presence* MAY instead be enforced at message construction (a
  construction-time error, not this category) in implementations whose message types make it
  required, per §3 *Validation timing*; the cross-message, value, and structural malformations that
  reach the `complete()` boundary are the `provider_invalid_request` cases. The
  `tool_choice` parameter (§5) adds three validation failure modes routed through this category:
  (1) `tool_choice: "required"` supplied with empty / absent `tools`;
  (2) `tool_choice: {type: "tool", name: X}` supplied with empty / absent `tools`;
  (3) `tool_choice: {type: "tool", name: X}` supplied with X not in the supplied `tools` list.
  Each MUST raise `provider_invalid_request` at pre-send validation, before the implementation
  contacts the provider.
- `provider_unsupported_content_block` — the bound model does not support a content block type
  used in the request (e.g., a text-only model received an image block, or the model supports
  images but not the requested `media_type` (per §3.1.2) or `source` variant (per §3.1.3)).
  Raised by the implementation's pre-send validation when the unsupported case is statically
  known (per the provider's documented capabilities), or by the post-receive error mapping
  when the provider itself rejects the request.
- `structured_output_invalid` — `complete()` was called with a `response_schema` (§5), and the
  provider returned content that could not be parsed as JSON, did not validate against the
  supplied schema, or validated and was rejected by the caller's `accept` hook (§7.1).
  The error **MUST** expose the requested `response_schema`; the response's message
  content as **`output_content`**, verbatim as the mapping produced it (§6 `message.content`, which for an
  OpenAI refusal is the refusal text, §8.1.2); a description of the failure as
  **`error_message`**, defined below; and the response's normalized **`finish_reason`** (§6) and token
  **`usage`**. The last two are available from the received response, since the failure is a downstream
  parse or validation step on an intact wire response, not a transport failure. `output_content` and
  `error_message` match the graph-engine §6 failure-event field names (0082), and the call-level `reask`
  builder (§7.1) consumes them. The `finish_reason` lets callers distinguish a
  truncation (`"length"` — the model hit `max_tokens`) from a model that finished (`"stop"`) but
  emitted invalid or schema-violating content, and choose retry policy accordingly (this also
  reconciles §8.2.5's statement that the mapping surfaces the mapped `finish_reason`). Non-transient by default — a model that fails to produce schema-compliant output
  on a given prompt usually fails the same way on a byte-identical retry. Users wanting
  retry-on-validation-failure semantics SHOULD use the call-level `reask` extension (§7.1), whose
  caller-authored builder decides what the retry adds, from this error's `output_content` and failure
  description; a pipeline-utilities `RetryMiddleware`
  classifier MAY also include `structured_output_invalid` in its transient set, but the category is
  NOT transient by default at the spec level.
  Distinct from `provider_invalid_response` (which covers wire-shape malformation, not content
  validation against the caller's schema).

  **What `error_message` describes.** `error_message` **MUST** describe **every violation** the content
  commits against `response_schema`. A violation is a failing assertion, such as `type`, `required`, `enum`
  or `pattern`, not the applicator that contains it. Every failing assertion is a violation unless an
  enclosing keyword discards its result: an `anyOf` or `oneOf` discards its other members' results once
  one member is satisfied, and `if`, `not` and `contains` discard their subschemas' results.

  Each violation **MUST** state its **location** and the **constraint** that failed, and a `type`
  violation **MUST** also state the expected type. The location is a JSON Pointer into the content,
  written in its URI fragment form (RFC 6901 §6), with the percent-encoding that form requires: `#` for
  the whole content, `#/site/lat` for a property, `#/rows/2` for an array element, and `#/first%20name`
  for a property named `first name`.

  - **Where a violation is located.** At the part of the content its failing assertion applies to, with one
    exception: a property the schema requires but the content lacks (`required`, `dependentRequired`) is
    located at the pointer it would occupy, so a missing `lat` inside `site` is at `#/site/lat`, and each
    missing property is its own violation. A property the schema does not allow, such as one excluded by
    `additionalProperties: false`, is one violation at that property's own location. An array element the
    schema does not allow is one violation at that element. A count or uniqueness constraint on an object
    or array, such as `minItems` or `uniqueItems`, is one violation at the object or array.
  - **An `anyOf` or `oneOf` that no member satisfies.** The violations are every failing assertion of every
    member whose own `type` admits the content's type at that location, after resolving references. A
    member without a `type` of its own, including one that is itself a composite, counts as matching.
    Where no member's type matches, the composite's location and the members' types are reported as one
    violation.
  - **An `allOf`.** Every member applies, so the violations are every failing assertion of every member,
    including a member's `type` when the content's type does not match it.
  - **A composite whose own constraint fails.** A `oneOf` that more than one member satisfies, whatever its
    other members do, a `not` whose subschema is satisfied, and a `contains` that too few or too many array
    elements satisfy are each one violation, located where the keyword applies.
  - **Content that is not well-formed JSON** (RFC 8259). That is the single violation reported. It has no
    location, since no schema constraint could be evaluated, and in place of a constraint it states what
    made the content malformed.

  Violations **SHOULD** appear in a stable order for a given content and schema. The wording around each
  location and constraint is implementation-defined. A description the implementation writes **SHOULD NOT**
  quote values from the content. A violation's location and constraint identify it, and `output_content`
  carries the content for a reader that needs the value, such as a `reask` builder.

  For a rejection by the `accept` hook (§7.1), `error_message` is the hook's description, verbatim, and the
  violation rules above do not apply.

Each error MUST expose a `category` identifier (matching the strings above, as an error class, error
code, or tagged discriminant per the language's idiom). Provider-originated errors SHOULD preserve
the underlying provider exception as cause (`__cause__` in Python, `cause` in TypeScript).

These nine categories are the minimum required surface. Implementations MAY raise additional
provider-specific categories for cases not covered above; users MAY catch by category to implement
retry policy.

**Retry classification.** The categories `provider_unavailable`, `provider_rate_limit`,
`provider_model_not_loaded`, and `finish_reason: "error"` are *transient* — a retry MAY succeed.
The categories `provider_authentication`, `provider_invalid_model`, `provider_invalid_request`,
`provider_invalid_response`, `provider_unsupported_content_block`, and `structured_output_invalid`
are *non-transient* — retrying without changing the request will not succeed.

### Malformed usage counter

A usage counter (§6 `Response.usage`) that is **present on the wire but malformed** — a non-integer, a
negative, a boolean where a non-negative integer is required — is treated as **not reported**, exactly as
an *absent* counter is. It is the per-field `null` §6 already permits: that counter is `null`, the others
stand. §6's "the first three MUST be `null` together" is conditioned on the provider reporting **no** usage
at all, which a partially-malformed record does not satisfy — a response reporting two sound counters and
one garbage one has reported usage, so `{null, 5, 15}` is the outcome, not `{null, null, null}`.

An implementation:

- **MUST NOT** raise `provider_invalid_response` (or any category) *because of the counter* — the
  completion succeeded and the message is intact; a genuine parse failure of the §6 shape (a missing
  required field, invalid `tool_calls`, invalid JSON) still raises on its own grounds;
- **MUST NOT** fabricate, coerce, clamp, or repair it — a repaired counter is indistinguishable from a
  reported one (fabrication under another name);
- **MUST** leave the verbatim value on `Response.raw`.

Where a mapping **derives** `total_tokens` (§8.2 — the providers that do not return a total on the wire),
a derived total whose addend is not reported (malformed or absent) is **itself not reported** (`null`); a
mapping **MUST NOT** substitute the surviving addend as the total, which would report a figure the
provider never sent. The same holds where a mapping derives `prompt_tokens` (§8.2, which adds the cache
counters to `input_tokens`), except that a cache counter the response does not carry, or carries as
`null` (§8.2.2), adds nothing: a response without cache counters, from a server or proxy that leaves them
out, still reports its input count. A malformed cache counter makes `prompt_tokens`, and so a total derived from it, not reported, and a
mapping **MUST NOT** substitute `input_tokens` alone.

The rule binds every surface that renders a counter, not only `Response.usage`: the typed
`LlmCompletionEvent.usage` (graph-engine §6) **mirrors the response** — a partially-malformed record
surfaces as a present record with the malformed counter(s) `null`, an all-malformed record as a present
record of null counters (§6 null-together), **not** as a null `usage` — and the observability usage
attributes, token-usage histogram, and token-budget instruments (observability §5.5.3 / §11.2 / §5.5.15)
**omit** — rather than emit, sum, compare, or divide over — a counter that is not reported.

### 7.1 Call-level retry

When `complete()` is called with a non-`null` `retry` parameter (per §5), the provider
implementation performs an in-call retry loop:

- On each attempt, dispatch the underlying request as it would for a non-retried call.
- If the response is successful, return immediately.
- If the response raises an exception classified as transient by the `retry` record's
  `classifier` field (default behavior matches pipeline-utilities §6.1's default transient
  classifier — `provider_unavailable`, `provider_rate_limit`, `provider_model_not_loaded`, plus
  any category marked transient by its carrying spec), re-attempt. A transient retry first waits
  per `backoff(attempt_index)`, and an output retry does not wait (*Two kinds of retry*, below).
- If `max_attempts` is exhausted, propagate the final error per the normal `complete()`
  exception path.
- Exceptions classified as non-transient propagate immediately on first occurrence (no retry).

**Configuration record reuse.** The `retry` parameter accepts the same configuration record
pipeline-utilities §6.1 defines — the four-field shape (`max_attempts`, `classifier`,
`backoff`, `on_retry`) is framework-agnostic and reusable across the per-node and per-call
retry contexts. Implementations MUST accept the same configuration record instance a caller
would pass to the §6.1 retry middleware. (Cross-spec reference direction: this section
references pipeline-utilities §6.1, which is the inverse of pipeline-utilities §6.1's existing
dependency on this §7 for transient category names. The two-way dependency is acceptable
because the shared retry config record is framework-agnostic and the per-section content
remains independently coherent.)

**Adaptive extensions (opt-in).** The `retry` parameter (§5) MAY instead be an **llm-provider
retry-config** that extends the §6.1 four-field record with three optional fields; each defaults to
absent, and a plain §6.1 record (or `null`) behaves exactly as above. These extensions are
LLM-completion-specific, since they concern sampling, messages and structured output, and so live here at
the call level, not on the framework-agnostic §6.1 middleware.

- **`per_attempt_override` — per-attempt request override.** A declarative schedule of `RuntimeConfig`
  (§6) partial-overrides for output retries (*Two kinds of retry*, below); when supplied, the loop
  **MUST** apply it. **Attempt 0 always uses the caller's base `config` unmodified.** The *j*-th output
  retry, counting from 0, uses the base config with the *j*-th override shallow-merged on top per key — a
  field set to a non-`null` value in the override replaces the base's value for that key; a field left
  `null` or absent inherits the base (per §6's null-skip semantics, `null` means "unset", so an override
  cannot clear a base field to `null`). Undeclared extras (§6) merge by the same per-key rule. (A general
  `RuntimeConfig` partial; the canonical case overrides only sampling, e.g. an escalating temperature
  schedule). When the schedule is shorter than the number of output retries, the last entry carries
  forward, and an absent or empty schedule leaves every output retry on the base config. A transient retry
  MUST NOT take an entry: it resends the previous attempt's request. The override is applied to an internal
  per-attempt copy; `complete()` MUST NOT mutate the caller's `config` (§5). `on_retry` stays observe-only
  — the schedule is the declarative mutation surface (an implementation MUST NOT substitute a mutating
  retry callback).

- **`reask` — structured-output reask (caller-supplied corrective-message builder).** When `reask`
  is supplied, the loop treats `structured_output_invalid` (§7) as retryable **for this call**,
  without the caller supplying a custom `classifier` (the §6.1 default classifier is unchanged; this
  is a call-level convenience). Reask attempts **MUST** consume the same `max_attempts` budget — there is no
  separate reask budget. On a `structured_output_invalid` attempt, before the next attempt the loop
  invokes the caller's `reask` builder with the raised error's structured-output-failure surface (§7
  / 0082 — the verbatim invalid `output_content` and the failure description on `error_message`). The
  builder returns one of three results, and every result consumes the same `max_attempts` budget:

  **A correction**, which is message content. The loop appends the attempt's output as an `assistant`
  message, the text the error surfaces on `output_content` (§7 / 0082), then the correction as a `user`
  message.

  **A pair**, a record with an `assistant` field and a `user` field, each message content. The loop
  appends the `assistant` content as the `assistant` message, in place of the attempt's output, then the
  `user` content as the `user` message. The `assistant` content MUST NOT be empty (§3). An empty one fails
  the call with `provider_invalid_request`, and no further request is sent.

  **No re-ask**, a distinguished result meaning "retry without a pair", expressed in the language's
  idiom, for example a null return. The loop appends nothing, and the next attempt resends the working
  transcript as it stands. An implementation MUST document how its builders express it.

  The working transcript starts as a copy of the caller's `messages` and **MUST accumulate** the pairs as
  appended, so attempt *k*'s request is the caller's messages followed by every pair appended before it,
  in order, whatever each pair's `assistant` content was. The correction answers the model's output, so
  the output goes first, as the model's own turn. Without that turn the correction would follow the
  caller's last `user` message, and Anthropic combines two consecutive `user` turns into one, as
  `docs/compatibility.md` records. The builder **MUST** be invoked only when a further attempt remains —
  not on the terminal attempt once `max_attempts` is exhausted. An exception the builder raises MUST
  propagate unchanged and end the call, and no further request is sent. A **transient** retry interleaved
  in a reask-enabled loop **MUST NOT** append a reask pair; it re-sends the working transcript accumulated
  so far (its span's `retry_reason` is `transient`). `complete()` MUST NOT mutate the caller's `messages`
  (§5) — the working transcript is an internal copy. The implementation MUST NOT author or inject
  corrective prompt text of its own: the `assistant` message is the model's verbatim output or the
  builder's `assistant` content, and the `user` message is exactly the content the builder returned
  (charter §3.1 principle 7, *No built-in prompts* — the caller owns every word OA adds beyond the
  model's own output; the framework provides only the retry loop and the typed error surface). Absent a
  `reask` builder and with the default classifier, `structured_output_invalid` is non-transient and
  raises on first occurrence (§7). A `structured_output_invalid` failure whose reply has no text, an
  `output_content` that is empty or null, MUST NOT be re-asked even when `reask` is supplied. The builder
  MUST NOT be invoked, and the error is handled as it would be without `reask`: a correction needs the
  output as an `assistant` turn, and an empty one is invalid in a request (§3). A caller who wants a
  plain retry for such a reply allows `structured_output_invalid` in a `classifier`.

- **`accept`: a caller acceptance check.** An optional function that receives a `Response` (§6) and
  returns either `null`, accepting the response, or a string describing what failed, rejecting it. Any
  string rejects, the empty string included. It applies only to a call with a `response_schema`:
  supplied on a call without one, the call MUST raise `provider_invalid_request` before sending. The loop
  MUST invoke it on each attempt whose content validated against `response_schema`, with `parsed`
  populated, and on no other attempt. A response that skipped validation, such as one whose
  `finish_reason` is `"tool_calls"` (§6), is not passed to it.

  When the hook returns a string, the attempt MUST fail as `structured_output_invalid` (§7), as it would
  for a schema violation. `output_content`, `finish_reason` and `usage` are the response's, and
  `error_message` is the hook's description, verbatim. From there the failure is handled like any other
  `structured_output_invalid`: the `reask` builder, the classifier, the budget, the override schedule
  and the error raised on the last attempt all apply unchanged. With no `reask` builder and the default
  classifier, a rejection raises on first occurrence.

  An exception the hook raises MUST propagate unchanged and end the call, and no further request is
  sent. The hook MUST NOT mutate the response. The implementation MUST NOT add text to the description
  (charter §3.1 principle 7).

The extensions compose. With a schedule and a builder, an output retry takes its schedule entry (e.g. a
higher temperature) and appends what the builder returned. A rejection by `accept` fails the attempt as a
schema violation does, so the retry after it is an output retry too.

**Two kinds of retry.** A retry is an **output retry** when the attempt before it failed with
`structured_output_invalid`, whether the schema or the `accept` hook rejected the content, and whether or
not a pair was appended. Every other retry is a **transient retry**, whatever made the failure retryable:
the default classifier or a caller's.

- **The override schedule applies to output retries.** The *j*-th output retry, counting from 0, uses the
  base config with the *j*-th entry of `per_attempt_override` merged on top, by the per-key rule above.
  When the schedule is shorter than the number of output retries, the last entry carries forward. With no
  `per_attempt_override`, or an empty one, every output retry uses the base config. Attempt 0 uses the
  base config.
- **A transient retry MUST resend the previous attempt's request:** the same merged configuration and
  the same working transcript. It takes no schedule entry and appends nothing.
- **Only a transient retry waits.** Before a transient retry the loop waits `backoff(attempt_index)`,
  where `attempt_index` is the index of the attempt that failed, as §6.1 defines it. An output retry
  MUST be sent without consulting `backoff`, since the provider answered.
- **`on_retry` MUST fire before every retry that is sent,** output and transient, with the failed
  attempt's exception and `attempt_index` (§6.1). It fires after the failure is classified and, for an
  output retry, after the builder returns, and before any wait. It does not fire when no further request
  is sent, as when the builder returns an empty pair or raises.

For example, with the base config at temperature 0, a schedule of `[0.3, 0.6]` and a `reask` builder that
returns a correction:

| Attempt | Outcome | Next retry | The next attempt sends |
|---|---|---|---|
| 0 | 503 | transient: waits `backoff(0)` | temperature 0, the caller's messages |
| 1 | content fails validation | output retry 0: no wait | temperature 0.3, the caller's messages and a pair |
| 2 | 503 | transient: waits `backoff(2)` | attempt 2's request again: temperature 0.3, the same transcript |
| 3 | success | | |

**Transient classification.** The default `classifier` field's behavior matches the §6.1
*Default transient classifier* text — the same categories §6.1 enumerates as transient trigger
the per-call retry loop. Callers MAY supply a user-defined `classifier` if their application
has additional retriable categories or context-dependent retry policies. The classifier's
two-argument `(exception, state) -> bool` signature carries over from §6.1; the shape of the
`state` argument when the classifier is invoked at the call level is implementation-defined
(the §6.1 default classifier ignores `state` and matches purely on exception category, so the
default behaves correctly without depending on the `state` shape; custom classifiers that
inspect `state` at the call level consult the implementation's documentation for the carried
value's shape).

**Backoff behavior.** The `backoff` field's `(attempt_index) -> seconds` contract from §6.1
applies to transient retries, with `attempt_index` the index of the attempt that failed. An output retry
MUST NOT consult `backoff` (*Two kinds of retry*). The §6.1 default (exponential with full jitter,
base 1s, cap 30s) applies when the caller doesn't override; implementations MAY ship additional
named backoff strategies per §6.1's MAY clause.

**Cancellation signals MUST propagate.** Per the §6.1 cancellation-propagation rule,
cancellation signals raised by the language runtime (Python's `CancelledError`, TypeScript's
`AbortError`, equivalents) MUST NOT be classified as transient — call-level retry
implementations MUST detect cancellation and re-raise it before consulting the classifier.

**Per-attempt span emission.** Each retry attempt produces its own `openarmature.llm.complete`
span per observability §5.5 — N retry attempts emit N LLM spans, all parented under the
calling node's span. Each attempt's span describes the request that attempt sent, and the call's typed
event describes the request of the attempt whose outcome it reports (graph-engine §6). The per-attempt
span carries the `openarmature.llm.attempt_index`
attribute (per observability §5.5), and on retry attempts (attempt index ≥ 1) an
`openarmature.llm.retry_reason` attribute recording why **this attempt was scheduled**, from the
*immediately prior* attempt's failure, not this attempt's own outcome. It takes one of three values:
`transient` for a transient retry; `reask` for an output retry that appended a pair, because the builder
returned a correction or a pair; and `structured_output_invalid` for an output retry that appended nothing,
because the builder returned no re-ask, or no builder was supplied and a classifier allowed the failure, or
the reply had no text and a classifier allowed it. Attempt 0 carries no `retry_reason`. Observability
§5.5 defines the attribute, and the call's terminal event carries the same values in its `attempts`
(graph-engine §6). The final-error category lands on the LAST attempt's span;
earlier failed-then-retried attempts carry their own per-span error categories. A failure raised after
the last sent attempt and before another request, such as an empty pair or an exception from the
builder or the hook, has no span of its own: the last sent attempt's span MUST keep the category of that
attempt's own failure. When that attempt had no failure of its own, as when the hook raised on content
that validated, its span carries no error category.

**Two-level retry lane separation.** Retry primitives operate at two semantic levels in OA:

| Layer | Spec section | Semantic unit | Use when |
|---|---|---|---|
| Per-call retry | llm-provider §7.1 (this section) | A single `complete()` call | A node issues multiple LLM calls in a loop; you want to avoid re-running successful calls when a later call's transient fails |
| Per-node retry | pipeline-utilities §6.1 `RetryMiddleware` | A whole node invocation | A node does LLM + non-LLM work (DB writes, parses, side effects); you want to re-run the entire body on failure |

The layers compose: per-call exhausts → propagates → per-node retry catches → re-runs whole
node → per-call budgets reset for each fresh per-node attempt.

**Common mistakes to avoid:**

- **Multiplicative budget on chunked nodes.** Stacking the §6.1 retry middleware (configured
  with `max_attempts: 3`) over a node that issues 5 LLM calls, each with a per-call `retry`
  record configured for `max_attempts: 3`, can issue up to `3 × 5 × 3 = 45` LLM calls in the
  worst case. The budget multiplies. Authors stacking both layers SHOULD pick intentional
  budgets per layer (e.g., per-call retries narrower than per-node retries, or one layer only).
- **Inline retry via an error handler inside the node body.** Implementing retry as an
  error-handling loop inside the node body loses the per-attempt span attribution and the
  backoff-utility integration. Use the `retry` parameter instead.
- **Widening the transient classifier to mask real errors.** The §6.1 default classifier
  excludes non-transient categories for a reason. Supplying a custom `classifier` that retries
  on `provider_invalid_request` or `structured_output_invalid` (for example) masks bugs rather
  than working around transient infrastructure issues. Custom classifiers SHOULD widen the
  default only for categories that are genuinely transient but not yet enumerated by §6.1, with one
  exception: allowing `structured_output_invalid` is how a caller gets a plain retry for a reply with no
  text, which `reask` does not re-ask (above). For
  `structured_output_invalid` specifically, prefer the opt-in `reask` extension above (which
  retries with a caller-authored correction) over a classifier that retries with nothing
  appended.

## 8. Wire-format mappings

The §5 Provider interface, §3 message shape, §4 Tool definition, §6 Response and configuration,
and §7 error semantics are the normative cross-provider contract. Any provider implementation
conforming to those sections satisfies the abstract spec, regardless of the underlying HTTP / RPC
/ SDK wire format used to reach the model.

This section catalogs concrete wire-format mappings for specific provider protocols. Each mapping
specifies how the abstract §3 / §4 / §6 records translate to that provider's wire shape and how
the provider's responses / errors map back to §3 / §6 / §7. §8.1 describes the OpenAI-compatible
Chat Completions mapping, which is the broadest-compatibility option (the OpenAI hosted API,
vLLM, LM Studio, llama.cpp server, and many other local servers all speak it). Future
subsections (§8.2, §8.3, …) are reserved for provider-native formats whose shape diverges from
the OpenAI mapping — Anthropic Messages API, Google Gemini, Mistral, etc. Each lands via its
own follow-on proposal.

**Default placement rule.** Any provider wire-format mapping intended for implementation across
multiple OA language implementations (Python, TypeScript, …) MUST be specified in this section.
The cross-language behavioral consistency that §3 / §5 / §7 provide for the abstract Provider
interface extends to wire-format mappings whenever the same provider is targeted from multiple
languages — without a shared spec, sibling packages like `openarmature-anthropic` (Python) and
`openarmature-anthropic` (TypeScript) would diverge in subtle wire shape and break the
cross-language promise.

**Out-of-tree mappings.** Wire-format mappings NOT specified here remain valid but make NO
cross-impl behavioral guarantee. Out-of-tree is appropriate for: (a) genuinely single-language
specialty providers (a vendor-specific mapping with no anticipated TypeScript sibling),
(b) vendor extensions that explicitly opt out of cross-impl consistency, or (c) experimental
mappings still finding their shape before promotion to in-spec status. In all other cases the
in-spec default applies.

**Compliance label.** Provider implementations MAY opt into a mapping's compliance label
(e.g., "OpenAI-compatible", "Anthropic Messages") only if they implement that mapping exactly
per the §8.X subsection. A provider MAY implement multiple mappings (e.g., one implementation
routing OpenAI-compatible requests through one path and Anthropic-native requests through
another) and claim the corresponding labels independently.

**Per-mapping subsection structure.** Each §8.X subsection SHOULD follow the canonical
structure used by §8.1:

| Subsection | Topic |
|---|---|
| §8.X.1 | Request mapping |
| §8.X.2 | Response mapping |
| §8.X.3 | Error mapping |
| §8.X.4 | Concurrency |
| §8.X.5 | Structured output |

Provider-specific sub-subsections (e.g., §8.X.1.1 for content-block wire mapping per §8.1.1.1,
§8.X.5.1 for prompt-augmentation fallback per §8.1.5.1) are permitted and expected. Providers
whose wire shapes have features without §8.1 analogues MAY add additional top-level subsections
at the end of the recommended five (e.g., §8.X.6 *Caching* if the provider exposes a caching
primitive worth spec'ing); the recommended five SHOULD precede any provider-specific additions,
in the order shown.

The recommendation is SHOULD-level rather than MUST-level because some providers' shapes
diverge from §8.1's organization in ways the template cannot accommodate by sub-subsection
alone. When a §8.X proposal diverges from this template, the proposal text SHOULD explain the
divergence in its *Detailed design* section so reviewers can confirm the divergence is
structural rather than ergonomic.

**Intra-impl wire-byte stability.** Any §8.X mapping implementation MUST produce byte-identical
wire output for OA-input pairs that are structurally equivalent. Two `complete()` calls passing
the same `messages` sequence, the same `tools` list, the same `config`, the same `tool_choice`,
and (when present) the same `response_schema` MUST emit identical wire-format request bytes from
the same implementation. Sources of nondeterminism implementations MUST control for:

- **JSON object key ordering** within wire-format objects implementations construct (tool
  definitions, message records, content blocks, request-body roots) MUST be sorted
  lexicographically OR follow a stable implementation-defined key order. Construction-time
  dict-insertion order that varies across calls (e.g., a tool schema built from a mapping whose
  key order reflects build-time iteration) MUST be canonicalized before serialization.
- **Array ordering** for spec-canonical lists (the messages list, the tools list, the
  content-block sequence, the `stop_sequences` list) MUST preserve caller-supplied order. This
  is already implicit in the §3 / §4 shapes; the stability rule makes it explicit at the wire
  boundary.
- **JSON Schema in `Tool.parameters`** is user-supplied content with no spec-imposed key
  ordering. The wire-format mapping MUST canonicalize the schema's key order (sorted
  recursively) before emission — without this step, two semantically-equivalent schemas built
  differently produce different wire bytes. The same rule applies to JSON Schema in
  `response_schema` (§5).
- **`RuntimeConfig` extras** (the pass-through fields permitted by §6's extras-pass-through
  contract) MUST be emitted at their wire placement per the mapping's existing rule (§8.1 places
  them at the request-body root) with sorted key order, regardless of insertion order in the
  construction-time mapping.
- **Content-block source dicts** (an image block's `source: {type: "url", url: ...}` or
  `source: {type: "inline", base64_data: ...}`) are spec-structured records; key ordering within
  them follows the sorted-keys rule above.

The rule applies **intra-implementation only** — the existing observability §5.5.1 caveat
("cross-implementation bytewise stability NOT required — JSON encoding rules vary across
language standard libraries") applies identically here. Cross-language byte equality (Python and
TypeScript producing identical wire bytes for the same OA input) is NOT required and is out of
scope; Automatic Prefix Caching's hit rate is computed on a per-deployment basis (one language
port at a time), so intra-impl stability is sufficient for the use case.

Implementations SHOULD document the canonicalization mechanism (e.g., "object keys serialized
in sorted order") so users can reason about which inputs collide on the cache. The §8.X.4
*Concurrency* subsection MAY note any concurrency interaction (none expected: the rule is pure
transformation, not state).

### 8.1 OpenAI-compatible mapping

The OpenAI Chat Completions API (`POST /v1/chat/completions`) is the de facto standard for local
LLM servers (vLLM, LM Studio, llama.cpp) as well as the OpenAI hosted API itself.

#### 8.1.1 Request mapping

The §3 message list maps onto the OpenAI `messages` field:

| Spec role | OpenAI role | Notes |
|---|---|---|
| `system` | `system` | Direct mapping. |
| `user` | `user` | When `content` is a string, maps directly. When `content` is a content-block sequence (§3.1), maps to OpenAI's content-array form per §8.1.1.1. |
| `assistant` (no tool calls) | `assistant` | `content` becomes OpenAI's `content`. A content-block sequence becomes one string: the text blocks left after the thinking strip and the §3.1.7 drop (below), joined in order with no separator. When a cache breakpoint lands on the message, the content goes out as parts instead (*Cache breakpoints*, below). |
| `assistant` (with tool calls) | `assistant` | `content` becomes OpenAI's `content` as in the row above (may be `null` per OpenAI's schema if empty). `tool_calls` becomes OpenAI's `tool_calls` array. |
| `tool` | `tool` | `content` becomes OpenAI's `content`. `tool_call_id` becomes OpenAI's `tool_call_id`. |

A message that carries a cache breakpoint marker (§3) can go out in another form; *Cache breakpoints*,
below, says how.

A spec `ToolCall` `{id, name, arguments}` maps to an OpenAI tool call entry as:
```json
{
  "id": <id>,
  "type": "function",
  "function": {
    "name": <name>,
    "arguments": <JSON-serialized arguments>
  }
}
```

The spec stores `arguments` as a deserialized mapping; the wire format requires a JSON-encoded
string. Implementations MUST serialize on send and deserialize on receive.

A §4 `Tool` `{name, description, parameters}` maps to an OpenAI `tools` entry as:
```json
{
  "type": "function",
  "function": {
    "name": <name>,
    "description": <description>,
    "parameters": <parameters>
  }
}
```

The §6 `RuntimeConfig` declared fields map to the OpenAI request body as follows:

- `temperature`, `max_tokens`, `top_p`, `seed`, `frequency_penalty`, `presence_penalty` — map
  directly (same name on the OpenAI request body).
- `stop_sequences` — renamed to OpenAI body field `stop`. The OA declared name follows the
  cross-vendor OpenTelemetry GenAI semconv (`gen_ai.request.stop_sequences`) and matches the
  wire-key convention used by Anthropic / Gemini / Cohere; OpenAI is the outlier with the shorter
  `stop` name. The wire mapping translates `RuntimeConfig.stop_sequences` to OpenAI's `stop`
  field on emission. Implementations of the OpenAI-compatible mapping MUST perform this rename;
  emitting `stop_sequences` directly to the OpenAI request body would not be recognized by
  OpenAI's server.
- `prompt_cache`: realizes as the request-body object `prompt_cache_options` (*Prompt caching*, below).

The bound model identifier becomes OpenAI's `model` field.

**Undeclared `RuntimeConfig` fields** (those a caller supplies in §6's extras container, per its
extras-pass-through contract) appear at the OpenAI request-body root, as siblings to
`temperature`, `model`, etc. This codifies the behavior every existing OpenAI-compatible adopter
relies on (e.g., the OpenAI Python SDK's extra-body parameter; LangChain's wrapper passing extra
arguments into the body; gateways like Bifrost passing straight through to vLLM). The pass-through
MUST preserve key names and value types verbatim per §6's extras-pass-through contract; the §8.1
mapping does NOT validate, rename, or transform undeclared keys.

**Managed structural fields (§6 *Managed-field collision*).** The mapping sets several request-body-root
fields for its own correctness that a caller does **not** supply as declared `RuntimeConfig` fields, so an
undeclared extras key of the same name would collide with them at the root: **`model`** (the bound model
identifier — §3 / §5 per-instance binding), **`messages`** and **`tools`** (the `complete()` arguments), and
**`tool_choice`** (the §5 parameter). Each is a **managed non-additive field**: an extras-supplied value that
**conflicts** with the mapping's value is **rejected pre-send** with `provider_invalid_request` (§7) —
honoring it would silently replace the caller's conversation, tool set, or bound model (a caller who wants a
different model binds a different provider instance); the mapping **MUST NOT** silently drop it or silently
let it override. (A value equal to the managed value is a redundant no-op.)

**Declared-field realizations (§6 clause (b)).** The mapping also emits the declared `RuntimeConfig` fields under
their wire names, each **managed while the mapping produces it**. The scalar sampling fields (`temperature`, `top_p`,
`max_tokens`, `seed`, `frequency_penalty`, `presence_penalty`) are **non-additive**: a matching extras value of
the same wire name is a redundant no-op, a **conflicting** one is **rejected pre-send** with
`provider_invalid_request` (§7). The wire key **`stop`** (the realization of the declared `stop_sequences`,
renamed per above) is **list-shaped / additive**: while `stop_sequences` is set, an extras `stop` **merges** with
it (declared value(s) first, de-duplicated first-occurrence-wins); an extras `stop` supplied in OpenAI's
scalar-string form is coerced to a one-element list before the merge. A merged list exceeding OpenAI's
four-sequence cap is **not** clamped client-side — the over-cap request is sent and the provider's rejection
surfaces `provider_invalid_request` (the §8 fail-loud range posture). While `stop_sequences` is **absent** the
mapping emits no `stop`, so an extras `stop` rides untouched — the escape hatch. `prompt_cache_options` is
covered under *Prompt caching*, below, and the `stream` flag in §8.1.6.

The §5 `tool_choice` parameter maps to OpenAI's `tool_choice` request-body field:

| Spec `tool_choice` | OpenAI wire body |
|---|---|
| `null` / absent | (field omitted from request body) |
| `"auto"` | `tool_choice: "auto"` |
| `"required"` | `tool_choice: "required"` |
| `"none"` | `tool_choice: "none"` |
| `{type: "tool", name: X}` | `tool_choice: {type: "function", function: {name: X}}` |

The `null`-omitted-from-wire row is load-bearing for backward compatibility: existing callers
who never supply `tool_choice` see no wire-shape change, and the OpenAI provider's own default
(which itself depends on whether `tools` is non-empty) applies unchanged. The spec `type: "tool"`
discriminator renames OpenAI's `type: "function"` for spec-layer readability; the implementation
performs the rename when constructing the wire body.

**Thinking-block strip-on-send.** OpenAI Chat Completions does not surface reasoning tokens and
has no wire representation for `ThinkingBlock` / `RedactedThinkingBlock` (§3.1.4 / §3.1.5). When
an `assistant` message in the request carries thinking or redacted-thinking blocks — e.g.,
because the caller is replaying conversation history that originated from a different §8.X-mapped
provider — the §8.1 mapping MUST strip those blocks before emitting the OpenAI wire request.
Stripping is deterministic and raises no error unless it leaves the message empty (§3.1.7); it preserves the spec's content-block superset
across cross-provider conversation round-trips (a conversation that accrued thinking blocks under
one provider can be routed through an OpenAI-compatible provider without manual filtering). The
remaining text-block content emits normally. The §8.1 mapping MUST NOT emit thinking blocks on
inbound responses (OpenAI does not produce them). This strip-on-send rule generalizes to any
provider mapping that does not surface reasoning content; reasoning-block signatures are
provider-bound (per §3.1.4) and are never forwarded to a provider that did not issue them.

**Prompt caching.** `prompt_cache` (§6) realizes as the request-body object `prompt_cache_options`:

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
cached. Chat Completions accepts only `"30m"` for the request-level `ttl` and no `ttl` on a breakpoint. The
request's `ttl` applies to every breakpoint, and it defaults to 30 minutes. So a breakpoint of the `short`
class gets its lifetime without a field of its own. The `long` class has no wire form on this mapping: it
sends nothing, on the request or on a breakpoint, and the entries the call writes get the 30-minute lifetime.

OpenAI documents `prompt_cache_options` and `prompt_cache_breakpoint` for `gpt-5.6` and later. The mapping
sends what the caller asked for whatever the bound model: `mode: "explicit"`, `ttl: "30m"` and each
breakpoint go to the server as written. A server that does not accept them, an older OpenAI model or an
OpenAI-compatible server, may reject the request, which maps by §8.1.3. The mapping itself MUST NOT reject
them (§6 *Prompt caching*). Of the `prompt_cache` settings, only `automatic: true` and `ttl: "long"` send
nothing on the request, so only they are safe in a config shared with a server that rejects
`prompt_cache_options`; a marker's breakpoint is sent whatever the server.

`prompt_cache_options` is a **conditionally managed, non-additive** field (§6 *Managed-field collision*,
clause (b)): while the mapping produces it, an extras `prompt_cache_options` equal to the produced object is
a redundant no-op, and a **conflicting** one is **rejected pre-send** with `provider_invalid_request` (§7).
While the mapping does not produce it, as when `prompt_cache` is absent or is `{automatic: true}`, an extras
`prompt_cache_options` rides untouched. So do `prompt_cache_key` and the deprecated
`prompt_cache_retention`; neither is managed.

**Cache breakpoints.** A cache breakpoint marker (§3) realizes as `prompt_cache_breakpoint: {mode:
"explicit"}` on an OpenAI content part. The mapping MUST NOT send a `ttl` on it, whatever lifetime class the
marker or the call gives the breakpoint (§3 *Markers on one element*, §6 *Prompt caching*), since Chat
Completions rejects a request that carries one. A marked text or image block's part (§8.1.1.1) carries the
breakpoint. The elements of a message that can carry it are its content parts; tool calls are not content
parts.

- A marked message whose `content` is a non-empty string goes out with its content as a one-element array,
  `[{type: "text", text: <content>, prompt_cache_breakpoint: {...}}]`. This holds for every role:
  `system`, `user`, `assistant` and `tool`. An unmarked message keeps the string form. Empty or absent
  content adds no part.
- A marked message whose `content` is a block sequence takes the breakpoint on its last content part after
  the thinking strip above and the §3.1.7 drop.
- A marked `assistant` message with tool calls and no content part, because its content is empty or absent
  or the strip and the drop leave no text block, sends nothing for the marker (§3 *A marker that lands
  nowhere*).
- A marker on a `Tool` has no OpenAI wire form and sends nothing.

When at least one breakpoint lands on an `assistant` message whose content is a block sequence, the message
sends one text part per text block left after the strip and the drop, in order, each breakpoint on the part
it lands on, in place of the joined string the role table describes. Joined, every breakpoint would land at
the end of the whole text, past the point a marker on an earlier block names. When none lands, as when the
only marker sits on a block the drop removes, the message goes out as it would unmarked.

OpenAI writes at most four breakpoints per request and keeps the latest ones when given more. The mapping
MUST send every breakpoint its markers make and MUST NOT reject a request for carrying more than four.

**Wire-byte stability** (per §8 framing). The §8.1 mapping implementation applies the intra-impl
wire-byte stability rule to its outputs. Specifically: tool definitions, `tool_choice` records,
the messages list, and the `response_format.json_schema.schema` (per §8.1.5) all canonicalize
with sorted JSON object keys; the undeclared-field pass-through at the request-body root (per
§6's extras-pass-through contract) emits with sorted keys; inline-image data URIs (§8.1.1.1)
produce byte-stable encodings — the `data:<media_type>;base64,<base64_data>` format has only one
canonical form given the source block's fields.

##### 8.1.1.1 Content-block wire mapping

Each spec content block maps to one OpenAI content-array entry. A block that carries a cache breakpoint
marker (§3) adds `prompt_cache_breakpoint` to its entry (§8.1.1 *Cache breakpoints*).

| Spec block | OpenAI entry |
|---|---|
| `TextBlock { text }` | `{ "type": "text", "text": <text> }` |
| `ImageBlock` with `source: url { url }` | `{ "type": "image_url", "image_url": { "url": <url> } }`. The `detail` hint, when set on the spec block, becomes `image_url.detail`. |
| `ImageBlock { media_type, source: inline { base64_data } }` | `{ "type": "image_url", "image_url": { "url": "data:<media_type>;base64,<base64_data>" } }`. OpenAI's inline-image path goes through the same `image_url` entry shape with a `data:` URL; implementations MUST construct the data URI per RFC 2397, reading `media_type` from the ImageBlock and `base64_data` from its inline source. The `detail` hint, when set, becomes `image_url.detail`. |

Empty content blocks (e.g., a text block with empty `text`, or an image block with both
sources absent) are spec-invalid and MUST be rejected at pre-send validation per §3 /
`provider_invalid_request`. The wire never sees them. An empty text block that carries a signature
(§3.1.1) is valid; it comes from another provider's history, so this mapping strips it with its
signature and drops it (§3.1.7) rather than rejecting it.

OpenAI uses the same `image_url` content-entry shape for both URL-referenced and base64-inline
images (with the inline case expressed as a `data:` URL). Anthropic and Google use different
wire shapes; their own §8-style mapping sections (§8.2 Anthropic; future proposals for others)
define their own block→wire mappings without disrupting this one.

#### 8.1.2 Response mapping

A successful OpenAI response maps onto a §6 `Response` as follows:

- `message` — built from `choices[0].message` (assuming a single-choice request, which is the only
  shape v1 supports).
- `finish_reason` — `choices[0].finish_reason`. OpenAI's values are `stop`, `length`, `tool_calls`,
  `content_filter`, and `function_call` (legacy). Map `function_call` to `tool_calls`. Map any
  unknown `finish_reason` to `error`. When `choices[0].message.refusal` is a non-empty string and the
  message carries no `tool_calls`, the message's content is the refusal text and the `finish_reason` is
  `"content_filter"`, whatever value OpenAI reports. This matches the Anthropic mapping, where a
  refusal's text arrives as content and its `stop_reason: "refusal"` maps to `"content_filter"` (§8.2.2),
  and it keeps the message within §3. `raw` keeps the response as received.
- `usage` — built from the response's `usage` field. If `usage` is absent, the three baseline
  subfields (`prompt_tokens`, `completion_tokens`, `total_tokens`) MUST be `null`.
- `usage.cached_tokens` — sourced from the response's `usage.prompt_tokens_details.cached_tokens`
  field when present (the OpenAI Chat Completions wire shape; vLLM and other OpenAI-compatible
  servers that surface prompt-cache stats follow the same nesting). Set to `0` when the provider
  reports zero cache-hit tokens; absent when the provider does not report cache statistics. The
  newer OpenAI Responses API surfaces the same value at `usage.input_tokens_details.cached_tokens`;
  implementations targeting that endpoint source from the `input_tokens_details` path with the
  same semantics. **vLLM caveat**: vLLM servers require both `--enable-prefix-caching` (enables
  the cache) and `--enable-prompt-tokens-details` (surfaces the stats in the response) for this
  value to populate; servers configured without one or both report the cache field as absent or
  unpopulated.
- `usage.cache_creation_tokens`: sourced from `usage.prompt_tokens_details.cache_write_tokens` when
  present, with the same reported-zero and absent semantics as `cached_tokens`. `prompt_tokens` maps
  unchanged, since OpenAI's count already includes cached and written tokens.
- `usage.cache_creation_long_ttl_tokens`: left absent. Chat Completions usage does not split cache writes
  by lifetime.
- `raw` — the parsed JSON body of the OpenAI response, verbatim. Implementations MUST NOT redact,
  rewrite, or omit fields. Provider-specific extensions surface here unchanged (e.g.,
  `choices[0].logprobs`, vLLM's `prompt_logprobs`, LM Studio's runtime stats).

#### 8.1.3 Error mapping

| OpenAI condition | Spec category |
|---|---|
| HTTP 401, 403 | `provider_authentication` |
| HTTP 404 with model-not-found body | `provider_invalid_model` |
| HTTP 503 with model-loading body | `provider_model_not_loaded` |
| HTTP 429 | `provider_rate_limit` |
| HTTP 5xx (other), connection error, timeout | `provider_unavailable` |
| HTTP 400 with body indicating the bound model rejected a content block (e.g., image/audio/media-type rejection, unsupported `source` variant) | `provider_unsupported_content_block` |
| HTTP 400 (malformed request, schema violation) | `provider_invalid_request` |
| Successful HTTP response that fails to parse into §6 shape | `provider_invalid_response` |

#### 8.1.4 Concurrency

OpenAI-compatible servers vary in concurrency support — local servers may serialize internally,
hosted APIs do not. Implementations MUST NOT add a serialization layer; concurrent `complete()` calls
go to the wire concurrently. Providers that benefit from client-side concurrency limits use the
pipeline-utilities rate limiter or middleware, not this layer.

#### 8.1.5 Structured output

When `complete()` is called with a `response_schema`, the OpenAI-compatible request body includes
a `response_format` field:

```json
{
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "<implementation-derived identifier>",
      "schema": <response_schema verbatim>,
      "strict": true
    }
  }
}
```

The `name` field is required by OpenAI but does not affect output semantics; implementations
SHOULD derive a stable identifier from the schema (e.g., a hash, or the schema's `title` field
when present). The `strict: true` flag enables OpenAI's schema-constrained decoding path;
implementations SHOULD pass `strict: true` when the supplied schema satisfies the strict-mode
constraints (no `additionalProperties: true`, all properties listed in `required`, etc.), and
SHOULD fall back to `strict: false` when the schema does not satisfy the constraints. Validation is
identical regardless of `strict`: it happens post-receive against `response_schema`, and failures raise
`structured_output_invalid` (§7). The path a call reports is not. OpenAI documents schema-constrained
decoding only for `strict: true`, so the mapping reports a call sent with `strict: true` as the `"native"`
path (graph-engine §6 `structured_output_path`), and one sent with `strict: false`, or without `strict`,
as `"native_unenforced"`, whatever a particular OpenAI-compatible server does with the field.

When `complete()` is called without `response_schema` (or with `response_schema: null`), the
mapping **MUST NOT construct** a `response_format` of its own; the v0.4.0 wire shape is preserved
unchanged for free-form calls (absent an extras-supplied `response_format`, which rides the §6
extras pass-through untouched — see the managed-field clause below).

`response_format` is a **conditionally-managed** non-additive wire field (§6 *Managed-field collision*): it is
managed **while the mapping is producing it** — the native path (§8.1.5) when a `response_schema` is supplied,
where the mapping constructs `response_format` wholesale from the schema and its response consumer (§6 `parsed`,
§7 `structured_output_invalid` validation) depends on the model being constrained to that schema. On that path,
an extras-supplied `response_format` that **conflicts** with the mapping's schema-derived value is **rejected
pre-send** with `provider_invalid_request` (§7) — honoring it would constrain the model to the caller's format
while the mapping validates against `response_schema`, breaking structured output; the mapping **MUST NOT**
silently drop it or silently let it override. (A value equal to the managed value is a redundant no-op.) When
the mapping does **not** produce `response_format` — a free-form call (no schema), **or the §8.1.5.1
prompt-augmentation fallback path** (a schema is supplied but the request is issued *without* `response_format`)
— the field is unmanaged and an extras `response_format` rides the extras bag untouched.

##### 8.1.5.1 Fallback for providers without native structured output

OpenAI-compatible servers that do not implement `response_format` (older vLLM versions, some
LM Studio releases, some local-server wrappers) raise an error or silently ignore the field.
Implementations SHOULD detect this — either statically (via provider capability metadata) or
dynamically (a first-call attempt that returns an error) — and fall back to a prompt-augmentation
strategy:

1. Construct a modified copy of the message list with a system directive appended (or with the
   existing system message's content extended) instructing the model to return only valid JSON
   matching the `response_schema`. The directive SHOULD include the schema serialized as part
   of the prompt. The caller's original `messages` list MUST be left unchanged — the §5
   mutation rule applies to fallback paths the same as native paths.
2. Issue the underlying request without `response_format`.
3. Parse and validate the response content against `response_schema` per §6 `parsed`.
4. On validation failure, raise `structured_output_invalid` per §7.

**Marked system messages.** Step 1 leaves the choice between appending and extending to the
implementation, with one exception on this mapping. When the caller marked a system message with a cache
breakpoint (§3), the directive MUST go in a system message of its own, directly after the last system
message the caller marked. So it never extends a marked system message or comes before one, and the prefix
each marked system message caches is the one the caller built. The caller's messages keep their order and
go out as they would without the fallback. With no marked system message, step 1's choice stands. The rule
is this mapping's own: §8.2.5.1 has its own rule, and §8.3.5.1 follows this subsection's pattern without
this rule, since §8.3 sends nothing for a marker.

Fallback behavior is implementation-defined. Implementations MUST document whether `complete()`
with `response_schema` uses native `response_format` or prompt-augmentation, and SHOULD expose
a way for callers to inspect or override the path chosen. The path a call took is reported on the
typed LLM event as `structured_output_path` (graph-engine §6), so a caller or observer can inspect it
per call.

A server that silently ignores the native constraint is not detectable from the request. When an attempt
on the `strict: true` path returns content that is not well-formed JSON, or whose top level is not an
object, and was not cut short or refused, observability §5.5.7's `schema_not_honored` diagnostic reports
it. That diagnostic is not one of the detection arms above, and its condition **MUST NOT** by itself
trigger the fallback.

##### 8.1.5.2 Response mapping

When the response carries structured content (not tool calls):

- `message.content` is the response body's content string, verbatim, or the refusal text when the
  response is a refusal (§8.1.2).
- `parsed` is the deserialization of `message.content` against `response_schema`.
- `finish_reason` is mapped per §8.1.2 (typically `"stop"`).

When the response carries tool calls instead, the mapping follows §8.1.2 unchanged: `parsed` is
absent, `tool_calls` is populated, `finish_reason` is `"tool_calls"`.

#### 8.1.6 Streaming

When `complete()` is called with `stream` set (§5), the OpenAI-compatible mapping consumes the
Server-Sent Events streaming response and emits an `LlmTokenEvent` (graph-engine §6) per non-empty delta,
assembling the atomic `Response` per §6 *Streaming assembly*.

- **Request** — `stream: true` in the request body, plus `stream_options: {include_usage: true}` so
  the terminal chunk carries usage (OpenAI omits usage from streamed responses otherwise). `stream_options` is
  a **conditionally-managed** wire field (§6 *Managed-field collision*): while streaming, the mapping sets it for
  the usage collection its §6 *Streaming assembly* consumer depends on. An extras-supplied `stream_options` that
  **conflicts** with `{include_usage: true}` — e.g. `{include_usage: false}`, which would drop the terminal-chunk
  usage the mapping reads — is **rejected pre-send** with `provider_invalid_request` (§7); the mapping
  **MUST NOT** silently drop it or silently let it override (a matching value is a no-op). For a non-streaming
  call the mapping sends no `stream_options`, so an extras `stream_options` is unmanaged and rides untouched.
  The `stream` flag is the wire realization of the declared `complete(stream: …)` argument and is a **managed
  non-additive** field (§6 clause (b)). Because the call always fixes a stream mode (`complete(stream: …)` carries
  a value), it is **always** managed — there is no declared-field-absent branch: a matching extras `stream` is a
  redundant no-op, and a **conflicting** one (e.g. an extras `stream: false` on a streaming call, which would
  break the mapping's streaming consumer) is **rejected pre-send** with `provider_invalid_request` (§7). The
  mapping **MUST NOT** silently drop it or let it override the mode the call fixed.
- **Wire** — Server-Sent Events: each `data:` line is a chunk whose `choices[].delta` carries a
  `content` delta, a `refusal` delta, `tool_calls` deltas (each with an `index` and partial `id` /
  `function.name` / `function.arguments` fields), and/or a reasoning delta (see below). The
  `data: [DONE]` sentinel terminates the stream.
- **Content deltas** → `LlmTokenEvent(delta_kind: "content")` (§5), except an empty one, such as the
  `""` many servers send in a stream's first chunk (§6 *Streaming assembly*), concatenated into
  `message.content` per §6. A `refusal` delta is a content delta: OpenAI streams a refusal's text
  there in place of `content`, so each piece is emitted as a content token event as it arrives.
- **Tool-call deltas** → reassembled into `message.tool_calls` per §6; NOT emitted as token events.
- **finish_reason / usage** — `finish_reason` is set on the last content-bearing chunk's
  `choices[].finish_reason` (one of `stop`, `length`, `tool_calls`, `content_filter`). With
  `stream_options.include_usage` set, a final chunk with empty `choices` carries `usage`, followed by
  the `[DONE]` sentinel. When the chunks' `choices[].delta.refusal` pieces, concatenated, form a
  non-empty string and the stream carried no tool-call deltas, the `finish_reason` is
  `"content_filter"`, whatever value the last chunk reports, as for an atomic response (§8.1.2). The
  refusal pieces are content deltas, so the refusal's text becomes the message's content, as it does
  for an atomic response that carries no tool calls. The pieces are content whether or not tool-call
  deltas arrive, since each is emitted as it streams.

**Reasoning deltas (OpenAI-compatible extension).** Base OpenAI Chat Completions does **not** stream
raw reasoning — its reasoning models do not expose chain-of-thought over this API. Streamed reasoning
is an OpenAI-compatible *extension* offered by reasoning-model servers, and the delta field name
**varies by backend**: `choices[].delta.reasoning_content` (DeepSeek, and earlier vLLM) and
`choices[].delta.reasoning` (current vLLM). The mapping MUST recognize **either** as a reasoning delta
→ `LlmTokenEvent(delta_kind: "reasoning")`, assembling into the terminal `Response`'s reasoning blocks
per §6. On these backends a reasoning delta and a content delta are mutually exclusive within a single
chunk, and reasoning tokens stream first, then content. A backend that emits neither extension field
streams no reasoning token events (the vanilla-OpenAI case). The streamed-chunk shapes above (the
`stream_options` flag, `finish_reason` / `usage` chunk positioning, the `[DONE]` sentinel, tool-call
delta fields, and the two reasoning-delta field names) are **verified against current OpenAI, vLLM,
and DeepSeek streaming docs** (2026-06-20; tracked in `docs/compatibility.md`). The `refusal` delta
field is verified against OpenAI's SDK chunk type (2026-10-20).

### 8.2 Anthropic Messages mapping

The Anthropic Messages API (`POST /v1/messages`) is the provider-native protocol for Anthropic's
Claude model family. Its wire shape diverges from §8.1's OpenAI-compatible mapping: `system` is a
top-level request field rather than a message role; tool calls and tool results are content
blocks (not a separate `tool_calls` field and `tool` role); `tool_choice` has a different shape;
`max_tokens` is required; the tool definition uses `input_schema`; and extended-thinking models
emit reasoning content blocks that are round-trip-load-bearing for multi-turn correctness.

#### 8.2.1 Request mapping

**System extraction.** Spec messages with `role: "system"` are removed from the message list and
their text content is concatenated into Anthropic's top-level `system` request field
(joined with `\n\n` when more than one system message is present, preserving order). When a system
message carries a cache breakpoint marker, `system` goes out as an array of text blocks instead (*Cache
breakpoints*, below). The `messages` array sent to Anthropic contains only `user` and `assistant` entries.
Implementations MUST reject (`provider_invalid_request`) any system message containing non-text
content.

**Message body shape.** Each remaining spec message maps to one Anthropic message:

| Spec role | Anthropic role | Notes |
|---|---|---|
| `user` | `user` | String `content` maps directly; a content-block sequence maps per §8.2.1.1. |
| `assistant` (no tool calls, no thinking) | `assistant` | `content` becomes Anthropic's `content`. |
| `assistant` (with tool calls and/or thinking) | `assistant` | Tool calls become `tool_use` content blocks; thinking / redacted-thinking blocks pass through. See §8.2.1.1. |
| `tool` | (no direct Anthropic role) | Maps via §8.2.1.2 to an Anthropic `user` message containing `tool_result` content blocks. |

**Tool definitions.** A §4 `Tool` `{name, description, parameters}` maps to an Anthropic `tools`
entry as `{name, description, input_schema}` — note `input_schema`, not `parameters`; the JSON
Schema passes through verbatim under the renamed key.

**`tool_choice` mapping.** The §5 `tool_choice` maps to Anthropic's `tool_choice` field:

| Spec `tool_choice` | Anthropic wire body |
|---|---|
| `null` / absent | (field omitted) |
| `"auto"` | `{"type": "auto"}` |
| `"required"` | `{"type": "any"}` |
| `"none"` | `{"type": "none"}` |
| `{type: "tool", name: X}` | `{"type": "tool", "name": X}` |

The `"required"` → `"any"` rename is the load-bearing translation (the spec's cross-vendor name
maps to Anthropic's wire name for the same semantic). Anthropic's optional
`disable_parallel_tool_use` field, when a caller needs it, is supplied via the extras-pass-through
path.

**RuntimeConfig field mapping.** The §6 `RuntimeConfig` declared fields map to the Anthropic
request body:

- `temperature`, `top_p`, `stop_sequences` map directly (`stop_sequences` matches
  Anthropic's wire-key convention exactly — no rename).
- `max_tokens` maps directly. Anthropic requires this field on every request; if
  `RuntimeConfig.max_tokens` is `null` or absent, implementations MUST reject at pre-send
  validation (`provider_invalid_request`) identifying `max_tokens` as required by this mapping.
  The mapping MUST NOT default to a magic value.
- `seed`, `frequency_penalty`, `presence_penalty` — Anthropic does NOT support these (its Messages
  API has no `seed` parameter and no penalty parameters). If supplied
  (non-`null`), implementations MUST raise `provider_invalid_request` at pre-send validation
  identifying the unsupported field. Quiet drop is forbidden.
- `prompt_cache`: `automatic: true` realizes as the top-level `cache_control` field (*Prompt caching*,
  below).

The bound model identifier becomes Anthropic's `model` field. Undeclared `RuntimeConfig` fields
appear at the request-body root per §6's extras-pass-through contract; the mapping does NOT
validate, rename, or transform them.

**Declared-field realizations (§6 clause (b)).** The declared fields above are emitted under their Anthropic
wire names, each **managed while the mapping produces it**. `stop_sequences` (no rename) is **list-shaped / additive**:
while set, an extras `stop_sequences` **merges** with the declared value(s) (declared first, de-duplicated
first-occurrence-wins); Anthropic's `stop_sequences` is array-only, so there is no scalar-string coercion. The
scalar fields `temperature`, `top_p`, and `max_tokens` are **non-additive**: a matching extras value of
the same name is a redundant no-op, a **conflicting** one is **rejected pre-send** `provider_invalid_request`.
While the mapping emits no key for a declared field, as when the field is **absent**, an extras key of that name
rides untouched (`max_tokens`, required by this mapping, has no absent branch — an absent `max_tokens` is already
rejected above). The top-level `cache_control` is covered under *Prompt caching*, below. The Anthropic body `stream` field is the wire realization of the declared `stream` argument (§5),
managed as §8.1.6 manages its own: the mapping sends `stream: true` for a `stream`-set call (§8.2.6) and no
`stream` key otherwise. Because every call fixes a stream mode, the field is managed on every call. An extras
`stream` matching the call's mode, `true` on a `stream`-set call or `false` on a call without it, is a redundant
no-op; a **conflicting** one, `false` on a `stream`-set call or `true` on a call without it, is **rejected
pre-send** with `provider_invalid_request`. The mapping MUST NOT drop a conflicting value silently or let it
override the mode the call fixed.

**Prompt caching.** `prompt_cache.automatic: true` realizes as the top-level request field `cache_control:
{type: "ephemeral", ttl?}`. Its `ttl` is the vendor value of `prompt_cache.ttl` by §6's table, `"5m"` for
`short` and `"1h"` for `long`, and is absent when `prompt_cache.ttl` is. `automatic: false` and an absent
`automatic` send no top-level `cache_control`; Anthropic does not cache automatically by default. A `ttl`
with no `automatic: true` sends nothing at the top level and serves as the default lifetime class for
markers (§3).

The top-level `cache_control` is a **conditionally managed, non-additive** field, under the rule §8.1.1
gives `prompt_cache_options`: while the mapping produces it, an extras `cache_control` equal to the produced
object is a redundant no-op, and a **conflicting** one is **rejected pre-send** with
`provider_invalid_request` (§7). While `automatic` is not `true`, an extras `cache_control` rides untouched.

**Cache breakpoints.** A cache breakpoint marker (§3) realizes as `cache_control: {type: "ephemeral",
ttl?}` on the wire element it marks. Its `ttl` is the vendor value of the breakpoint's lifetime class (§3
*Markers on one element*, §6 *Prompt caching*), `"5m"` for `short` and `"1h"` for `long`, and is absent
when the breakpoint has no class.

| Marked element | Where `cache_control` goes |
|---|---|
| `Tool` | its `tools` entry |
| text or image block | its content block (§8.2.1.1) |
| `user` or `assistant` message | the last block of the message's wire content that can carry it (below) |
| `tool` message | its `tool_result` block (§8.2.1.2) |
| `system` message | its own block in the `system` array (below) |

- **Marked `user` and `assistant` messages.** A message's wire content is its content blocks after the
  §3.1.7 strip and drop, followed by one `tool_use` block per tool call (§8.2.1.1). A marked message whose
  content is a non-empty string sends it as a text block (§8.2.1.1), so there is a block to mark. `cache_control` goes on the last block of the wire content, skipping thinking and
  redacted-thinking blocks, which cannot carry it. So a marked assistant message with tool calls caches
  through its last `tool_use` block, whatever its content holds. A marked message with no block left to
  carry it, such as an assistant message holding only thinking blocks, sends nothing for the marker (§3 *A
  marker that lands nowhere*).
- **Marked `system` messages.** When any `system` message carries the marker, the `system` field goes out
  as an array with one text block per system message, in order, in place of the string *System
  extraction* describes. Each block holds that message's text, and the block of every system message but
  the last ends with `\n\n`, so the blocks' texts concatenate to the string *System extraction* would
  send. A block the prompt-augmentation fallback adds after them (§8.2.5.1) does not change this.
  `cache_control` goes on the block of each marked message. With no marked system message, `system` keeps
  the string form, so an unmarked request's wire bytes do not change. One block per message keeps each
  breakpoint where the caller put it, where a single joined block would move it to the end of the last
  system message.
- **The breakpoint limit.** Anthropic accepts at most four breakpoints per request, and automatic caching
  takes one of them. The mapping counts the `cache_control` entries it would send for markers, plus one
  when `prompt_cache.automatic` is `true`, and MUST reject a request whose count exceeds four before
  sending, with `provider_invalid_request` (§7). A top-level `cache_control` supplied through extras is not
  counted: the mapping does not interpret an extras value, and Anthropic decides what it does with it. The
  count is of entries, not markers: markers merged onto one element count once, and a marker that lands
  nowhere counts zero. Anthropic's other limits stay with Anthropic and map by §8.2.3, among them its rule
  that a longer-lived breakpoint precede a shorter one and its rule that, with automatic caching, an
  explicit breakpoint on the last block carry the automatic one's `ttl`.

**Wire-byte stability** (per §8 framing). The §8.2 mapping implementation applies the intra-impl
wire-byte stability rule to its outputs. Specifically: `system` extraction concatenates with a
stable separator (`\n\n` per §8.2.1) and preserves source order, so the result is byte-stable, and so is
the array form a marked system message gives it;
`tools[].input_schema` canonicalizes with sorted JSON object keys; `tool_use` and `tool_result`
content blocks (per §8.2.1.1 / §8.2.1.2) serialize with sorted keys; the `tool_use.input` field
(deserialized mapping per the §8.2.1.1 row) canonicalizes recursively.

##### 8.2.1.1 Content-block wire mapping

This sub-subsection covers two wire-encoding paths. Spec content blocks (per §3.1) in message
`content` map to Anthropic content entries per the table. Spec `ToolCall` records in the
`assistant` message's top-level `tool_calls` field (per §3) are NOT §3 content blocks — the
mapping extracts them and serializes them as Anthropic `tool_use` wire entries (and parses
inbound `tool_use` entries back into `Response.message.tool_calls`).

| Spec source | Anthropic wire entry |
|---|---|
| `TextBlock { text }` (content block) | `{ "type": "text", "text": <text> }` |
| `ImageBlock` with `source: url { url }` (content block; user-only) | `{ "type": "image", "source": { "type": "url", "url": <url> } }`. The `detail` hint is dropped — Anthropic does not honor it. |
| `ImageBlock { media_type, source: inline { base64_data } }` (content block; user-only) | `{ "type": "image", "source": { "type": "base64", "media_type": <media_type>, "data": <base64_data> } }`. The `detail` hint is dropped. |
| `ToolCall { id, name, arguments }` from `tool_calls` field (extracted at wire) | `{ "type": "tool_use", "id": <id>, "name": <name>, "input": <arguments> }`. `arguments` is the deserialized mapping; Anthropic accepts an object directly under `input` (no JSON-string serialization, unlike §8.1.1). |
| `ThinkingBlock { text, signature }` (content block; assistant-only) | `{ "type": "thinking", "thinking": <text>, "signature": <signature> }`. The signature passes through verbatim in both directions. |
| `RedactedThinkingBlock { data }` (content block; assistant-only) | `{ "type": "redacted_thinking", "data": <data> }`. The data blob passes through verbatim in both directions. |

Empty content blocks are spec-invalid and MUST be rejected at pre-send validation per §3 /
`provider_invalid_request`. An empty `ThinkingBlock` that carries a signature (§3.1.4) is valid and is sent
as `{ "type": "thinking", "thinking": "", "signature": <signature> }`. An empty `TextBlock` that carries a
signature (§3.1.1) comes from another provider's history, since Anthropic signs no text blocks, so this
mapping strips it with its signature and drops it (§3.1.7) rather than rejecting it.

A block that carries a cache breakpoint marker (§3) adds `cache_control` to its entry (§8.2.1 *Cache
breakpoints*). A marked `user` or `assistant` message whose `content` is a non-empty string sends that
string as a text block, `{"type": "text", "text": <content>}`, so there is a block to mark, and §8.2.1
places the message's `cache_control`; an unmarked message's form does not change. Empty or absent content
adds no block, since an empty unsigned text block is invalid (§3.1.1).

##### 8.2.1.2 `tool` role bidirectional translation

Spec `tool` messages (§3) do not map to any Anthropic role. The mapping translates
bidirectionally.

**Spec → Anthropic (on send):** each consecutive run of spec `tool` messages collapses into a
single Anthropic `user` message whose content is an array of `tool_result` blocks — one per
spec `tool` message, preserving order: `{ "type": "tool_result", "tool_use_id":
<tool_call_id>, "content": <content> }`. The collapse is required because Anthropic forbids
consecutive messages of the same role; the user message carrying the tool results follows the
assistant's prior `tool_use` blocks. Anthropic's optional `is_error` field on a `tool_result`
is supplied via the extras path when a caller signals tool failure.

**Anthropic → Spec (on receive):** the user message's content blocks are walked in order. Each
`tool_result` block maps to one spec `tool` message (`tool_call_id` ← `tool_use_id`, content ←
the block's `content`); each maximal run of non-`tool_result` blocks maps to one spec `user`
message carrying those blocks. The walk preserves the original block order across the emitted
spec messages.

The send-side collapse (above) only ever produces `user` messages whose content is entirely
`tool_result` blocks, so a conversation OA itself produced round-trips exactly. For an
externally-authored Anthropic `user` message that interleaves `tool_result` blocks with other
content, the receive split preserves block order and the tool-call/tool-result pairing but
re-segments the interleaved message into multiple spec `user` / `tool` messages (one per
maximal run); a subsequent send re-collapses consecutive `tool` messages per the send rule.
Content and order are preserved; the exact message-boundary segmentation MAY differ from the
original wire shape.

#### 8.2.2 Response mapping

A successful Anthropic response maps onto a §6 `Response`:

- `message` — built from the response's `role: "assistant"` and `content` array. Anthropic
  `text` / `thinking` / `redacted_thinking` entries map to spec `TextBlock` / `ThinkingBlock` /
  `RedactedThinkingBlock` content blocks (per §8.2.1.1), preserving their relative order on
  `Message.content`. Anthropic `tool_use` entries are NOT content blocks — per §3, `ToolCall`
  is the top-level `message.tool_calls` field, not a §3.1 content-block type — so they are
  extracted to `Response.message.tool_calls` (next bullet) and do NOT appear on
  `Message.content`. A content entry of a type this mapping does not model (any type §8.2.1.1 does not
  map, such as a server-side tool block) is left out of `message.content` and `message.tool_calls`. It
  stays in `raw`, verbatim, and is not an error. A `text` entry with empty text and no `signature` MUST be
  left out of the message and kept in `raw`: it carries nothing, and as a `TextBlock` it would be invalid
  (§3.1.1). A response with no content and no tool calls left, such as a refusal with an empty `content`
  array, has the empty string as its content, which §3 allows only for a `"content_filter"`, `"length"` or
  `"error"` finish reason; for any other it raises `provider_invalid_response` (§7).
- `tool_calls` — the `tool_use` entries from the content array, extracted in wire order onto
  `Response.message.tool_calls` as spec `ToolCall` records (mirroring §8.1's flatter shape so
  callers see tool calls in the same place regardless of provider). Order within the
  `tool_calls` list follows the order the `tool_use` entries appeared in the Anthropic response.
- `finish_reason` — derived from Anthropic's `stop_reason`:

  | Anthropic `stop_reason` | Spec `finish_reason` |
  |---|---|
  | `end_turn` | `"stop"` |
  | `max_tokens` | `"length"` |
  | `stop_sequence` | `"stop"` (the matched sequence is preserved in `Response.raw.stop_sequence`) |
  | `tool_use` | `"tool_calls"` |
  | `pause_turn` | `"stop"` (a long-running turn the provider paused; the caller MAY continue by passing the response back, but only when its content held no unmodeled entries, since the mapped message leaves them out; the pause is preserved in `Response.raw.stop_reason`) |
  | `refusal` | `"content_filter"` (the refusal category, when present, is preserved in `Response.raw.stop_details`) |
  | (unknown) | `"error"` |

- `usage`:
  - `usage.prompt_tokens` ← `input_tokens` + `cache_read_input_tokens` + `cache_creation_input_tokens`,
    Anthropic's total input. A cache counter the response does not carry adds nothing. A counter that is
    present but malformed makes `prompt_tokens`, and so `total_tokens`, not reported (§7 *Malformed usage
    counter*).
  - `usage.cached_tokens` ← `cache_read_input_tokens`, and `usage.cache_creation_tokens` ←
    `cache_creation_input_tokens`, each when present; `0` is a reported zero.
  - Anthropic types both cache counters as a number or `null`. A cache counter whose value is `null` is
    treated as not carried: it adds nothing to `prompt_tokens` and leaves its §6 field absent.
  - `usage.cache_creation_long_ttl_tokens` ← `cache_creation.ephemeral_1h_input_tokens` when present;
    absent when it or the `cache_creation` object is absent or `null`.
  - `usage.completion_tokens` ← `output_tokens`, and `usage.total_tokens` ← `prompt_tokens` +
    `completion_tokens` (or `null` per §6's rules; a derived total whose addend is not reported, malformed or
    absent, is itself `null` per §7 *Malformed usage counter*, never the surviving addend).
- `raw` — the parsed JSON response body, verbatim. Anthropic-specific fields (response `id`,
  the `model` used, cache token counts, `stop_details`) surface here unchanged.

#### 8.2.3 Error mapping

The error envelope is `{"type": "error", "error": {"type": <error_type>, "message": <string>},
"request_id": <string>}`.

| Anthropic condition | Spec category |
|---|---|
| HTTP 401 `authentication_error` | `provider_authentication` |
| HTTP 402 `billing_error` | `provider_authentication` (account-level access failure; the specific type appears in `Response.raw`) |
| HTTP 403 `permission_error` | `provider_authentication` |
| HTTP 404 `not_found_error` (model-not-found body) | `provider_invalid_model` |
| HTTP 413 `request_too_large` | `provider_invalid_request` |
| HTTP 429 `rate_limit_error` | `provider_rate_limit` |
| HTTP 500 `api_error` | `provider_unavailable` |
| HTTP 504 `timeout_error` | `provider_unavailable` |
| HTTP 529 `overloaded_error` | `provider_unavailable` |
| HTTP 5xx (other), connection error, client timeout | `provider_unavailable` |
| HTTP 400 with body indicating the model rejected a content block (image / media-type / unsupported source) | `provider_unsupported_content_block` |
| HTTP 400 `invalid_request_error` (other malformed-request causes) | `provider_invalid_request` |
| Successful HTTP response that fails to parse into §6 shape | `provider_invalid_response` |

Anthropic's `error.type` and `request_id` surface in `Response.raw` for finer-grained handling.

#### 8.2.4 Concurrency

Matches §8.1.4. Anthropic's hosted API supports concurrent requests; implementations MUST NOT
add a serialization layer. Client-side rate-limit needs use the pipeline-utilities rate limiter
or middleware, not this layer.

#### 8.2.5 Structured output

The Anthropic Messages API provides native structured output (generally available on current
Claude models) via the top-level `output_config.format` request field.

**Native: `output_config.format`.** When `complete()` is called with a `response_schema`, the
mapping sets:

```json
{
  "output_config": {
    "format": {
      "type": "json_schema",
      "schema": <response_schema verbatim>
    }
  }
}
```

The `type: "json_schema"` discriminator is required; the GA path requires no beta header.
Anthropic's constrained decoding guarantees well-formed JSON with the schema's field types and required
properties. It does not guarantee the capitalization of string `enum` and `const` values: a response
that differs from the schema only in that capitalization completes normally, with
`stop_reason: "end_turn"`, and fails validation. A call on this path reports the `"native"` path
(graph-engine §6 `structured_output_path`). The
structured JSON is returned as the assistant message's text content; the mapping parses it into
`Response.parsed` and validates against `response_schema` per §6. On validation failure raise
`structured_output_invalid` (§7).

Three non-conformance cases are inherent to the provider and are NOT validation bugs: a
`stop_reason: "refusal"` (the refusal takes precedence, so output might not match the schema), a
`stop_reason: "max_tokens"` (truncation), and the capitalization case above. In each case the mapping
surfaces the non-conforming content and the mapped `finish_reason` (`content_filter`, `length` or
`stop`) per §6 / §7; implementations MUST NOT silently coerce these into a schema-conforming shape.

When `complete()` is called without a `response_schema`, the request MUST NOT include
`output_config`; the free-form wire shape is preserved.

(Anthropic's complementary strict-tool-use feature — `strict: true` on a tool definition —
constrains tool-call *arguments* to the tool's input schema, with the same inherent exceptions as
above, not the *response* shape; it is a tool-parameter feature reachable via the tool-definition
extras path, not part of this structured-output mapping.)

##### 8.2.5.1 Fallback for models without native structured output

Claude models predating native `output_config.format` support fall back to a pre-native pattern.
Implementations SHOULD prefer tool-call coercion (stronger conformance) and MUST document which
path a given call uses. The path a call took is reported on the typed LLM event as
`structured_output_path` (graph-engine §6), so a caller or observer can inspect it per call.

**Tool-call coercion** (preferred fallback). When the caller's `tools` list is empty or absent,
construct a synthetic tool whose `input_schema` is the `response_schema`, add it to `tools`, and
set `tool_choice` to `{"type": "tool", "name": <synthetic name>}`. The response's
`tool_use.input` for the synthetic tool becomes `Response.parsed`. Unavailable when the caller
already supplies tools (the synthetic tool would override the caller's tool intent).

**Prompt-augmentation** (last-resort fallback). Per §8.1.5.1: append a schema directive to the
`system` field (or message list), issue the request otherwise unmodified, parse and validate the
text response against `response_schema`, raise `structured_output_invalid` on failure. The
caller's original `messages` MUST be left unchanged.

The directive MUST NOT go into a block or message the caller marked with a cache breakpoint (§3). When the
caller marked a system message, the directive MUST go in a text block of its own at the end of the
`system` array (§8.2.1 *Cache breakpoints*), after the caller's blocks, with no `cache_control`, so it never
goes into a caller's block or comes before a marked one. That block's text SHOULD begin with `\n\n`, the
separator between the caller's blocks, so the directive does not run into the last system message's text.
When the place the directive would otherwise go is inside a marked message, as when an implementation that
extends the last message finds a marked `user` message there, it MUST go in `system`, which every request
can carry. A directive in a message of its own after a marked message is not inside it, so this rule does
not move it. The elements the caller marked then go out as they would without the fallback, and the prefix
a marked system message caches is the one the caller built. §8.1.5.1 has a rule of its own for §8.1.

#### 8.2.6 Streaming

When `complete()` is called with `stream` set (§5), the Anthropic mapping sends `"stream": true` (§8.2.1)
and consumes the server-sent event stream. Each event has an SSE `event:` name and a `data:` object whose
`type` matches the name.

**Assembly.** The mapping rebuilds Anthropic's atomic `Message` from the events and maps it to the §6
`Response` by §8.2.2, unchanged:

- `message_start` carries the `Message` with empty `content`. It is the assembled message's initial value,
  with every field it carries.
- Each content block arrives as `content_block_start`, any number of `content_block_delta` events and
  `content_block_stop`, keyed by `index`, the block's position in the final `content` array. Events for
  different indexes MAY interleave, and each applies to its own block. The block in `content_block_start` is
  the block's initial value, and each delta extends it:
  - `text_delta` appends `text` to a `text` block;
  - `citations_delta` appends its `citation` to the `text` block's `citations` list. When the first one
    arrives and the start event carried no `citations`, or `null`, the list starts as `[]`; a block that gets
    no `citations_delta` keeps the start event's value, or its absence. Citations are not part of a
    `TextBlock` (§3.1.1), so they are visible on `raw` only, as for an atomic response;
  - `thinking_delta` appends `thinking` to a `thinking` block;
  - `signature_delta` sets the `thinking` block's `signature`;
  - `input_json_delta` appends `partial_json` to the input buffer of the block, for any block whose start
    event carries an `input` (`tool_use`, and server-side tool blocks such as `server_tool_use`). The buffer
    starts empty, whatever `input` the start event carries, and the mapping parses it as JSON at
    `content_block_stop`, where the parsed value replaces the block's `input`. An empty buffer, which a tool
    with no arguments produces, keeps the start event's `input`. A buffer that does not parse becomes the
    block's `input` as a string, so `raw` keeps the bytes verbatim. For a `tool_use` block the tool call is
    then malformed: under a `stop_reason` that maps to `"error"`, its `arguments` are `null` (§3
    *Validation under `finish_reason: "error"`*); under any other, the response raises
    `provider_invalid_response` (§3). For a block the mapping does not model it is not an error: the block
    stays in `raw` with the string as its `input` (§8.2.2).
  - A block that arrives whole, with no deltas, such as `redacted_thinking`, takes its value from
    `content_block_start`.
  - A block of a type the mapping does not model is assembled from its events like any other and then left
    out of the message by §8.2.2, staying in `raw`. A delta type the mapping does not recognize is ignored:
    Anthropic's versioning policy allows it to add new variants to enum-like output values, and a delta
    type is one.
- Each `message_delta` replaces the message's value for every key in its `delta`, among them
  `stop_reason`, `stop_sequence` and `stop_details`, and for every other top-level field the event carries
  besides `type`, `delta` and `usage`. Its `usage` counts are cumulative, so each key it carries replaces
  the same key in the message's `usage`. A counter whose value is `null` is not carried and replaces
  nothing: Anthropic types `message_delta`'s `input_tokens` and both cache counters as nullable, and a
  `null` there would otherwise leave `prompt_tokens`, and so `total_tokens`, not reported.
  `message_delta` usage carries no `cache_creation` object, so the merged usage keeps the one
  `message_start` sent.
- `message_stop` ends the stream.
- `ping` events are ignored. An event type the mapping does not recognize is ignored too, as Anthropic's
  streaming documentation instructs.

The assembled message's `stop_reason` maps by §8.2.2's table and its `usage` by §8.2.2's usage rule. The
merged `usage` is this mapping's terminal usage (§6 *Streaming assembly*). `raw` is the assembled
`Message`.

**Token events.** Each non-empty `text_delta` is emitted as it arrives as
`LlmTokenEvent(delta_kind: "content")`, and each non-empty `thinking_delta` as
`LlmTokenEvent(delta_kind: "reasoning")` (§5, §6 *Streaming assembly*). `citations_delta`,
`signature_delta`, `input_json_delta` and a block that arrives whole emit none. A delta on a block of a type
the mapping does not model emits none, whatever its delta type, since the block is not part of the message.
Tool-call input is
reassembled into `message.tool_calls`, per §6. With thinking display omitted, the thinking block assembles
to an empty signed `ThinkingBlock` (§3.1.4) and emits no reasoning events.

**Errors.** An HTTP error before the stream starts maps by §8.2.3. An `error` event inside the stream maps
its `error.type` through §8.2.3's table as the HTTP response with that type would map (`rate_limit_error`
to `provider_rate_limit`, `overloaded_error` to `provider_unavailable`, `invalid_request_error` to
`provider_invalid_request`, and so on); a type the table does not list maps to `provider_unavailable`. A
stream that ends before `message_stop`, for a dropped connection or a client timeout, is a connection
error, `provider_unavailable`. Either way the call raises, even when events follow the error, and the token
events already emitted stand, followed by the terminal `LlmFailedEvent` (graph-engine §6).

**Structured output.** §8.2.5's paths apply to the assembled message, and `parsed` is validated at the end,
per §6. On the tool-coercion path the structured content arrives as `input_json_delta` on the synthetic
tool's block, so it emits no content token events.

The event names and order, the five delta types (`text_delta`, `input_json_delta`, `thinking_delta`,
`signature_delta`, `citations_delta`), cumulative `message_delta` usage, `ping`, the `error` event, whole
`redacted_thinking` blocks and the empty `thinking_delta` sent with thinking display omitted are verified
against Anthropic's streaming, citations and API-versioning documentation (tracked in
`docs/compatibility.md`).

### 8.3 Google Gemini mapping

The Gemini `generateContent` API
(`POST /v1beta/models/{model}:generateContent`) is the
provider-native protocol for Google's Gemini model family.

#### 8.3.1 Request mapping

**System extraction.** Any §3 messages with `role: "system"` are
removed from the spec message list; their text content is
concatenated (joined with `\n\n` when more than one is present,
preserving order) into Gemini's top-level `systemInstruction`
field as a `Content` object: `{"parts": [{"text": <concatenated>}]}`.
The `contents` array sent to Gemini contains only `user` and
`model` role entries. Non-text content in system messages is
rejected at pre-send validation (`provider_invalid_request`).

**Role + body shape.** Each remaining spec message maps to one
Gemini `Content`:

| Spec role | Gemini `role` | Notes |
|---|---|---|
| `user` | `user` | `content` maps to `parts` per §8.3.1.1. |
| `assistant` | `model` | `content` blocks + `tool_calls` map to `parts` per §8.3.1.1. |
| `tool` | (no direct Gemini role) | Maps via §8.3.1.2 bidirectional translation to a `user`-role `Content` containing `functionResponse` parts. |

The spec `assistant` role name translates to Gemini's `model` on
send and back to `assistant` on receive.

**Tool definitions.** A §4 `Tool` `{name, description, parameters}`
maps into Gemini's `tools[].functionDeclarations[]`:

```json
{
  "tools": [
    {
      "functionDeclarations": [
        { "name": <name>, "description": <description>, "parameters": <parameters> }
      ]
    }
  ]
}
```

The spec `parameters` JSON Schema passes through under
`parameters` verbatim.

**Tool-choice mapping.** The §5 `tool_choice` parameter maps to
Gemini's `toolConfig.functionCallingConfig`:

| Spec `tool_choice` | Gemini `functionCallingConfig` |
|---|---|
| `null` / absent | (field omitted) |
| `"auto"` | `{"mode": "AUTO"}` |
| `"required"` | `{"mode": "ANY"}` |
| `"none"` | `{"mode": "NONE"}` |
| `{type: "tool", name: X}` | `{"mode": "ANY", "allowedFunctionNames": [X]}` |

The `"required"` → `"ANY"` rename is the load-bearing translation
(spec's cross-vendor name → Gemini's wire name). A specific-tool
choice maps to `ANY` mode constrained to a single allowed function
name. Gemini's fourth mode, `VALIDATED` (the model may call only
declared functions, validated against their schemas, or respond
in natural language), has no §5 `tool_choice` analogue; it is
reachable via the extras-pass-through path (`toolConfig` supplied
as an extras-container key) and is documented here so implementations
recognize it rather than treating it as invalid.

**RuntimeConfig field mapping.** The §6 `RuntimeConfig` declared
fields map to `generationConfig`, except `prompt_cache` (*Prompt
caching*, below):

- `temperature` → `generationConfig.temperature`
- `top_p` → `generationConfig.topP`
- `max_tokens` → `generationConfig.maxOutputTokens`
- `stop_sequences` → `generationConfig.stopSequences`
- `seed` → `generationConfig.seed`
- `frequency_penalty` → `generationConfig.frequencyPenalty`
- `presence_penalty` → `generationConfig.presencePenalty`

`max_tokens` is optional for Gemini (server default applies when
absent) — unlike Anthropic, no required-field validation.

All seven declared sampling fields above map to `generationConfig`:
Gemini's `GenerationConfig` carries `seed`, `frequencyPenalty`, and
`presencePenalty` alongside `temperature` / `topP` / `maxOutputTokens` /
`stopSequences`. So, like the §8.1 OpenAI mapping (and unlike §8.2
Anthropic, which lacks the penalties), the Gemini mapping has no
unsupported-sampling-field rejections — each of the seven has a
direct `generationConfig` target. Out-of-range values (e.g.,
`frequencyPenalty` / `presencePenalty` outside Gemini's documented
bounds) are surfaced by Gemini per §8.3.3, not pre-validated by the
mapping.

Gemini's `topK` is not a §6 declared field; callers needing it
supply it via the extras-pass-through path, which the §8.3
mapping places under `generationConfig`.

**Prompt caching.** Gemini caches implicitly on its 2.5 and later
models and has no request field to turn that on or off or give it a
lifetime. The mapping sends nothing for `prompt_cache` (§6) and
nothing for a cache breakpoint marker (§3), so a request carrying
either goes out as the same request without them. A malformed one is
still rejected before sending (§3, §6). Gemini's explicit cache, a
`cachedContents` resource the caller creates and then references, is
out of scope (§10).

The bound model identifier becomes the `{model}` path segment in
the request URL (not a body field).

**Undeclared `RuntimeConfig` fields** pass through per §6's
extras-pass-through contract. Because Gemini nests sampling
parameters under `generationConfig`, the §8.3 mapping places
undeclared keys under `generationConfig` (not the request root),
matching where Gemini expects generation parameters. The mapping
does NOT validate, rename, or transform undeclared keys.

**Declared-field realizations (§6 clause (b)).** The seven declared
fields are emitted under their `generationConfig` wire names, each
**managed while the mapping produces it**; because undeclared extras are
also placed under `generationConfig` (above), the colliding extras key
is the **camelCase** wire name there (`stopSequences`, `temperature`,
`topP`, `maxOutputTokens`, `seed`, `frequencyPenalty`,
`presencePenalty`). **`stopSequences`** (the realization of
`stop_sequences`) is **list-shaped / additive**: while set, an extras
`stopSequences` **merges** with the declared value(s) (declared first,
de-duplicated first-occurrence-wins); Gemini's `stopSequences` is
array-only, so there is no scalar-string coercion, and a merged list
exceeding the model's stop-sequence cap is **not** clamped
client-side — the over-cap request is sent and Gemini's rejection
surfaces `provider_invalid_request` (fail-loud). The six scalar
sampling fields (`temperature`, `topP`, `maxOutputTokens`, `seed`,
`frequencyPenalty`, `presencePenalty`) are **non-additive**: a matching
extras value of the same wire name is a redundant no-op, a
**conflicting** one is **rejected pre-send** `provider_invalid_request`.
While the mapping emits no key for a declared field, as when the field
is **absent**, an extras key of that name rides untouched. The mapping
realizes no wire field for `prompt_cache`, so it manages none for it,
and it realizes **no**
wire `stream` field: unlike Anthropic, Gemini selects streaming by a
distinct **endpoint** (`streamGenerateContent`, §8.3.6), not a
request-body flag, so `stream` is not a Gemini body field. An extras `stream` is therefore a
stray body key Gemini ignores; it rides the untouched
pass-through harmlessly (there is no body `stream` for it to
flip).

**Wire-byte stability** (per §8 framing). The §8.3 mapping implementation applies the intra-impl
wire-byte stability rule to its outputs. Specifically: Gemini's `system_instruction.parts` is built
from the spec system message and preserves source-order parts; `function_declarations[].parameters`
canonicalizes with sorted JSON object keys; `functionCall.args` (a structured-arguments mapping per
§8.3.1.2) serializes with sorted keys; `functionResponse.response` and inline data parts (per
§8.3.1.1) serialize with sorted keys. Undeclared `RuntimeConfig` extras nested under
`generationConfig` (per the preceding paragraph) emit with sorted keys at every nesting level.

##### 8.3.1.1 Parts wire mapping

This sub-subsection covers two wire-encoding paths, mirroring
§8.2.1.1:

- Spec **content blocks** (per §3.1) appearing in message
  `content` map to Gemini `Part` entries per the table below.
- Spec **ToolCall** records in the assistant message's
  `tool_calls` field are extracted and serialized as Gemini
  `functionCall` parts; reverse on receive.

| Spec source | Gemini `Part` entry |
|---|---|
| `TextBlock { text }` | `{ "text": <text> }` |
| `ImageBlock` with `source: inline { base64_data }` + `media_type` | `{ "inlineData": { "mimeType": <media_type>, "data": <base64_data> } }`. The `detail` hint, when set, is dropped — Gemini does not honor it. |
| `ImageBlock` with `source: url { url }` | `{ "fileData": { "mimeType": <inferred>, "fileUri": <url> } }`. Gemini references external media via `fileData.fileUri`; the `detail` hint is dropped. (Note: Gemini's `fileUri` typically expects a Gemini Files API URI or a supported storage URI; arbitrary `http(s)` image URLs may be rejected by the provider — surfaced as `provider_unsupported_content_block` per §8.3.3.) |
| `ToolCall { id, name, arguments, signature? }` from assistant `tool_calls` field | `{ "functionCall": { "name": <name>, "id": <id>, "args": <arguments> }, "thoughtSignature": <signature> }`. The `id` round-trips Gemini's per-call identifier. `args` is the deserialized mapping (Gemini accepts an object directly). When the spec `ToolCall` carries an opaque `signature` (a Gemini `thoughtSignature` captured on receive), it is reattached to this part on send. |
| `ThinkingBlock { text }` | A `Part` flagged `{ "text": <text>, "thought": true }`. Gemini's thought summary is a text part with `thought: true` and usually carries no `thoughtSignature` of its own, so for Gemini-origin reasoning the signature usually rides on the sibling `functionCall` / text part (captured to `ToolCall.signature` / `TextBlock.signature` per §8.3.2), not on the summary. |
| `TextBlock { text, signature }` (assistant, signature present) | `{ "text": <text>, "thoughtSignature": <signature> }`. A text part carrying a captured Gemini thought signature. `text` MAY be empty (§3.1.1). |
| `ThinkingBlock { text, signature }` (assistant, signature present) | `{ "text": <text>, "thought": true, "thoughtSignature": <signature> }`. A thought part that carried its own signature (§8.3.2). `text` MAY be empty (§3.1.4). |

`thoughtSignature` is emitted on a part only when the corresponding
spec block carries a non-empty `signature`. When the block has no
signature (the common case), the key MUST be omitted entirely — not
set to `null` — so the wire request matches Gemini's contract.

Empty content blocks are rejected at pre-send validation per §3 /
`provider_invalid_request`, apart from an empty text or thinking block that
carries a signature (§3.1.1, §3.1.4), which is sent with its signature.

##### 8.3.1.2 `tool` role bidirectional translation

As with §8.2.1.2, spec `tool` messages have no Gemini role.

**Spec → Gemini (on send):** each consecutive run of spec `tool`
messages collapses into a single Gemini `user`-role `Content`
whose `parts` are `functionResponse` entries — one per spec `tool`
message, preserving order:

```json
{
  "role": "user",
  "parts": [
    { "functionResponse": { "name": <name>, "id": <tool_call_id>, "response": <wrapped content> } }
    /* one per consecutive spec tool message */
  ]
}
```

The `name` is the tool name from the matching `functionCall`; the
`id` is the spec `tool_call_id` (matching the `functionCall.id`);
the `response` wraps the spec `tool` message's content. Gemini
expects a structured object under `response`, and §3 tool content is
a string, so the mapping always wraps it as `{"result": <content>}`
(it does not attempt to JSON-parse the string).

**Gemini → Spec (on receive):** each `functionResponse` part in a
user-role `Content` maps back to one spec `tool` message with
`tool_call_id` from the part's `id` and content from `response`.

The translation is lossless and bidirectional.

#### 8.3.2 Response mapping

A successful Gemini response maps onto a §6 `Response`:

- `message` — built from `candidates[0].content` (role `model` →
  spec `assistant`). Each `parts` entry maps back to its spec form
  per §8.3.1.1: `text` parts → `TextBlock` (or `ThinkingBlock`
  when flagged `thought: true`); `functionCall` parts → `ToolCall`
  entries. Block order is preserved. A text part with empty text and
  no `thoughtSignature` MUST be left out of the message and kept in `raw`:
  it carries nothing, and as a `TextBlock` it would be invalid
  (§3.1.1). A part of a type this mapping does not model (any type
  §8.3.1.1 does not map) is left out of `message.content` and
  `message.tool_calls`; it stays in `raw`, verbatim, and is not an
  error. A response with no content and no tool calls left, such as
  a candidate with no parts, has the empty string as its content,
  which §3 allows
  only for a `"content_filter"`, `"length"` or `"error"` finish
  reason; for any other it raises `provider_invalid_response` (§7).
- **Blocked prompt.** When Gemini blocks the prompt itself, it
  returns a successful response with `promptFeedback.blockReason`
  set and no candidates. The mapping returns a `Response` whose
  `message.content` is the empty string, with no tool calls, and
  whose `finish_reason` is `"content_filter"`. `usage` follows the
  usage rule below, so `prompt_tokens` and `total_tokens` come from
  `usageMetadata` and `completion_tokens` is `null` when
  `candidatesTokenCount` is absent. `raw` keeps the response
  verbatim, `promptFeedback` included, so the block reason stays
  visible.
- **Thought-signature capture.** When a `parts` entry carries a
  `thoughtSignature`, the §8.3 mapping captures it onto the
  corresponding spec block's opaque `signature` field:
  `functionCall` part → `ToolCall.signature`; text part →
  `TextBlock.signature`; a `thought: true` summary part's own
  text → `ThinkingBlock.text` (Gemini's summary part usually does
  not itself carry the signature). A `thought: true` part that does
  carry a `thoughtSignature` maps to a `ThinkingBlock` with that
  signature, which §8.3.1.1 sends back as a signed thought part, so
  the signature stays on the part it arrived on. The mapping MUST
  preserve every `thoughtSignature` it receives so that, on the next
  `complete()` call passing the assistant message back, the
  signatures reattach to their parts in original position (per
  Gemini's "return all parts with signatures intact" rule). OA-level
  code never reads these signatures; they are opaque round-trip
  state.
- `tool_calls` — extracted from `functionCall` parts (mirrors
  §8.2.2's dual surfacing on `Response.message.tool_calls`).
- `finish_reason` — derived from `candidates[0].finishReason`:

  | Gemini `finishReason` | Spec `finish_reason` |
  |---|---|
  | `STOP` | `"stop"` |
  | `MAX_TOKENS` | `"length"` |
  | `SAFETY` / `RECITATION` / `BLOCKLIST` / `PROHIBITED_CONTENT` / `SPII` | `"content_filter"` |
  | `MALFORMED_FUNCTION_CALL` / `UNEXPECTED_TOOL_CALL` / `LANGUAGE` / `OTHER` | `"error"` |
  | (a `functionCall` part is present) | `"tool_calls"` |
  | (any other / unknown value) | `"error"` |

  Note: Gemini does not use a dedicated tool-call finish reason in
  all versions — when the response contains a `functionCall` part,
  the mapping reports `"tool_calls"` regardless of the raw
  `finishReason`. The table above covers the documented Gemini
  `finishReason` enum; image-generation-only variants (`IMAGE_SAFETY`,
  `IMAGE_PROHIBITED_CONTENT`, `IMAGE_RECITATION`, `IMAGE_OTHER`,
  `NO_IMAGE`) are out of scope for this text/tool mapping and fall to
  the `"error"` fallback, as does any value not listed. The raw value
  is preserved in `Response.raw`.

- `usage` — built from `usageMetadata`:
  `usage.prompt_tokens` ← `promptTokenCount`,
  `usage.completion_tokens` ← `candidatesTokenCount`,
  `usage.total_tokens` ← `totalTokenCount`. The §6 cache fields map
  from Gemini's `usageMetadata`:
  `usage.cached_tokens` ← `cachedContentTokenCount` when present
  (Gemini 2.5+ surfaces this for implicit cache hits and for
  explicit-cache reads alike); `usage.cache_creation_tokens` and
  `usage.cache_creation_long_ttl_tokens` are left absent because
  Gemini's `usageMetadata` reports no cache-write count. Other
  Gemini-specific subfields (`toolUsePromptTokenCount`,
  `thoughtsTokenCount`, the `*TokensDetails` modality breakdowns)
  surface in `Response.raw.usageMetadata` unchanged and are NOT
  promoted to the spec `usage` record.
- `raw` — the parsed JSON response body, verbatim. Gemini-specific
  fields (`promptFeedback`, `safetyRatings`, `modelVersion`,
  `responseId`) surface here unchanged.

#### 8.3.3 Error mapping

Gemini returns errors with an HTTP status and a body
`{"error": {"code": <int>, "message": <string>, "status": <string>}}`.

| Gemini condition | Spec category |
|---|---|
| HTTP 400 `INVALID_ARGUMENT` (malformed request) | `provider_invalid_request` |
| HTTP 400 / 403 indicating the model rejected a content part (unsupported media type, unsupported `fileUri` scheme) | `provider_unsupported_content_block` |
| HTTP 401 / 403 `PERMISSION_DENIED` / `UNAUTHENTICATED` | `provider_authentication` |
| HTTP 404 `NOT_FOUND` (model not found) | `provider_invalid_model` |
| HTTP 429 `RESOURCE_EXHAUSTED` | `provider_rate_limit` |
| HTTP 500 `INTERNAL` | `provider_unavailable` |
| HTTP 503 `UNAVAILABLE` | `provider_unavailable` |
| HTTP 504 `DEADLINE_EXCEEDED` | `provider_unavailable` |
| Successful HTTP response that fails to parse into §6 shape | `provider_invalid_response` |

Gemini's `error.status` string surfaces in `Response.raw` for
finer-grained handling.

**Precedence.** A 400 or 403 error that matches the content-part
row maps to `provider_unsupported_content_block`, whatever its
status. Otherwise a row whose code and status both match decides.
Otherwise the code decides, with 400 as `provider_invalid_request`
and 403 as `provider_authentication`. A row matching only the
status decides when the code is not listed. When neither is listed,
the error maps to `provider_unavailable`. So
`{code: 400, status: "FAILED_PRECONDITION"}` maps to
`provider_invalid_request`. An `error` object inside a stream maps
the same way (§8.3.6).

#### 8.3.4 Concurrency

Matches §8.1.4. Gemini's hosted API supports concurrent requests;
implementations MUST NOT add a serialization layer. Client-side
rate-limit needs use the pipeline-utilities rate limiter or
middleware.

#### 8.3.5 Structured output

Gemini natively supports schema-constrained decoding. When
`complete()` is called with a `response_schema`, the §8.3 mapping
sets:

```json
{
  "generationConfig": {
    "responseMimeType": "application/json",
    "responseJsonSchema": <response_schema>
  }
}
```

Gemini exposes two schema fields: `responseSchema` (an OpenAPI 3.0
Schema subset) and `responseJsonSchema` (a full JSON Schema). Because
the §6 `response_schema` is a full JSON Schema, the §8.3 mapping
targets `responseJsonSchema`, so the schema round-trips faithfully —
`responseSchema` would silently drop JSON Schema constructs outside
the OpenAPI subset. The `response_schema` passes through under
`responseJsonSchema` unchanged. The response's text content is a JSON
string; the §8.3 mapping parses it into `Response.parsed` and validates
against `response_schema` per §6. On validation failure, raise
`structured_output_invalid` per §7. Gemini's constrained decoding produces
well-formed JSON, but Gemini documents support for a subset of JSON Schema,
so content can fail validation on a call that finished normally. The
behavioral contract otherwise matches §8.1.5's native path with
`strict: true`, and a call on it reports the `"native"` path (graph-engine
§6 `structured_output_path`).

When `complete()` is called without `response_schema`, the request
MUST NOT include `responseMimeType` / `responseJsonSchema`; the
free-form wire shape is preserved.

This is the native path: Gemini, like OpenAI (§8.1.5) and Anthropic
(§8.2.5), provides native schema-constrained decoding. The
prompt-augmentation fallback (§8.3.5.1) applies only to models
lacking native support, mirroring how §8.2.5.1 handles older
Anthropic models.

##### 8.3.5.1 Fallback for older models

Gemini model versions predating native JSON-Schema-constrained
decoding fall back to prompt-augmentation per §8.1.5.1's pattern
(append a schema directive to `systemInstruction` or the message
list, parse the text response, validate, raise
`structured_output_invalid` on failure). A cache breakpoint marker
does not change the request this fallback sends: §8.3 sends nothing
for a marker, and the placement rule §8.1.5.1 adds for a marked
system message is §8.1's own. Implementations MUST
document which path a given call uses. The path a call took is reported
on the typed LLM event as `structured_output_path` (graph-engine §6), so a
caller or observer can inspect it per call.

#### 8.3.6 Streaming

When `complete()` is called with `stream` set (§5), the Gemini mapping sends the same request body to
`POST /v1beta/models/{model}:streamGenerateContent?alt=sse` in place of `:generateContent`, and consumes the
server-sent event stream. Each `data:` line is a JSON `GenerateContentResponse` carrying the parts produced
since the previous one.

**Assembly.** The mapping merges the chunks into one `GenerateContentResponse` and maps it to the §6
`Response` by §8.3.2, unchanged:

- The `parts` of `candidates[0].content` across all chunks are concatenated in arrival order.
- Adjacent text parts join into one part when both have the same `thought` value and neither carries a
  `thoughtSignature`, since a stream splits one atomic text part across chunks. An absent `thought` is
  `false`. A part of any other type between two text parts separates them.
- A part that carries a `thoughtSignature` is never joined with another part, which Google's guidance
  forbids, and keeps its signature. One with empty text, which Gemini sends to deliver a signature when the
  response has no function call, becomes an empty signed `TextBlock` (§3.1.1), or an empty signed
  `ThinkingBlock` if it is a thought part (§8.3.2). §8.3.2's signature capture then applies as it does
  atomically.
- An empty text part without a signature that is left after joining is dropped by §8.3.2's rule.
- A part of a type the mapping does not model is kept in arrival order and left out of the message by
  §8.3.2's rule, staying in `raw`.
- Each `functionCall` part is one complete call. On the Gemini API a call is never split across chunks:
  partial-argument streaming (`partialArgs` and `willContinue`, enabled by `streamFunctionCallArguments`) is a
  Vertex AI feature the Gemini API does not support.
- `finishReason` is the last value any chunk carried for `candidates[0]`.
- `usageMetadata` is the last one any chunk carried, taken whole. Gemini sends counts already accumulated with
  each chunk, so the mapping MUST NOT sum them across chunks and MUST NOT combine counters from different
  chunks: the last `usageMetadata` holds the totals, even where one of its counts is lower than an earlier
  chunk's. It is this mapping's terminal usage (§6 *Streaming assembly*).
- Every other field, top-level (`modelVersion`, `responseId`, `promptFeedback`) or on `candidates[0]`
  (`safetyRatings`, `citationMetadata`, `content.role`, `index`, `avgLogprobs` and any other), takes the last
  value any chunk carried.

`raw` is the merged response, and the rules above define all of it.

**Token events.** Each text part is emitted as it arrives, except an empty one (§6 *Streaming assembly*): a
part with `thought: true` as `LlmTokenEvent(delta_kind: "reasoning")`, any other text part as
`LlmTokenEvent(delta_kind: "content")`. A `functionCall` part, and a part of an unmodeled type, emit none.

**Blocked prompt.** A chunk that carries `promptFeedback.blockReason` and no candidates emits no token
events. When the merged response has a `promptFeedback.blockReason` and no candidates, it maps by §8.3.2's
blocked-prompt rule.

**Errors.** An HTTP error before the stream starts maps by §8.3.3. A chunk that carries a top-level `error`
object, inside a stream that began with HTTP 200, maps by §8.3.3 on its `code` and `status`, as the HTTP
response with that error would, and ends the call, even when chunks follow it. A stream that ends with no chunk
carrying either a `finishReason` or a `promptFeedback.blockReason`, for a dropped connection or a client
timeout, is a connection error, `provider_unavailable`. Either way the call raises, and the token events
already emitted stand, followed by the terminal `LlmFailedEvent` (graph-engine §6).

**Structured output.** §8.3.5's paths apply to the merged response, and `parsed` is validated at the end,
per §6.

The `?alt=sse` endpoint, whole function calls on the Gemini API, cumulative `usageMetadata` and the
signature rules (no joining of signed parts; a signature delivered on an empty text part) are verified
against Google's SDKs and thinking documentation (tracked in `docs/compatibility.md`).

## 9. Determinism

LLM completions are not deterministic by default. Even with `temperature: 0` and a fixed `seed`,
identical inputs MAY produce different outputs across calls or across deployments of the same
provider (different model weight versions, different infrastructure, different sampling
implementations).

The spec therefore makes no determinism guarantees for `complete()`. The conformance suite uses
**mock providers** that return canned responses; live-provider tests are out of scope.

For `ready()`: implementations MUST return successfully when the provider is reachable and the
model exists, and raise the appropriate §7 category otherwise. This is testable deterministically
against a mock or stub HTTP server.

## 10. Out of scope

Not covered by this specification; deferred to follow-on capabilities or proposals:

- **Node-body direct stream consumption** — streaming is observer-only in this version (token events
  via the observer union, §5); a node body consuming the stream directly (an async-iterator return for
  incremental parsing / early-stop) is deferred, additive if a consumer surfaces.
- **Tool-call-delta token events** — `LlmTokenEvent` carries `content` and `reasoning` deltas (§5);
  tool-call argument deltas are reassembled into the atomic `Response` but NOT emitted as token events.
  A `delta_kind: "tool_call"` variant is additive if a consumer needs live tool-argument streaming.
- **Streaming for non-completion provider operations** — embedding / rerank streaming is a separate
  concern; not in this version.
- **Multi-modal audio and video** — audio and video inputs and outputs. Image inputs are
  covered by §3.1 (per proposal 0015). Audio and video each warrant their own proposal —
  formats, codecs, inline-vs-URL semantics, and provider wire mappings differ enough that
  one proposal per modality is the right scope.
- **Image outputs** — assistant-message-borne images (e.g., DALL-E-style image generation).
  v1 image support is user-input-only; assistant-output image content would need a separate
  proposal and is not common in tool-using agent workloads.
- **Token counting before the call** — tokenizer access for budget-aware prompt assembly.
- **Provider-native wire formats** — Anthropic Messages, Google Vertex, AWS Bedrock. Each adds a new
  §8-style mapping section to this spec via a follow-on proposal.
- **Agent loop** — tool-call-then-respond loops live in graph-engine nodes or a future agent-runner
  capability.
- **Retry and rate-limit policy** — pipeline-utilities concern.
- **Prompt template rendering** — prompt-management capability (charter §4.5).
- **Embeddings** — separate API surface; separate capability if/when needed.
- **Other prompt-caching surfaces**: Gemini's explicit cache (`cachedContents`), a resource created and
  deleted outside `complete()`; OpenAI's Responses API and its `prompt_cache_options.prewarm`; Anthropic on
  Amazon Bedrock, which rejects the top-level `cache_control`; a portable form of OpenAI's
  `prompt_cache_key`, which rides as an extras key; and cache markers in prompt management, such as a
  template marking its own breakpoints.

## History

- created by [proposal 0006](../../proposals/0006-llm-provider-core.md)
- §3 Message shape extended (user content MAY be a sequence of content blocks); §3.1 Content blocks added (text and image blocks; image input only on user messages); §7 gained `provider_unsupported_content_block` error category; §8.1 user-row updated and §8.1.1 content-block wire mapping added; §10 multi-modal entry split (image input now covered; audio/video and image outputs remain deferred) by [proposal 0015](../../proposals/0015-llm-provider-multimodal-images.md)
- §5 `complete()` extended with optional `response_schema` parameter; §6 Response gained `parsed` field; §7 gained `structured_output_invalid` error category (non-transient by default); §8.5 structured output wire mapping added (with §8.5.1 prompt-augmentation fallback and §8.5.2 response mapping); §10 structured output deferral removed by [proposal 0016](../../proposals/0016-llm-provider-structured-output.md)
- §8 renamed from "OpenAI-compatible wire format" to "Wire-format mappings" and reorganized as a catalog of provider mappings; existing OpenAI-compatible body nested under new §8.1 "OpenAI-compatible mapping" (subsections §8.1 through §8.5 → §8.1.1 through §8.1.5); §8 framing paragraph added establishing the default placement rule (in-spec for any mapping with multi-language ambition; out-of-tree allowed only for single-language / opt-out / experimental cases) by [proposal 0019](../../proposals/0019-llm-provider-multi-provider-extension.md)
- §5 `complete()` extended with optional `tool_choice` parameter (four modes: `"auto"` / `"required"` / `"none"` / `{type: "tool", name: X}`) with pre-send validation routing through `provider_invalid_request`; §7 clarified to enumerate the three new validation failure modes; §8.1.1 gained a `tool_choice` mapping row by [proposal 0025](../../proposals/0025-llm-provider-tool-choice.md)
- §8 framing gained a *Per-mapping subsection structure* paragraph recommending the canonical §8.X template (Request mapping / Response mapping / Error mapping / Concurrency / Structured output) with allowance for sub-subsections, provider-specific top-level additions, and SHOULD-level divergence-explanation requirement; resolves 0019's open-question #2 by [proposal 0026](../../proposals/0026-llm-provider-wire-format-mapping-template.md)
- §6 `RuntimeConfig` extended with three new declared fields (`frequency_penalty`, `presence_penalty`, `stop_sequences`) matching the cross-vendor OpenTelemetry GenAI semconv naming; existing "MAY accept additional provider-specific fields" line replaced with an explicit extras-pass-through contract (undeclared fields MUST reach the wire untouched) and a null-skip contract (declared fields with `null` MUST be omitted from the wire body); §8.1 OpenAI-compatible mapping extended to cover the three new declared-field mappings (with `stop_sequences` → OpenAI body `stop` rename) and formally specify undeclared-field placement at the OpenAI request-body root by [proposal 0032](../../proposals/0032-llm-provider-runtime-config-refinements.md)
- §8.2 Anthropic Messages wire-format mapping added (sibling to §8.1) with §8.2.1 request mapping / §8.2.1.1 content-block mapping (including spec `ThinkingBlock` round-trip and §3 opaque `signature` field) / §8.2.1.2 tool-result content blocks / §8.2.2 response mapping / §8.2.3 error mapping; §3 Message gained opaque `signature` fields on `TextBlock` / `ThinkingBlock` / `ToolCall` for round-trip preservation of provider-side reasoning signatures by [proposal 0037](../../proposals/0037-llm-provider-anthropic-messages-mapping.md)
- §8.3 Google Gemini wire-format mapping added (sibling to §8.1 / §8.2) with §8.3.1 request mapping / §8.3.1.1 parts wire mapping (including thought-summary capture into `ThinkingBlock.text` and `thoughtSignature` round-trip into the §3 opaque `signature` field) / §8.3.1.2 `tool` role bidirectional translation / §8.3.2 response mapping / §8.3.3 error mapping; undeclared `RuntimeConfig` fields nest under Gemini's `generationConfig` (not the request root) to match Gemini's parameter location by [proposal 0038](../../proposals/0038-llm-provider-google-gemini-mapping.md)
- §6 `Response.usage` extended with two optional fields (`cached_tokens?` for prefix-cache hit input tokens, `cache_creation_tokens?` for input tokens written to the cache during the call); §8 framing gained an *Intra-impl wire-byte stability* paragraph (canonical sorted-key serialization of JSON-schema, content-block, and RuntimeConfig-extras payloads — within a single implementation; cross-impl byte equality is non-normative); per-mapping *Wire-byte stability* sub-paragraphs added to §8.1.1 / §8.2.1 / §8.3.1 anchoring the rule to that mapping's payloads; §8.1.2 gained cache-stat source rows (`usage.cached_tokens` ← `usage.prompt_tokens_details.cached_tokens` with the OpenAI Responses API alternate path and a vLLM dual-flag caveat; `cache_creation_tokens` left absent for OpenAI); §8.2.2 gained the Anthropic-implicit-not-supported caveat (Anthropic implicit-cache fields left absent because Anthropic only supports explicit `cache_control`-driven caching, out of scope for §6's implicit-cache surface); §8.3.2 maps `usage.cached_tokens` ← Gemini's `usageMetadata.cachedContentTokenCount` (Gemini 2.5+ implicit caching) by [proposal 0047](../../proposals/0047-implicit-prefix-cache-wire-stability.md)
- §5 `complete()` signature extended with an optional `retry` parameter accepting an instance of pipeline-utilities §6.1's retry middleware configuration record (or `null` / absent default preserving the v0.4.0 no-retry behavior); the "does NOT retry" operation-semantics bullet amended to note retry policy lives at the per-node layer (pipeline-utilities §6.1) OR the per-call layer (this parameter per §7.1); new §7.1 *Call-level retry* sub-section defining the in-call retry loop semantics (transient classification reuses §6.1's default categories, backoff reuses §6.1's exponential-with-jitter default, cancellation propagation rule preserved, per-attempt span emission produces N spans for N attempts), reuses the §6.1 framework-agnostic four-field configuration record (cross-spec reference direction is the inverse of §6.1's existing dependency on §7 transient categories; bidirectional acceptable because the shared record is framework-agnostic), plus a *Two-level retry lane separation* table comparing per-call vs per-node layers and a *Common mistakes* list (multiplicative budget pitfall `3 × 5 × 3 = 45` worst-case, inline try/except defeating per-attempt attribution, classifier widening to mask real errors) by [proposal 0050](../../proposals/0050-retry-and-degradation-primitives.md)
- §5 `complete()` gained an optional `stream` flag (default off; return type unchanged — still `Response`), a *Streaming* rule (consume the wire incrementally + emit per-chunk `LlmTokenEvent`s; observably identical to the atomic path when no observer is attached), and a *Provider streaming support* rule (a mapping without streaming rejects `stream`-set calls with `provider_invalid_request`); §6 gained a *Streaming assembly* contract (content concatenation, reasoning-block assembly, tool-call-delta reassembly, terminal usage / finish_reason, structural identity with the atomic path); §8.1 gained §8.1.6 *Streaming* (OpenAI-compatible SSE: `stream_options.include_usage`, `[DONE]`, content / tool-call deltas, and the OpenAI-compatible reasoning-delta extension recognizing both `reasoning_content` and `reasoning`); §10 *Out of scope* lifted the blanket streaming deferral, replaced by narrower deferrals (node-body iterator consumption, tool-call-delta token events, Anthropic / Gemini streaming wire, non-completion streaming) by [proposal 0062](../../proposals/0062-llm-completion-streaming.md)
- §5 `complete()`'s `retry` parameter extended to also accept an llm-provider retry-config (a superset of the pipeline-utilities §6.1 four-field record adding two optional fields); new §7.1 *Adaptive extensions (opt-in)* defining `per_attempt_override` — a declarative retry override schedule (attempt 0 uses the base `config`; the *i*-th override applies to retry *i*; a general `RuntimeConfig` partial merged onto base; last entry carries forward) — and `reask` — a caller-supplied corrective-message builder that makes `structured_output_invalid` retryable-for-this-call and, on each such failure, appends the model's raw output as an `assistant` message plus the builder's returned content as a `user` message to a working transcript that accumulates across reask retries (keeping the sequence role-alternating; the builder receives 0082's `output_content` + `error_message`; the implementation authors no prompt of its own, per charter §3.1 principle 7 *No built-in prompts*; reask reuses the `max_attempts` budget); the §7.1 per-attempt span gains an `openarmature.llm.retry_reason` (`transient` | `reask`) attribute on retry attempts; the *Common mistakes* classifier-widening bullet points `structured_output_invalid` at `reask` by [proposal 0095](../../proposals/0095-adaptive-call-level-retry.md)
- §7 gains **Malformed usage counter** — a `Response.usage` counter that is present on the wire but malformed (a non-integer, a negative, a boolean) is treated as **not reported**, the per-field `null` §6 already permits: that counter is `null` and the others stand (§6's "the first three MUST be `null` together" is conditioned on *no* usage being reported, which a partially-malformed record does not satisfy). It MUST NOT raise `provider_invalid_response` (or any category) because of the counter — a genuine §6-shape parse failure still raises — and MUST NOT be fabricated, coerced, clamped, or repaired; the verbatim value stays on `Response.raw`. A **derived** `total_tokens` (§8.2) whose addend is not reported is itself `null`, never the surviving addend. §6's streaming `raw` assembly MUST preserve the terminal chunk's usage verbatim. This is a **reversal**: composing §6's "non-negative integer or `null`" counter type with §7's "cannot be parsed into the §6 shape" reservation, a strict implementation today raises on `"abc"`; from this version it MUST NOT. Reconciled across the surfaces a null counter renders through (graph-engine §6 `LlmCompletionEvent.usage` mirrors the response; observability §5.5.3 / §11.2 / §5.5.15 / §8.4.3 omit rather than emit / sum / compare / divide over a not-reported counter) by [proposal 0101](../../proposals/0101-malformed-usage-counter-llm-observability.md)
- §6 *Extras pass-through* gains a **Managed-field collision** clause (inherited by retrieval-provider §10): a bounded carve-out to untouched pass-through when an undeclared extras key names a wire field the mapping **manages** (sets for its own correctness / response consumer / a mapping-level contract; each §8.x mapping MUST enumerate its managed keys). An additive / list-shaped managed field **merges** the caller's value(s) with the mapping's (deterministic order, mapping-first, de-duplicated); a **non-additive** managed field, a scalar mode-switch **or an object the mapping constructs wholesale**, whose value is mutually exclusive with the caller's, takes a matching extras value as a redundant no-op and **rejects a conflicting one pre-send** `provider_invalid_request`, never silently dropping or overriding. A field the mapping produces only **conditionally** is managed only while it is producing it. Every unmanaged undeclared key keeps untouched pass-through. Generalizes 0099's mapping-local `embedding_types` exception. The OpenAI mapping (§8.1) enumerates its managed keys: the **structural** wire-root fields `model` / `messages` / `tools` / `tool_choice` (set for the mapping's own correctness: an override would silently replace the caller's conversation / tool set / bound model), and two **conditionally-managed non-additive** object fields, §8.1.5 `response_format` (managed while the mapping is producing it, i.e. the native structured-output path; unmanaged on a free-form call or the §8.1.5.1 fallback) and §8.1.6 `stream_options` (managed while streaming), each a *reject*-arm key. The `stop` / `stream` wire fields (realizations of the declared `stop_sequences` / `complete(stream: …)`) and §8.2 `task` / §8.3 `encoding_format` are the *declared-field-vs-extras* residual, deferred to a follow-on by [proposal 0105](../../proposals/0105-extras-managed-field-collision-rule.md)
- §6 *Managed-field collision* extended: a wire field is managed not only when the mapping sets it for its own correctness (0105) but also when it is the **wire realization of a declared OA field**, and only **while producing it** (a field whose value is always determined — `stream` — is always managed). This is **general** over every declared field a mapping puts on the wire, resolving the *declared-field-vs-extras* residual 0105 deferred. §8.1 OpenAI enumerates the realizations: the scalar sampling fields (`temperature` / `top_p` / `max_tokens` / `seed` / `frequency_penalty` / `presence_penalty`, non-additive — matching no-op, conflicting reject pre-send) and the **`stop`** wire key (realizing `stop_sequences`, list-shaped — an extras `stop` merges, a scalar-string coerced to a one-element list, an over-cap merged list sent fail-loud); §8.1.6 makes **`stream`** an always-managed non-additive field. §8.2 Anthropic (`stop_sequences` merge, the `temperature` / `top_p` / `max_tokens` scalars — `seed` and the penalties are Anthropic-unsupported and pre-send reject; and, since §8.2 is atomic-only, an extras `stream` selecting streaming is rejected rather than smuggled onto the wire) and §8.3 Gemini (`stopSequences` merge, the six scalar `generationConfig` fields; no body `stream` — Gemini streams by endpoint, so an extras `stream` is a benign stray key) enumerate theirs. When a declared field is absent the wire key is unmanaged and an extras key rides untouched (the escape hatch) by [proposal 0108](../../proposals/0108-declared-field-vs-extras-collision.md)
- §7.1 *reask* — the **assistant-prefill continuation** branch is removed. The clause that continued a trailing `assistant` message (a caller prefill) rather than appending a new one is deleted, along with its only fixture (067). §3 already requires the last message before the call to be `user` or `tool` (a MUST, validated pre-send), so the reask working transcript never ends in `assistant` and the branch was unreachable — a reask retry now always appends the model's output as a fresh `assistant` message, which never produces the consecutive-`assistant` sequence §8.2 forbids. Non-behavioral (dead-branch removal): fixture 067 was unsatisfiable against a §3-conforming implementation, and reachable reask behavior stays covered by fixtures 062–066. First-class caller prefill remains unsupported, deferred to a dedicated future proposal by [proposal 0110](../../proposals/0110-remove-reask-assistant-prefill-continuation.md)
- §6 *Managed-field collision* — the **merge arm** gains a rule for a **malformed** caller value (the arm previously defined only the well-formed case): an extras value that is not the field's expected list shape, or a list with any element not of the expected element type/shape, is treated as **absent** — the mapping sends only the value(s) it would send with no such extra (all-or-nothing, the well-formed elements of a partially-malformed list are not salvaged), and MUST NOT raise or emit a diagnostic. Malformation is judged structurally (the mapping does not semantically validate element values against a provider vocabulary), and this is the request-side counterpart of §7's malformed-ancillary-is-not-reported rule. The **reject** arm is unaffected — a malformed value is already unequal to the managed value under the deep-equality test, so it is a rejected conflict. New fixture 081 (malformed extras `stop` → the declared value only); the retrieval `embedding_types` instance is retrieval fixture 053 by [proposal 0113](../../proposals/0113-malformed-merge-managed-extras.md)
- §6 *Extras pass-through* gained an **Extras container** paragraph settling the shape of the extras surface: undeclared fields are carried in a container on the config record **distinct from and addressable separately from** the declared fields, so a caller MAY set a declared field and an extras key of the same name in one call, and a key in that container is undeclared by virtue of being there. The container's ergonomics stay implementation-defined; its **name is normative as `extras`**, on the observability §5.5.4 precedent for flag names. §6's existing "preserved on the config record" wording, which admitted a flat reading in which undeclared fields sit alongside declared ones, is amended rather than merely supplemented, and the four other sites stating that reading (§6's own example, the `null`-forwarding sentence, §8.1's request-body-root placement, and §8.3's Gemini `toolConfig` note) are reconciled to the container model by [proposal 0122](../../proposals/0122-declared-field-collision-reachability.md)
- §7 `structured_output_invalid`: the exposure sentence is rewritten, and **What `error_message` describes** is added. `error_message` MUST describe every violation the content commits, each with its location as a JSON Pointer in RFC 6901's URI fragment form (`#`, `#/site/lat`) and the constraint that failed, and for a `type` violation the expected type. The definition says where a violation is located (a missing required property at the pointer it would occupy, an unexpected property at its own location), filters `anyOf` / `oneOf` members by their own `type`, applies every `allOf` member, makes a composite whose own constraint fails (a `oneOf` over-match, a satisfied `not`, a `contains` with too few or too many matches) one violation at the keyword, and makes content that is not well-formed JSON a single violation with no location. §7.1's per-attempt span paragraph states that each attempt's span, and the call's typed event, describe the request actually sent. §8.1.2 and §8.1.6 map an OpenAI refusal, atomic or streamed, to `finish_reason` `"content_filter"` with the refusal text as the message's content, matching the Anthropic mapping; a streamed refusal's `delta.refusal` pieces are content deltas, each emitted as a content token event whether or not tool-call deltas arrive, and §8.1.5.2 notes that content. §5 now says a `response_schema` call requests and validates conforming output, with decoding constrained only on some paths, and that a `response_schema` without `$schema` is interpreted as JSON Schema draft 2020-12; §7 defines `output_content` as the mapped message content, and §8.2.5's strict-tool-use note carries the same inherent exceptions as its JSON output. §8.1.5 narrows "identical regardless of `strict`" to validation, reporting `strict: true` as the `"native"` path and `strict: false` or no `strict` as `"native_unenforced"`. §8.2.5 corrects what Anthropic's constrained decoding guarantees (well-formed JSON with the schema's field types and required properties, but not the capitalization of string `enum` / `const` values) and adds that capitalization case as a third inherent non-conformance case. §8.3.5 states that Gemini produces well-formed JSON but supports a subset of JSON Schema. §8.1.5.1, §8.2.5.1 and §8.3.5.1 report the path a call took on the typed event, and §8.1.5.1 points at observability §5.5.7's `schema_not_honored` diagnostic, which is not a detection arm and MUST NOT by itself trigger the fallback by [proposal 0126](../../proposals/0126-structured-output-failure-completeness.md)
- §7.1's guidance against inline retry and §8.1.1's note on the extras pass-through use plain words in place of Python's `try/except` and keyword-argument syntax. No behavior change; spec v0.120.1 (clarification, no proposal)
- §5 to §10 use language-neutral notation. Python's `None`, `True` and `False` become `null`, `true` and `false`, and keyword arguments are written `name: value`. §5's `complete()` signature marks optional parameters with `?`, its parameter list states the `null` default of `tools` and `config`, and "keyword-only" becomes "passed by name". §8's canonicalization example says object keys are serialized in sorted order in place of quoting Python's `json.dumps`. No behavior change; spec v0.120.2 (clarification, no proposal)
- §8.2.6 and §8.3.6 add Anthropic and Gemini streaming: each mapping rebuilds its vendor's atomic response from the stream (Anthropic's typed server-sent events; Gemini's `streamGenerateContent?alt=sse` chunks, with the last `usageMetadata` taken whole) and maps it by its existing response mapping, and §5's provider-support sentence names all three mappings. §3 allows an empty-string response content for a `"content_filter"`, `"length"` or `"error"` finish reason, in a `Response` only. §3.1.1 and §3.1.4 allow an empty text or thinking block when it carries a `signature`, which is kept and sent back; §3.1.7 drops an empty block whose foreign signature is stripped, and rejects a message the strip leaves empty with `provider_invalid_request`; the §8.1.1 and §8.2.1 request rows apply that drop to an empty signed block from another provider's history. §8.2.1 makes the body `stream` field always managed, sending `stream: true` for a `stream`-set call, and §8.3.1 notes that Gemini has no body `stream` field. §8.2.2 and §8.3.2 leave a block or part of a type the mapping does not model out of the message and keep it in `raw`, and drop an empty unsigned text block or part; §8.2.2's `pause_turn` row allows passing the response back only when its content held no unmodeled entries. §8.3.2 adds a blocked prompt (`promptFeedback.blockReason`, no candidates) as an empty `"content_filter"` response, and maps a signed thought part to a signed `ThinkingBlock`, which §8.3.1.1 sends back. §6 emits no token event for an empty delta; its *Tool calls* bullet raises `provider_invalid_response` for unparseable streamed arguments outside `finish_reason: "error"`, and its `finish_reason: "error"` description says an in-stream error event raises its §7 category rather than returning an `"error"` response; §3.1.5's strip raises no error unless it leaves the message empty (§3.1.7). §6 also gives its structural identity an exception for Gemini signed parts, and reads usage from each mapping's terminal usage. §8.3.3 gains a precedence: a 400 or 403 error that matches the content-part row maps to `provider_unsupported_content_block`, then the code and status rows decide, with `provider_unavailable` as the fallback. §7.1 does not re-ask a structured-output failure whose `output_content` is empty. §10 drops the deferral of per-vendor streaming by [proposal 0128](../../proposals/0128-llm-provider-anthropic-gemini-streaming.md)
- §3 adds a `cache_breakpoint` marker on a message, and §3.1.1, §3.1.2 and §4 on a text block, an image block and a `Tool`: a message marker lands on the last element the mapping sends for the message that can carry it, markers on one element make one breakpoint carrying the longest lifetime class, a marker with nowhere to land sends nothing, and a malformed `ttl` is rejected before sending. §6 adds the declared `RuntimeConfig.prompt_cache` field, `{automatic?, ttl?}`, with two portable lifetime classes, `short` and `long`; a mapping that cannot honor it never rejects it, and a malformed one is rejected before sending. §6's `usage.prompt_tokens` counts every input token, cached and written included, and the new `usage.cache_creation_long_ttl_tokens` counts writes made with the `long` class. §6 *Managed-field collision* manages a clause (b) field only while the mapping produces it, and the realization paragraphs of §8.1.1, §8.2.1 and §8.3.1 say so. §7 extends the derived-value rule to a derived `prompt_tokens`. §8.1.1 sends `prompt_cache` as `prompt_cache_options` and a marker as `prompt_cache_breakpoint` on a content part, sends a marked string-content message as one part, and joins an `assistant` message's text blocks with no separator unless a breakpoint lands on it; §8.1.2 maps `cache_write_tokens` to `cache_creation_tokens`. §8.2.1 sends `automatic: true` as the top-level `cache_control` and a marker as `cache_control` on its element, sends `system` as one block per system message when one is marked, and rejects more than four breakpoints; §8.2.2 counts cache reads and writes in `prompt_tokens` and maps them to the cache fields, and §8.2.6's merge skips a `null` counter. §8.1.5.1 and §8.2.5.1 fix where the prompt-augmentation directive goes when the caller marked something it would touch. §8.3 sends nothing for either setting, and §10 lists the prompt-caching surfaces left out, by [proposal 0129](../../proposals/0129-llm-provider-prompt-caching.md)
- §8.1.1 sends a cache breakpoint as `prompt_cache_breakpoint: {mode: "explicit"}` and MUST NOT send a `ttl` on it, because Chat Completions rejects a request that carries one. A breakpoint takes the request's lifetime, which OpenAI defaults to 30 minutes. A call's `prompt_cache.ttl: "short"` is still sent as the request-level `ttl: "30m"`, and a marker's class sends nothing; the `long` class has no wire form on this mapping. §3 *Markers on one element* limits its longest-class rule to mappings whose breakpoints take a lifetime, and §6's lifetime table follows, by [proposal 0134](../../proposals/0134-llm-provider-openai-cache-breakpoint-lifetime.md)
- §5's `retry` bullet and §7.1 add a third adaptive field, `accept`: a caller hook that rejects content which validated against `response_schema`, failing the attempt as `structured_output_invalid` with the hook's description as `error_message` (§7). §7.1's `reask` builder returns a correction, an `assistant` and `user` pair, or no re-ask, and a reply with no text is not re-asked. §7.1 defines output retries and transient retries: the override schedule applies to output retries, counted among them; a transient retry resends the previous attempt's request; only a transient retry consults `backoff`; and `on_retry` fires before every retry. `retry_reason` comes from the prior attempt's failure and gains the value `structured_output_invalid`. The reason given for appending the failed output as an `assistant` turn no longer says Anthropic rejects consecutive same-role turns. An exception from the builder or the hook propagates unchanged, and an empty pair or an exception from the builder leaves the last sent attempt's span with its own category, by [proposal 0130](../../proposals/0130-llm-provider-call-retry-refinements.md)
- §7.1's sentence calling the observability rendering of `openarmature.llm.retry_reason` a follow-on gives way to a pointer to observability §5.5 and the terminal event's `attempts` (graph-engine §6). The span rule for a failure raised before the next request names an exception from the hook beside the builder's, and an attempt with no failure of its own, as when the hook raised on content that validated, carries no error category on its span. Fixture 119's case 8 asserts it, by [proposal 0131](../../proposals/0131-observability-retry-attempts.md)
- §7 *What `error_message` describes*: a `structured_output_invalid` description the implementation writes SHOULD NOT quote values from the content. The `accept` hook's description is the caller's text and stays verbatim, by [proposal 0132](../../proposals/0132-observability-provider-span-exception-text.md)
