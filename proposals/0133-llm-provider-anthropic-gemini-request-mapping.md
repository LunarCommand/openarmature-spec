# 0133: Anthropic and Gemini Requests: Managed Keys, Parallel Tool Calls and Tool Errors

- **Status:** Draft
- **Author:** Chris Colinsky
- **Created:** 2026-12-14
- **Accepted:** YYYY-MM-DD (filled in on acceptance)
- **Targets:**
  - spec/llm-provider/spec.md: modifies §3 (a `tool` message gains an optional `is_error`); modifies §3.1.4
    (a thinking block the provider cannot verify is not sent back); modifies §5 (the message list MAY begin
    with one or more `system` messages; an absent `tool_choice` still goes out when a mapping realizes
    another field inside it); modifies §6 (`RuntimeConfig` gains `parallel_tool_calls`, *Managed-field
    collision* gains objects managed member by member and structural fields managed on every call, and
    *Prompt caching* no longer names §8.3 as a mapping with no setting); modifies §8.1.1 (the structural
    keys are managed on every call; `parallel_tool_calls` realizes as OpenAI's field of that name;
    `is_error` has no OpenAI field); modifies §8.2.1 (the managed structural keys; `output_config` managed
    member by member on the native path; `parallel_tool_calls` realizes inside `tool_choice`, including the
    table's absent row; a forced tool choice can fail); modifies §8.2.1.1 (a non-empty unsigned thinking
    block is stripped on send); modifies §8.2.1.2 (`is_error` maps to `tool_result.is_error` both ways; a
    received result's content is always a string; the reason for the collapse); modifies §8.2.2 (an unsigned
    `thinking` entry maps to an unsigned block; the empty-text rule; `pause_turn`); modifies §8.2.5 (the
    sentence excluding `output_config` binds what the mapping adds; `additionalProperties: false`; strict
    tools are not sent); modifies §8.2.5.1 (coercion and a forced tool choice); modifies §8.3.1 (an extras
    key naming a top-level request field goes to the root, and an extras `generationConfig` is rejected; the
    managed root keys; `parallel_tool_calls`; `prompt_cache.automatic: false` realizes as `cacheControl`; a
    snake_case extras key matches its field as the camelCase name does; *Wire-byte stability*); modifies
    §8.3.1.2 (`is_error` as the `error` key; a received response's content is always a string); modifies
    §8.3.5 (the native path's managed fields).
  - spec/observability/spec.md: modifies §5.5.1 (`openarmature.llm.input.messages` serializes a `tool`
    message's `is_error`).
  - spec/graph-engine/spec.md: modifies §6 (an `input_messages` record carries `is_error`).
  - spec/harness-chat/spec.md: modifies §3 (`ChatMessage` gains `is_error`).
  - spec/prompt-management/spec.md: modifies §3 and §12 (`parallel_tool_calls` is not a sampling field).
- **Related:** 0037, 0038, 0105, 0108, 0110, 0122, 0128, 0129, 0130

## Summary

The Anthropic mapping (§8.2) leaves several request fields unaccounted for. It doesn't list the keys it
manages, so an extras `model` goes out beside the mapping's own with no rule for which wins. Anthropic's
`disable_parallel_tool_use` and `is_error` can't be sent, because the routes §8.2 names for them are closed.
An unsigned thinking block has no defined handling in either direction, and three sentences say things
Anthropic doesn't do. §8.2 also maps a forced tool choice without saying that Anthropic's newest models reject
one. Checking the Gemini mapping (§8.3) for the same gap found a larger one: extras go under
`generationConfig`, so a caller can't reach Gemini's top-level fields, such as `toolConfig` and
`safetySettings`. §8.3 also says Gemini has no caching field, and Gemini now has one that turns off cache
writes.

This proposal lists the keys §8.2 manages, adds a cross-provider `parallel_tool_calls` setting and an
`is_error` flag on `tool` messages, defines unsigned thinking blocks, corrects the three sentences, and says
when a forced tool choice fails. It routes §8.3 extras that name a top-level request field to the root,
matches a snake_case extras key as it does the camelCase name, and maps `prompt_cache.automatic: false` to
Gemini's `cacheControl`. Managing `tools` on every call closes the extras route to tools a §4 `Tool` can't
describe, such as Anthropic's server tools and Gemini's built-in tools. They are left to a later proposal on
tools.

## Motivation

The gaps came out of building and reviewing the Anthropic mapping:

- **Managed keys.** §6 makes the managed set opt-in per mapping, and requires each §8 mapping to list the keys
  it manages. §8.1 lists `model`, `messages`, `tools` and `tool_choice`. §8.2 lists only its declared-field
  realizations, and then says undeclared extras go to the body root, where "the mapping does NOT validate,
  rename, or transform them". Read to the letter, an extras `model` goes out next to the mapping's own. The
  same holds for `output_config`, which the native structured-output path builds, while callers also send
  `output_config.effort` through extras.
- **Two Anthropic fields can't be sent.** §8.2.1 sends `disable_parallel_tool_use` "via the
  extras-pass-through path", but the field sits inside `tool_choice`, which the mapping builds from the
  call's own parameter. An extras `tool_choice` would replace that object, and listing the managed keys, as
  §6 requires, closes the route. §8.2.1.2 sends `is_error` "via the extras path", but extras are
  request-level, `is_error` belongs on one `tool_result` block, and a `tool` message has no field for it.
- **Unsigned thinking.** Anthropic verifies a thinking block it receives by the block's `signature`
  (§3.1.4), and a request whose thinking block has none fails. §3.1.4 makes the signature optional, so an
  unsigned block can reach §8.2 from another provider's history, or from an Anthropic reply that carried
  none. §8.2 says what to do with it in neither direction.
- **Three sentences that don't hold.**
  - §8.2.2 drops "a `text` entry with empty text and no `signature`", which implies a signed Anthropic text
    entry. Anthropic's text blocks carry no signature.
  - §8.2.2 says the caller "MAY continue" a `pause_turn` by passing the response back. Anthropic continues a
    paused turn only when the paused response is the request's last message, and §5 requires the last message
    to be `user` or `tool`.
  - §8.2.1.2 says tool results collapse into one message "because Anthropic forbids consecutive messages of
    the same role". Anthropic combines such turns instead (proposal 0130 corrects §7.1's copy of the reason).
- **Forced tool choices.** Anthropic rejects the `any` and `tool` tool choices on its newest models, whatever
  the thinking settings, and on every model under manual extended thinking. §8.2.1 maps `"required"` and a
  named tool to those shapes and doesn't say such a call can fail.
- **System messages.** §5 says "The first message MAY be `system`", while §8.2.1 and §8.3.1 join several
  system messages, and implementations accept any number of leading ones. Fixture 003's description says a
  later system message is invalid, though its case only tests one after a `user` turn. That case can't catch
  an implementation that accepts one: its list ends on the `system` message, so the last-message rule rejects
  it either way.
- **Gemini's top-level fields.** §8.3 places every extras key under `generationConfig`. Gemini reads
  `toolConfig`, `safetySettings` and `cachedContent` at the request root, so none of them can be set. §8.3
  says Gemini's `VALIDATED` tool mode is "reachable via the extras-pass-through path (`toolConfig` supplied as
  an extras-container key)", which the placement rule makes false. Separately, the native structured-output
  path writes `responseMimeType` and `responseJsonSchema` into `generationConfig`, where extras also land, and
  §8.3 doesn't manage them.
- **Gemini's caching field.** §8.3.1 says Gemini "has no request field to turn that on or off or give it a
  lifetime". Gemini now documents a top-level `cacheControl` whose `mode: OFF` stops the call writing to the
  cache. Gemini 4 models charge for cache writes from 2027-01-12, so `prompt_cache.automatic: false` asks for
  something Gemini can do, and the mapping sends nothing for it.
- **Two spellings of one field.** Gemini's API is defined in protocol buffers, and ProtoJSON, their JSON
  form, requires a parser to accept a field's snake_case proto name as well as its camelCase name. §8.3
  matches extras keys against camelCase names only, so an extras `max_output_tokens` goes out beside a
  declared `max_tokens`'s `maxOutputTokens`. If Gemini parses as ProtoJSON requires, one value wins silently
  or the request fails.

## Detailed design

### llm-provider §3: a tool result can be marked as a failure

The message table gains a row:

| Field | Required | Description |
|---|---|---|
| `is_error` | optional, only on `tool` | Bool. `true` marks the tool result as a failure: the tool raised, or the call it answers was invalid. Absent or `false` is a normal result. `content` still carries the result text, which for a failure is the caller's description of it. |

The per-role constraints gain: "`is_error` MUST be absent on every role but `tool`. An `is_error` of `null`
counts as absent, and a present value that is not a boolean is invalid." Like the other message-shape
constraints, these are checked before sending, and a violation raises `provider_invalid_request`.

### llm-provider §3.1.4: a block the provider cannot verify

The sentence requiring thinking blocks to be preserved verbatim when the same `assistant` message goes back
to that provider gains:

> A non-empty block without a `signature` is the exception on a provider that verifies every thinking block it
> receives by its signature: that provider's mapping strips it on send (§8.2.1.1), since the provider cannot
> verify it.

The signature exists so the provider can verify the block on round-trip, so sending a block that has none
would only fail the call.

### llm-provider §5: leading system messages

In the `messages` bullet, "The first message MAY be `system`; otherwise the message list begins with `user`."
becomes:

> It MAY begin with one or more `system` messages, and a `system` message after any other role is invalid. The
> first message that is not `system` is `user`.

The rest of the bullet is unchanged. §8.2.1 and §8.3.1 already join several system messages in order, and
§8.1 sends each as its own message. Fixture 003's case gains a closing `user` turn, so the late `system`
message is its only fault, and its description is corrected to say what it tests.

### llm-provider §5: an absent `tool_choice`

The paragraph that begins "Default is `null` / absent. When `tool_choice` is `null` / absent, the engine MUST
omit the wire-level `tool_choice` field" and ends with the sentence on preserving the v0.4.0 behavior becomes:

> Default is `null` / absent. When `tool_choice` is `null` / absent, the engine MUST omit the wire-level
> `tool_choice` field, and the provider's own default applies. The exception is a mapping that realizes
> another declared field inside the provider's tool-choice field: it sends that field with the provider's
> default choice, as §8.2.1 does for `parallel_tool_calls: false`. A caller who sets neither sees the
> v0.4.0 wire shape.

### llm-provider §6: `parallel_tool_calls`

`RuntimeConfig` gains a row:

| Field | Description |
|---|---|
| `parallel_tool_calls` | Bool, optional. Whether one response may carry more than one tool call. `false` allows at most one, and `true` allows several. Absent leaves the provider's default, which on every §8 provider allows several. It applies to a call whose `tools` argument is non-empty, and a mapping sends nothing for it on any other call. A mapping whose provider cannot limit the number of tool calls sends nothing for `true`. It MUST reject `false` before sending with `provider_invalid_request` (§7) on a call that can return a tool call, one whose `tool_choice` is not `"none"`, and sends nothing for it under `"none"`. A value that is present, not `null` and not a boolean MUST be rejected at pre-send validation with `provider_invalid_request`. |

Unlike `prompt_cache`, which a mapping that can't honor it sends nothing for, `false` changes what the model
may answer. A provider that ignored it could return several tool calls to a caller who asked for at most one.
Under `"none"` no tool call can follow, so "at most one" holds whatever the provider does.

### llm-provider §6: objects managed member by member

*Managed-field collision* lists two shapes, additive and non-additive. It gains a third, for an object the
mapping builds only part of:

> - **An object managed member by member**: an object field the mapping builds only part of, beside members a
>   caller may set for itself (§8.2's `output_config`, §8.3's `toolConfig`). The members the mapping builds
>   follow the non-additive rule below: an extras member equal to the mapping's is a redundant no-op, and a
>   conflicting one is rejected pre-send with `provider_invalid_request`. Every other member of the caller's
>   object merges into the one the mapping sends. A caller's value that is not an object conflicts with the
>   object the mapping builds and is rejected pre-send.

### llm-provider §6: structural fields managed on every call

The non-additive arm says a field the mapping constructs only conditionally "is managed **only when the
mapping is producing it**; when it is not, the field is unmanaged and keeps untouched pass-through." It
gains:

> A structural field a mapping sets for its own correctness (clause (a)) from a `complete()` argument, such as
> its message list, tool set or tool choice, is the exception. The mapping MAY manage it on every call,
> including a call that sends no such key, and says so where it enumerates the key. The caller sets such a
> field through the argument, so an extras value would set it outside the argument that owns it.

A call with no system messages sends no `system`, and a call with no tools sends no `tools`. Under the
conditional rule, an extras `system` or `tools` on such a call would go out as written, and the conversation
or tool set would no longer be the one the arguments describe. §8.1, §8.2 and §8.3 manage their structural
keys this way (below).

### llm-provider §6: *Prompt caching*

§8.3 now sends a field for one `prompt_cache` value (§8.3.1, below), so two sentences change:

- "A mapping whose provider has no such setting sends nothing for it (§8.3), and a mapping that cannot honor
  a well-formed `prompt_cache` MUST NOT reject it." becomes "A mapping sends nothing for a subfield its
  provider has no setting for, as §8.3 sends nothing for `ttl`, and a mapping that cannot honor a
  well-formed `prompt_cache` MUST NOT reject it."
- "through the managed-field rules, when an extras key conflicts with a field it produces (§8.1.1, §8.2.1), as
  for any declared field" becomes "... (§8.1.1, §8.2.1, §8.3.1) ...".

The lifetime table is unchanged: §8.3 still sends nothing for either class.

### llm-provider §8.1.1: OpenAI

- **Structural keys on every call.** In *Managed structural fields*, "Each is a **managed non-additive
  field**:" becomes "Each is a **managed non-additive field** on every call (§6), including a call that sends
  no `tools` or `tool_choice`:".
- **`parallel_tool_calls`** maps directly to OpenAI's field of that name, on a call with tools, including
  under `"none"`. It joins the non-additive scalars in *Declared-field realizations*, managed while the
  mapping produces it. On a call that doesn't set it, an extras `parallel_tool_calls` keeps riding untouched,
  as it does today.
- **`is_error`**. The `tool` row gains: "`is_error` has no OpenAI field and is not sent. The message's
  `content` carries the failure." The mapping adds no text to mark it.

### llm-provider §8.2.1: the keys Anthropic's mapping manages

A paragraph modeled on §8.1's follows the `RuntimeConfig` mapping:

> **Managed structural fields (§6 *Managed-field collision*).** The mapping sets several request-body-root
> fields for its own correctness: **`model`** (the bound model identifier), **`messages`** and **`system`**
> (built from the `complete()` messages), **`tools`** (the `complete()` argument) and **`tool_choice`** (the §5
> parameter, with `parallel_tool_calls`). Each is a managed non-additive field **on every call** (§6),
> including a call that sends no such key, as a call with no system messages sends no `system`. An extras
> value equal to what the mapping sends is a redundant no-op; for `model`, equal means the same string as the
> bound model identifier. Any other value MUST be rejected pre-send with `provider_invalid_request` (§7),
> including a value for a key the call does not send. The caller sets each through its own path: the system
> messages, the `tools` argument, and the `tool_choice` and `parallel_tool_calls` settings. A tool a §4
> `Tool` does not describe, such as one of Anthropic's server tools, is therefore not sent.
>
> **`output_config` on the native path.** While §8.2.5's native path produces `output_config`, the mapping
> manages it member by member (§6). Its `format` member is the mapping's, and other members of an extras
> `output_config`, such as `effort`, merge into the object the mapping sends. Off the native path the mapping
> produces no `output_config`, and an extras one goes out as written.

The sentence on undeclared fields ("the mapping does NOT validate, rename, or transform them") gains "apart
from the managed fields below".

### llm-provider §8.2.1: `parallel_tool_calls` on Anthropic

"Anthropic's optional `disable_parallel_tool_use` field, when a caller needs it, is supplied via the
extras-pass-through path." is replaced:

> **`parallel_tool_calls`** (§6) realizes inside `tool_choice`. On a call with tools, `false` adds
> `"disable_parallel_tool_use": true` to the `tool_choice` object. When the call sets no `tool_choice`, the
> mapping sends `{"type": "auto", "disable_parallel_tool_use": true}`, `auto` being Anthropic's default. Under
> `"none"`, whose object takes no such field, nothing is added, since no tool call can follow. `true` adds
> nothing, since Anthropic allows several tool calls by default.

The *`tool_choice` mapping* table's `null` / absent row becomes "(field omitted), or `{"type": "auto",
"disable_parallel_tool_use": true}` under `parallel_tool_calls: false`", the exception §5 allows.

With `"auto"`, Anthropic then returns at most one tool call. With `"required"` or a named tool it returns
exactly one, which is "at most one" combined with the choice's own minimum.

### llm-provider §8.2.1: forced tool choices

After the paragraph on the `"required"` → `"any"` rename:

> Anthropic rejects a forced choice, `{"type": "any"}` or `{"type": "tool"}`, on some models whatever the
> thinking settings, and on every model while manual extended thinking is on (`thinking: {type: "enabled"}`,
> sent through extras). The mapping sends the choice as mapped. It does not check the model or interpret an
> extras `thinking` value, so such a call fails with Anthropic's error, mapped per §8.2.3 to
> `provider_invalid_request`. The mapping itself MUST NOT reject the choice.

The spec text names no models, because the list changes as Anthropic ships them. `docs/compatibility.md`
records it (*Documentation*, below).

### llm-provider §8.2.1.1 and §8.2.2: unsigned thinking

**On send.** After the empty-signed-text sentence:

> Anthropic verifies every thinking block it receives by its `signature` (§3.1.4) and cannot accept one
> without it. The mapping MUST strip a non-empty `ThinkingBlock` that has no `signature`, whether it came
> from another provider's history or from an Anthropic reply that carried none, as §3.1.7 strips a block from
> another provider. A message the strip leaves with no content and no tool calls is rejected before sending
> (§3.1.7). An empty `ThinkingBlock` without a signature is invalid (§3.1.4) and is rejected before sending,
> not stripped.

Fixture 086 already rejects the empty unsigned block.

**On receive.** §8.2.2's `message` bullet gains:

> A `thinking` entry maps to a `ThinkingBlock` carrying its `signature`. An entry whose `signature` is absent,
> `null` or the empty string maps to a block with no `signature` field (§3.1.4); the mapping MUST NOT fail
> the call over it. `raw` keeps the entry as sent, and a later send strips the block (§8.2.1.1). An entry
> with empty `thinking` and no signature carries nothing: it MUST be left out of the message and kept in
> `raw`, as an empty `text` entry is.

### llm-provider §8.2.1.2: tool results

**`is_error`.** The send rule's block becomes `{ "type": "tool_result", "tool_use_id": <tool_call_id>,
"content": <content> }`, plus `"is_error": true` when the message's `is_error` is `true`. The sentence sending
`is_error` through extras is removed. On receive, a block's `is_error: true` sets the `tool` message's
`is_error`.

**Received content.** Anthropic's `tool_result.content` is optional and can be a list of blocks, while a
`tool` message's content is a string (§3). After the sentence that maps each `tool_result` block to a `tool`
message, the receive rule gains: "Absent `content` gives the empty string, and a list of blocks is serialized
as JSON."

**The reason for the collapse.** "The collapse is required because Anthropic forbids consecutive messages of
the same role; the user message carrying the tool results follows the assistant's prior `tool_use` blocks."
is replaced:

> The collapse follows Anthropic's tool-use rules, which ask for the results of one assistant turn's tool calls
> in a single `user` message, with the `tool_result` blocks first in it. That message follows the
> assistant's prior `tool_use` blocks.

Anthropic's Messages reference says consecutive same-role turns "will be combined into a single turn", and its
release notes date that to October 2024.

### llm-provider §8.2.2: two text fixes

- **Empty text.** "A `text` entry with empty text and no `signature` MUST be left out" becomes "A `text` entry
  with empty text MUST be left out", since an Anthropic text block has no `signature` field.
- **`pause_turn`.** The row's note, "a long-running turn the provider paused; the caller MAY continue by
  passing the response back, but only when its content held no unmodeled entries, since the mapped message
  leaves them out; the pause is preserved in `Response.raw.stop_reason`", becomes: "a long-running turn the
  provider paused. Anthropic continues it only when the paused response is sent back as the request's last
  message, which §5 does not allow, so `complete()` cannot continue it. The pause is preserved in
  `Response.raw.stop_reason`." The mapping to `"stop"` is unchanged.

### llm-provider §8.2.5 and §8.2.5.1: structured output

**The excluded `output_config`.** "When `complete()` is called without a `response_schema`, the request MUST
NOT include `output_config`; the free-form wire shape is preserved." becomes:

> When `complete()` is called without a `response_schema`, the mapping MUST NOT add `output_config`, and the
> free-form wire shape is preserved. An extras `output_config` goes out as written (§8.2.1).

The sentence bound what the mapping adds. A caller sends `output_config.effort` on any call.

**Strict tools.** The parenthetical on strict tool use ends "it is a tool-parameter feature reachable via
the tool-definition extras path, not part of this structured-output mapping." That ending becomes:

> it is a tool-parameter feature, not part of this structured-output mapping. A §4 `Tool` has no field for
> it, and `tools` is managed on every call (§8.2.1), so this mapping does not send it.

**`additionalProperties`.** A note follows the native-path description:

> Anthropic rejects an object schema that does not set `additionalProperties: false`. The mapping sends
> `response_schema` as written, so such a schema fails with Anthropic's error, mapped per §8.2.3.

**Coercion and manual extended thinking.** §8.2.5.1's coercion paragraph gains:

> Coercion forces a tool, so a coerced call fails where §8.2.1 says a forced choice does. Under manual
> extended thinking, which a caller turns on through extras, it goes out and fails with Anthropic's error,
> since the mapping does not interpret an extras `thinking` value.

### llm-provider §8.3.1: where Gemini extras go

The *Undeclared `RuntimeConfig` fields* paragraph becomes:

> **Undeclared `RuntimeConfig` fields** pass through per §6's extras-pass-through contract, to one of two
> places. A key that names a top-level field of Gemini's `generateContent` request, such as `toolConfig`,
> `safetySettings` or `cachedContent`, goes at the request root, where Gemini reads it. Any other key goes
> under `generationConfig`, where Gemini reads its generation parameters. An extras key naming
> `generationConfig` itself, in either spelling (below), MUST be rejected before sending with
> `provider_invalid_request`: the mapping builds that object, and a caller sends each of its members as a
> key of its own. The mapping does NOT validate, rename, or transform undeclared keys, apart from the
> managed fields below.

The rule names the root fields by reference to Gemini's request rather than by a list. Gemini documents these
top-level fields today: `contents`, `systemInstruction`, `tools`, `toolConfig`, `safetySettings`,
`generationConfig` and `cachedContent`, plus `model`, which this mapping sends in the URL, and newer fields
such as `labels`, `serviceTier` and `cacheControl`.

An extras `generationConfig` now goes one level down, under the mapping's own `generationConfig`, where
Gemini defines no such field, so no caller gets a working setting from it. Rejecting it before sending takes
nothing away.

A new paragraph follows *Undeclared `RuntimeConfig` fields*:

> **Managed fields at the root.** The mapping sets `contents`, `systemInstruction` and `tools` for its own
> correctness, and sends the bound model in the URL. Each of `model`, `contents`, `systemInstruction` and
> `tools` is a managed non-additive field on every call (§6), as on §8.2: an extras value equal to what the
> mapping sends is a redundant no-op, and any other MUST be rejected pre-send with `provider_invalid_request`,
> including a value for a key the call does not send. An extras `model` is equal when it is the same string
> as the bound model identifier, and the mapping then leaves it out of the body, since the model goes in the
> URL. A `models/`-prefixed form is a different string and conflicts. A Gemini built-in tool, such as
> `googleSearch` or `codeExecution`, is a `tools` entry a §4 `Tool` does not describe, so this mapping does
> not send it. `toolConfig` is managed member by member (§6) while `tool_choice` produces it: its
> `functionCallingConfig` member is the mapping's, and other members of an extras `toolConfig` merge. On a
> call that sets no `tool_choice`, an extras `toolConfig` goes out as written.

In *Tool-choice mapping*, "it is reachable via the extras-pass-through path (`toolConfig` supplied as an
extras-container key) and is documented here so implementations recognize it rather than treating it as
invalid" becomes "it is reachable by sending `toolConfig` through extras on a call that sets no
`tool_choice`, and is documented here so implementations recognize it rather than treating it as invalid".

**Two spellings of a field name.** A new paragraph follows the managed root fields:

> Wherever this mapping matches an extras key against a Gemini request field, to route it to the root or to
> apply a managed-field rule, the field's snake_case proto name (`tool_config`, `max_output_tokens`) matches
> as its camelCase name does. ProtoJSON, the JSON form of the protocol buffers Gemini's API is defined in,
> requires a parser to accept both. The same holds for Gemini's field names inside a managed value: the
> deep-equality comparison (§6) treats a member named in either spelling, such as `function_calling_config`
> or `allowed_function_names`, as the member of that camelCase name. A key that is caller data, not a Gemini
> field name, is compared as written: a property name in a tool's `parameters`, a key in a function call's
> `args` or a function response's `response`, and every key inside `responseJsonSchema`. There, `user_name`
> and `userName` are different keys. An extras key that names, in either spelling, a field the mapping is
> managing follows that field's rule, and the mapping sends the field once, under its camelCase name. Any
> other extras key goes out as the caller spelled it.

*Declared-field realizations* says the colliding extras key "is the **camelCase** wire name there". It gains
"or its snake_case proto name (`max_output_tokens`)". The rule also covers §8.3.5's managed fields and the
members of a `toolConfig` managed member by member.

ProtoJSON takes the last of two spellings of one field, or fails the parse where it can't do that. Without
this rule, an extras `max_output_tokens` goes out beside the mapping's `maxOutputTokens`. If Gemini parses as
ProtoJSON requires, one value wins silently or the request fails.

**`parallel_tool_calls`.** The *RuntimeConfig field mapping* intro, "The §6 `RuntimeConfig` declared fields
map to `generationConfig`, except `prompt_cache` (*Prompt caching*, below):", becomes "... except
`prompt_cache` (*Prompt caching*, below) and `parallel_tool_calls`:". A paragraph after the one on `topK`
says:

> `parallel_tool_calls`: Gemini has no setting that limits the number of function calls in a response. On a
> call with tools whose `tool_choice` is not `"none"`, `false` MUST be rejected before sending with
> `provider_invalid_request`. `true` sends nothing, and so does `false` under `"none"`, since no function
> call can follow.

**Wire-byte stability.** The paragraph's field names and its last sentence change. "Gemini's
`system_instruction.parts`" becomes "Gemini's `systemInstruction.parts`", and
"`function_declarations[].parameters`" becomes "`functionDeclarations[].parameters`", the names the mapping
sends. "Undeclared `RuntimeConfig` extras nested under `generationConfig` (per the preceding paragraph) emit
with sorted keys at every nesting level." becomes:

> Undeclared `RuntimeConfig` extras, at the request root or under `generationConfig` (*Undeclared
> `RuntimeConfig` fields*), and the members of a merged `toolConfig` emit with sorted keys at every nesting
> level.

### llm-provider §8.3.1: prompt caching on Gemini

The *Prompt caching* paragraph becomes:

> **Prompt caching.** Gemini caches implicitly on its 2.5 and later models. Its one request field for that is
> the top-level `cacheControl`, which turns off cache writes for the call. No request field turns caching on
> or gives it a lifetime. `prompt_cache` (§6) maps as follows:
>
> - `automatic: false` realizes as `cacheControl: {"mode": "OFF"}`. Gemini then writes nothing to its cache
>   for the call, but it still reads entries already there, so the call can still report cached tokens.
> - `automatic: true` and an absent `automatic` send nothing, since implicit caching is Gemini's default.
> - `ttl` sends nothing, and neither does a cache breakpoint marker (§3), so a request carrying either goes
>   out as the same request without it.
>
> The mapping sends `cacheControl` whatever the bound model. A model that does not accept it may reject the
> request, which maps by §8.3.3; the mapping itself MUST NOT reject it (§6 *Prompt caching*). A malformed
> `prompt_cache` or marker is still rejected before sending (§3, §6). Gemini's explicit cache, a
> `cachedContents` resource the caller creates and then references, is out of scope (§10).

In *Declared-field realizations*, the sentence "The mapping realizes no wire field for `prompt_cache`, so it
manages none for it, and it realizes **no** wire `stream` field: ..." is split. Its first clause is replaced:

> `cacheControl`, the realization of `prompt_cache.automatic: false`, is a **conditionally managed,
> non-additive** field at the request root, under the rule §8.1.1 gives `prompt_cache_options`. While the
> mapping produces it, an extras `cacheControl` equal to the produced object is a redundant no-op, and any
> other is rejected pre-send with `provider_invalid_request` (§7). While `automatic` is not `false`, an extras
> `cacheControl` goes to the root as written.

The rest becomes its own sentence, "The mapping realizes **no** wire `stream` field: ...", unchanged after
the colon.

`automatic: false` asks the provider not to cache on its own. Outside an explicit cache, all of Gemini's
caching is automatic, and `OFF` is the one control it offers. `prompt_cache` is a cost setting (§6), and the
cost `OFF` removes is the write. The reads it still allows return entries written earlier and don't change
the answer. The mapping uses the `generateContent` reference's spelling, `cacheControl` with `OFF`. Gemini's
caching guide writes `cache_control` with `"off"`, but its examples are for the Interactions API, a different
endpoint.

### llm-provider §8.3.1.2: tool errors on Gemini

"the mapping always wraps it as `{"result": <content>}`" becomes "the mapping wraps it as `{"result":
<content>}`, or as `{"error": <content>}` when the message's `is_error` is `true`, the key Gemini documents for
a function that failed".

On receive, "with `tool_call_id` from the part's `id` and content from `response`" becomes "with `tool_call_id`
from the part's `id`", and the closing "The translation is lossless and bidirectional." is replaced:

> On receive, a `response` whose only key is `result` or `error` gives that key's value as the content, and
> any other `response` gives the whole object. Content that is not a string is serialized as JSON, since §3
> requires a string. A `response` with an `error` key that is not `null` sets `is_error: true`. The
> translation is lossless for the two forms the mapping sends.

### llm-provider §8.3.5: the native path's managed fields

After the request shape:

> While the native path produces them, `responseMimeType` and `responseJsonSchema` are managed non-additive
> fields under `generationConfig`: an extras key of either name equal to the mapping's value is a redundant
> no-op, and a conflicting one is rejected pre-send with `provider_invalid_request`.

"When `complete()` is called without `response_schema`, the request MUST NOT include `responseMimeType` /
`responseJsonSchema`; the free-form wire shape is preserved." becomes "When `complete()` is called without
`response_schema`, the mapping MUST NOT add `responseMimeType` or `responseJsonSchema`, and the free-form wire
shape is preserved. An extras key of either name goes out as written.", matching §8.2.5.

### observability §5.5.1: `is_error` on the record

`openarmature.llm.input.messages` serializes each message as `{role, content, tool_calls?, tool_call_id?}`. It
becomes `{role, content, tool_calls?, tool_call_id?, is_error?}`, with `is_error` present when it is `true`, so
the record shows the message as the caller built it, whatever the mapping sends for it. The Langfuse
Generation's `input` parses the same attribute (§8.4.3) and follows.

### graph-engine §6, harness-chat §3 and prompt-management §3 and §12

Three capabilities restate the shapes this proposal extends.

- **graph-engine §6.** `LlmCompletionEvent.input_messages` says each record "carries `{role, content,
  tool_calls?, tool_call_id?}` per llm-provider §3". It becomes `{role, content, tool_calls?, tool_call_id?,
  is_error?}`, with `is_error` present when it is `true`. The OTel LLM span renders from this event
  (observability §5.5), so the attribute above needs the key here. `LlmFailedEvent.input_messages` takes
  "the typed-event-native form" without listing keys, so it follows.
- **harness-chat §3.** A `ChatMessage` "mirrors the llm-provider §3 message shape unchanged". Its table
  gains a row: "`is_error` | optional, only on `tool` | Marks the tool result as a failure, per llm-provider
  §3." A chat turn that runs a tool and fails carries the flag in the history it keeps.
- **prompt-management §3 and §12.** `SamplingConfig` mirrors `RuntimeConfig`'s seven sampling fields and
  already leaves out `prompt_cache`. `parallel_tool_calls` is a tool setting, not a sampling one, so it is
  left out too. In §3, "`RuntimeConfig`'s `prompt_cache` (llm-provider §6) is not a sampling field: a
  `SamplingConfig` leaves it absent, and a caller sets prompt caching on the call." becomes
  "`RuntimeConfig`'s `prompt_cache` and `parallel_tool_calls` (llm-provider §6) are not sampling fields: a
  `SamplingConfig` leaves them absent, and a caller sets them on the call."
  §12's "`prompt_cache` is not among them (§3): a caller that wants prompt caching sets it on the same
  `RuntimeConfig`." becomes "`prompt_cache` and `parallel_tool_calls` are not among them (§3): a caller sets
  them on the same `RuntimeConfig`."

### Documentation

At acceptance, `docs/compatibility.md` records the vendor facts with their verification date:

- **Anthropic:**
  - `disable_parallel_tool_use` sits inside `tool_choice`; with `auto` it allows at most one tool call, and
    with `any` or `tool` exactly one.
  - `tool_result.is_error` is an optional boolean. `tool_result.content` is optional, and is a string or a list
    of content blocks.
  - Text blocks carry no `signature`, and every thinking block carries one. A thinking block in a request
    needs its `signature`, which Anthropic uses to verify the block.
  - A `pause_turn` continues only with the paused response as the last message.
  - The `any` and `tool` tool choices return a 400 on Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5,
    Fable 5.1 and Mythos 5.1 whatever the thinking settings, and on every model under manual extended
    thinking. `auto` and `none` work on all of them.
  - A native schema needs `additionalProperties: false` on every object.
  - Consecutive same-role turns are combined.
- **OpenAI:** `parallel_tool_calls` defaults to `true`, and `false` allows zero or one tool call.
- **Gemini:**
  - `toolConfig`, `safetySettings` and `cachedContent` are top-level request fields.
  - Built-in tools such as `googleSearch` and `codeExecution` are entries of `tools`.
  - A function response reports a failure under an `error` key.
  - Nothing limits parallel function calls.
  - `cacheControl` is a top-level request field. Its `mode: OFF` stops cache writes for the call and still
    allows cache reads. No request field turns implicit caching on or sets its lifetime. The caching guide's
    examples, for the Interactions API, write it `cache_control` with `"off"`.
  - From 2027-01-12, cache writes on Gemini 4 models cost 1.25 times the base input rate.
  - What the snake_case check below finds: whether `generateContent` accepts a field's snake_case proto name
    as well as its camelCase name, as ProtoJSON requires, and which value wins when a request carries both.

Two facts are still to be checked before acceptance: whether Gemini 2.5 and 3 models accept `cacheControl`
(open question 4), and whether `generateContent` accepts snake_case field names. ProtoJSON requires it, but
Gemini's pages don't say so.

## Conformance test impact

Fixtures are written at acceptance. Numbers are assigned then. The existing directives cover every assertion
below (`expected_wire_request`, `expected.raises`, `attribute_parses_as_messages`, `absent_keys`), so the
harness needs no new directive.

**New, llm-provider:**

- Managed structural keys, on the pattern of 074:
  - §8.2: an extras `system` on a call with no system messages is rejected; an extras `tools` that differs
    from the call's is rejected; an extras `tool_choice` that differs from the produced one is rejected, and
    an equal one is a no-op;
  - §8.1: an extras `tools` on a call with no tools is rejected.
- §8.2 `output_config` on the native path:
  - an extras `{effort: "low"}` merges;
  - an extras `format` equal to the mapping's is a no-op, and one that differs is rejected;
  - an extras `output_config` that is not an object is rejected;
  - on a call without a `response_schema`, an extras `output_config` goes out as written.
- `parallel_tool_calls`, each case asserting the exact body:
  - §8.1 sends `parallel_tool_calls: false` for `false` and `parallel_tool_calls: true` for `true`, and an
    extras `parallel_tool_calls` that conflicts with the declared value is rejected;
  - §8.2 sends `{"type": "auto", "disable_parallel_tool_use": true}` for `false` with no `tool_choice`,
    `{"type": "any", "disable_parallel_tool_use": true}` with `"required"`, and `{"type": "none"}` with
    `"none"`, and sends no `tool_choice` for `true` with no `tool_choice`;
  - §8.3 rejects `false` before sending, sends nothing for `true`, and sends nothing for `false` under
    `"none"`;
  - each mapping sends nothing for it on a call without tools;
  - a value that is not a boolean is rejected before sending.
- `is_error`, each send case asserting the exact body:
  - for `true`, §8.2 sends `tool_result.is_error: true`, §8.3 sends `response: {"error": ...}`, and §8.1 sends
    the plain `tool` message;
  - for `false`, each mapping sends the body it sends with no flag;
  - on a `user` message, or with a value that is not a boolean, it is rejected before sending.

  The receive rules of §8.2.1.2 and §8.3.1.2 get no fixture. They read a `user` turn, and a reply is always
  an `assistant` one (§8.2.2, §8.3.2), so no `complete()` call runs them.
- Forced tool choices on §8.2: with `tool_choice: "required"` and an extras `thinking: {type: "enabled",
  ...}`, the body goes out as mapped, and a mocked 400 `invalid_request_error` raises
  `provider_invalid_request`. A coerced `response_schema` call under the same extras does the same.
- Unsigned thinking on §8.2:
  - a reply's `thinking` entry whose `signature` is absent, `null` or `""` maps to a block with no
    `signature`, with `raw` keeping the entry as sent, one case for each form;
  - an empty unsigned entry is left out;
  - a non-empty unsigned `ThinkingBlock` in a request is stripped. Fixture 086 already rejects an empty one.
- §8.3 routing:
  - an extras `toolConfig` with `VALIDATED` on a call with no `tool_choice` goes to the root;
  - an extras `safetySettings` goes to the root, and an extras `topK` goes under `generationConfig`;
  - with a `tool_choice` set, an extras `toolConfig` whose `functionCallingConfig` differs is rejected, one
    whose `functionCallingConfig` is equal is a no-op, and one with another member merges;
  - an extras `model` equal to the bound model is left out of the body, and one that differs is rejected;
  - an extras `contents`, `systemInstruction` or `tools` is rejected;
  - an extras `generationConfig` is rejected, and so is an extras `generation_config`;
  - two leading system messages are joined into `systemInstruction`.
- §8.3.5: on a native call, an extras `responseMimeType` that differs is rejected, and so is an extras
  `responseJsonSchema` that differs from the mapping's only in the spelling of one property name (`user_name`
  for `userName`); without a `response_schema`, an extras `responseMimeType` goes out as written.
- §8.3 prompt caching:
  - `prompt_cache: {automatic: false}` sends `cacheControl: {"mode": "OFF"}` at the root;
  - `{automatic: false, ttl: "long"}` sends the same, with nothing for `ttl`;
  - with `automatic: false`, an extras `cacheControl` that differs is rejected;
  - without it, an extras `cacheControl` goes to the root as written.
- §8.3 snake_case keys:
  - an extras `max_output_tokens` that differs from the declared `max_tokens` is rejected;
  - an extras `stop_sequences` merges with the declared `stop_sequences` into one `stopSequences`;
  - with `automatic: false`, an extras `cache_control` equal to the produced object is a no-op, and the
    request carries `cacheControl` once;
  - with a `tool_choice` set, an extras `tool_config` whose `function_calling_config` equals the mapping's,
    written in snake_case at every depth, is a no-op, and one that differs is rejected;
  - an extras `safety_settings` goes to the root as written, and an extras `top_k` goes under
    `generationConfig` as written.

**New, observability:** a `tool` message with `is_error: true` appears with `is_error` in
`openarmature.llm.input.messages` and in the typed event's `input_messages`, and another message in the same
call carries no `is_error` key (`absent_keys: [is_error]` on that entry).

**Changed:**

- Fixture 003's `system_message_in_middle` case becomes `[user, system, user]`, so only the late `system`
  message can fail it. Its description and its case line say what it tests, a `system` message after a `user`
  turn.
- Fixture 080's header comment and description say that undeclared extras go under `generationConfig` unless
  they name a top-level field, and that the colliding key matches in snake_case too.
- Fixture 115's title, description, header comment and *Spec sections exercised* bullet say Gemini has no
  caching field and that nothing is sent. Each is corrected. Its cases stand, since `automatic: true` still
  sends nothing.

Fixtures 109 and 118 already send two leading system messages on §8.1 and §8.2.

## Versioning

MINOR. `is_error`, `parallel_tool_calls` and the member-by-member shape are additive. These changes are visible:

- **§8.3 extras that name a top-level request field now go to the root.** A caller who sent `toolConfig` or
  `safetySettings` through extras had it placed under `generationConfig`, where Gemini doesn't read it. The
  setting now takes effect.
- **§8.3 now rejects some extras before sending:** `model` other than the bound model, `contents`,
  `systemInstruction`, `tools` and `generationConfig`; a `toolConfig` whose `functionCallingConfig` conflicts
  with the call's `tool_choice`; a conflicting `responseMimeType` or `responseJsonSchema` on the native path;
  and a `cacheControl` that differs from the one `prompt_cache.automatic: false` produces.
- **§8.3 rejects `parallel_tool_calls: false`** on a call with tools whose `tool_choice` is not `"none"`.
- **§8.3 sends `cacheControl: {"mode": "OFF"}` for `prompt_cache.automatic: false`,** which sent nothing
  before. Such a call now stops writing to Gemini's cache.
- **§8.3 matches snake_case extras keys** as it does camelCase ones, for routing and for managed fields. One
  that conflicts with a managed field is now rejected before sending, where before it went out beside the
  mapping's key.
- **§8.2 now rejects some extras before sending:** `model` other than the bound model, `messages`, `system`,
  `tools`, and a `tool_choice` other than the one the call produces; and, on the native path, an
  `output_config` whose `format` conflicts with the mapping's or that is not an object. §8.2.1 told a caller
  to send `disable_parallel_tool_use` through an extras `tool_choice`. That caller now sets
  `parallel_tool_calls: false`.
- **§8.2 sends an extras `output_config` on a call without a `response_schema`,** where §8.2.5 said the
  request must not include one. A caller can send `output_config.effort` on any call.
- **Tools a §4 `Tool` can't describe are not sent through extras.** Anthropic's server tools, a tool with
  `strict: true` and Gemini's built-in tools went out through an extras `tools` before. §8.2 and §8.3 now
  manage `tools` on every call, so such an extras value is rejected.
- **§8.1 and §8.2 manage their structural keys on every call.** For §8.1 this writes down how its paragraph
  is read: an extras `tools` or `tool_choice` on a call that sends none is rejected, not passed through.
- **§8.2 strips a non-empty unsigned thinking block on send, and no longer fails a reply over an unsigned
  `thinking` entry**, for an implementation that did either.

The corrected sentences in §8.2.1.2 and §8.2.2 change no wire behavior.

## Alternatives considered

- **Manage §8.2's `tool_choice` member by member** and send `disable_parallel_tool_use` through extras. It
  would help Anthropic only, and §8.1's equivalent would stay an unmanaged extras key. A declared field gives
  every mapping one setting, and a mapping that can't honor it says so.
- **Silently drop `parallel_tool_calls: false` on Gemini.** The caller would get several tool calls after
  asking for at most one.
- **Reject `is_error` on §8.1, or mark the failure in the content.** Rejecting would break a history built
  for one provider and replayed to another. Writing a marker into the content would be text the framework
  authored.
- **Add `additionalProperties: false` to a §8.2 schema that lacks it.** It would change the caller's schema
  without saying so. The schema is the caller's, sent as written.
- **Switch a coerced call to prompt augmentation when extras turn thinking on.** The mapping would have to read
  an extras value, which it otherwise passes through untouched.
- **Reject a forced tool choice before sending on models that refuse it.** The mapping would need a list of
  models, which changes with each Anthropic release, and Anthropic's own error already maps to
  `provider_invalid_request`.
- **Send `auto` in place of a forced choice the model refuses.** The model could then answer in text, which is
  not what the caller asked for.
- **Send nothing for `prompt_cache.automatic: false` on Gemini, and leave `cacheControl` to extras.** A caller
  would need a Gemini-only extras key to stop paying for cache writes, though `prompt_cache` exists to say
  that once for every provider.
- **Match §8.3's camelCase names only, and leave a snake_case key to Gemini.** Gemini would get two spellings
  of one field and keep one, so an extras value could replace the mapping's with no error.
- **Merge the members of an extras `generationConfig`** into the one the mapping sends, under the
  managed-field rules. A caller can already send each member as a key of its own, and a second route to the
  same members is one more for two implementations to read differently.
- **Merge an extras `tools` after the mapped entries on §8.2 and §8.3,** so server tools and built-in tools
  stay reachable. A server tool also needs response handling §8.2 lacks: a paused turn can't be continued
  under §5, and its result blocks stay out of the message. A later proposal on tools is where both belong.
- **Manage §8.1 and §8.2's `tools` and `tool_choice` only while the call sends them.** An extras value on a
  call without tools would then add a tool set or a tool choice outside the arguments that own them.
- **Send an unsigned thinking block to Anthropic as it is.** Anthropic can't verify it, so a history holding
  one could never be sent again.
- **Let a request end with an `assistant` message, so a paused turn can continue.** That is caller prefill,
  which proposal 0110 left for a dedicated proposal.
- **Route every §8.3 extras key to the root,** as §8.1 and §8.2 do. Callers who send `topK` or `thinkingConfig`
  through extras today rely on the `generationConfig` placement.
- **Name §8.3's root keys in a fixed list.** Two implementations would then route identically, but the list
  would fall behind Gemini's request. Open question 1.

## Open questions

1. Should §8.3 name the keys it routes to the root in a fixed list, rather than by reference to Gemini's
   request? A key an implementation misses goes under `generationConfig`, where Gemini rejects or ignores it.
2. Should a paused Anthropic turn get a signal other than `"stop"`? Today only `Response.raw.stop_reason`
   tells it apart.
3. Should `parallel_tool_calls` appear on the LLM provider span, as the other request settings do (observability
   §5.5.2)?
4. Gemini documents `cacheControl` with no list of models, and its examples use Gemini 4. Whether Gemini 2.5
   and 3 models accept it is checked before acceptance. If one rejects it, a call with `automatic: false`
   fails there with Gemini's error, as a server that rejects `prompt_cache_options` fails under §8.1.1. §6
   binds only the mapping, which sends the field whatever the model. Is that failure acceptable when the
   models that reject the field are Gemini's own, or should the proposal change before acceptance?

## Out of scope

- The coerced reply's shape, a caller's `tool_choice` ruling coercion out, and `output_content` on a block list.
  A separate proposal covers structured output with block-list content.
- Where Anthropic's `error.type` and `request_id` go, and statuses no table lists. They belong to the error
  model.
- How managed values compare as JSON, including an extras `null` for a key the call doesn't send.
- A signed Gemini thought block sent to Anthropic, which proposal 0128 left open.
- Gemini's explicit cache stays out of scope (§10), although `cachedContent` becomes reachable through extras.
- Anthropic's server tools, `strict` tool definitions and Gemini's built-in tools. A §4 `Tool` describes none
  of them. A later proposal on tools covers them, with the response handling server tools need.
