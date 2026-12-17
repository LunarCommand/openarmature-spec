# 0133: Anthropic and Gemini Requests: Managed Keys, Parallel Tool Calls and Tool Errors

- **Status:** Draft
- **Author:** Chris Colinsky
- **Created:** 2026-12-14
- **Accepted:** YYYY-MM-DD (filled in on acceptance)
- **Targets:**
  - spec/llm-provider/spec.md: modifies §3 (a `tool` message gains an optional `is_error`); modifies §5 (the
    message list MAY begin with one or more `system` messages); modifies §6 (`RuntimeConfig` gains
    `parallel_tool_calls`, *Managed-field collision* gains objects managed member by member, and *Prompt
    caching* no longer names §8.3 as a mapping with no setting); modifies §8.1.1 (`parallel_tool_calls`
    realizes as OpenAI's field of that name, and `is_error` has no OpenAI field); modifies §8.2.1 (the managed
    structural keys; `output_config` managed member by member on the native path; `parallel_tool_calls`
    realizes inside `tool_choice`; a forced tool choice can fail); modifies §8.2.1.1 (an unsigned thinking
    block is stripped on send); modifies §8.2.1.2 (`is_error` maps to `tool_result.is_error` both ways; the
    reason for the collapse); modifies §8.2.2 (an unsigned `thinking` entry maps to an unsigned block; the
    empty-text rule; `pause_turn`); modifies §8.2.5 (the sentence excluding `output_config` binds what the
    mapping adds; `additionalProperties: false`); modifies §8.2.5.1 (coercion and a forced tool choice);
    modifies §8.3.1
    (an extras key naming a top-level request field goes to the root; the managed root keys;
    `parallel_tool_calls`; `prompt_cache.automatic: false` realizes as `cacheControl`; a snake_case extras
    key matches its field as the camelCase name does); modifies §8.3.1.2
    (`is_error` as the `error` key); modifies §8.3.5 (the native path's managed fields).
  - spec/observability/spec.md: modifies §5.5.1 (`openarmature.llm.input.messages` serializes a `tool`
    message's `is_error`).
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
Gemini's `cacheControl`. Most of the §8.2 part writes down what an implementation already does.

## Motivation

The gaps came out of building and reviewing the Anthropic mapping:

- **Managed keys.** §6 makes the managed set opt-in per mapping, and requires each §8 mapping to list the keys
  it manages. §8.1 lists `model`, `messages`, `tools` and `tool_choice`. §8.2 lists only its declared-field
  realizations, and then says undeclared extras go to the body root, where "the mapping does NOT validate,
  rename, or transform them". Read to the letter, an extras `model` goes out next to the mapping's own. The
  same holds for `output_config`, which the native structured-output path builds, while callers also send
  `output_config.effort` through extras.
- **Two Anthropic fields can't be sent.** §8.2.1 sends `disable_parallel_tool_use` "via the
  extras-pass-through path", but the field sits inside `tool_choice`, which the mapping manages, so an extras
  `tool_choice` is rejected. §8.2.1.2 sends `is_error` "via the extras path", but extras are request-level,
  `is_error` belongs on one `tool_result` block, and a `tool` message has no field for it.
- **Unsigned thinking.** Anthropic signs every thinking block it emits, so an unsigned `ThinkingBlock` in a
  request came from another provider. §3.1.4 makes the signature optional, so an unsigned `thinking` entry in a
  reply is a valid block. §8.2 says neither.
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
  later system message is invalid, though its case only tests one after a `user` turn.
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
- **Two spellings of one field.** Gemini parses the request as ProtoJSON, which accepts a field's snake_case
  proto name as well as its camelCase name. §8.3 matches extras keys against camelCase names only, so an
  extras `max_output_tokens` goes out beside a declared `max_tokens`'s `maxOutputTokens`, and Gemini keeps
  one of them.

## Detailed design

### llm-provider §3: a tool result can be marked as a failure

The message table gains a row:

| Field | Required | Description |
|---|---|---|
| `is_error` | optional, only on `tool` | Bool. `true` marks the tool result as a failure: the tool raised, or the call it answers was invalid. Absent or `false` is a normal result. `content` still carries the result text, which for a failure is the caller's description of it. |

The per-role constraints gain one sentence: `is_error` MUST be absent on every role but `tool`. Like the other
message-shape constraints, it is checked before sending, and a violation raises `provider_invalid_request`.

### llm-provider §5: leading system messages

In the `messages` bullet, "The first message MAY be `system`; otherwise the message list begins with `user`."
becomes:

> It MAY begin with one or more `system` messages, and a `system` message after any other role is invalid. The
> first message that is not `system` is `user`.

The rest of the bullet is unchanged. §8.2.1 and §8.3.1 already join several system messages in order, and
§8.1 sends each as its own message. Fixture 003's description is corrected to match its case, which tests a
`system` message after a `user` turn.

### llm-provider §6: `parallel_tool_calls`

`RuntimeConfig` gains a row:

| Field | Description |
|---|---|
| `parallel_tool_calls` | Bool, optional. Whether one response may carry more than one tool call. `false` allows at most one, and `true` allows several. Absent leaves the provider's default, which on every §8 provider allows several. It applies to a call whose `tools` argument is non-empty, and a mapping sends nothing for it on any other call. A mapping whose provider cannot limit the number of tool calls sends nothing for `true` and rejects `false` before sending with `provider_invalid_request` (§7). |

Unlike `prompt_cache`, which a mapping that can't honor it sends nothing for, `false` changes what the model
may answer. A provider that ignored it could return several tool calls to a caller who asked for at most one.

### llm-provider §6: objects managed member by member

*Managed-field collision* lists two shapes, additive and non-additive. It gains a third, for an object the
mapping builds only part of:

> - **An object managed member by member**: an object field the mapping builds only part of, beside members a
>   caller may set for itself (§8.2's `output_config`, §8.3's `toolConfig`). The members the mapping builds
>   follow the non-additive rule below: an extras member equal to the mapping's is a redundant no-op, and a
>   conflicting one is rejected pre-send with `provider_invalid_request`. Every other member of the caller's
>   object merges into the one the mapping sends. A caller's value that is not an object conflicts with the
>   object the mapping builds and is rejected pre-send.

### llm-provider §6: *Prompt caching*

§8.3 now sends a field for one `prompt_cache` value (§8.3.1, below), so two sentences change:

- "A mapping whose provider has no such setting sends nothing for it (§8.3)" becomes "A mapping sends nothing
  for a subfield its provider has no setting for, as §8.3 sends nothing for `ttl`".
- The list of managed-field rejections, "(§8.1.1, §8.2.1)", becomes "(§8.1.1, §8.2.1, §8.3.1)".

The lifetime table is unchanged: §8.3 still sends nothing for either class.

### llm-provider §8.1.1: OpenAI

- **`parallel_tool_calls`** maps directly to OpenAI's field of that name, on a call with tools. It joins the
  non-additive scalars in *Declared-field realizations*, managed while the mapping produces it. On a call that
  doesn't set it, an extras `parallel_tool_calls` keeps riding untouched, as it does today.
- **`is_error`**. The `tool` row gains: "`is_error` has no OpenAI field and is not sent. The message's
  `content` carries the failure." The mapping adds no text to mark it.

### llm-provider §8.2.1: the keys Anthropic's mapping manages

A paragraph modeled on §8.1's follows the `RuntimeConfig` mapping:

> **Managed structural fields (§6 *Managed-field collision*).** The mapping sets several request-body-root
> fields for its own correctness: **`model`** (the bound model identifier), **`messages`** and **`system`**
> (built from the `complete()` messages), **`tools`** (the `complete()` argument) and **`tool_choice`** (the §5
> parameter, with `parallel_tool_calls`). Each is a managed non-additive field **on every call**, including a
> call that sends no such key, as a call with no system messages sends no `system`. An extras value equal to
> what the mapping sends is a redundant no-op. Any other value is rejected pre-send with
> `provider_invalid_request` (§7), including a value for a key the call does not send. The caller sets each
> through its own path: the system messages, the `tools` argument and the `tool_choice` parameter.
>
> **`output_config` on the native path.** While §8.2.5's native path produces `output_config`, the mapping
> manages it member by member (§6). Its `format` member is the mapping's, and other members of an extras
> `output_config`, such as `effort`, merge into the object the mapping sends. Off the native path the mapping
> produces no `output_config`, and an extras one goes out as written.

The sentence on undeclared fields ("the mapping does NOT validate, rename, or transform them") gains "apart
from the managed fields below".

### llm-provider §8.2.1: `parallel_tool_calls` on Anthropic

The sentence sending `disable_parallel_tool_use` through extras is replaced:

> **`parallel_tool_calls`** (§6) realizes inside `tool_choice`. On a call with tools, `false` adds
> `"disable_parallel_tool_use": true` to the `tool_choice` object. When the call sets no `tool_choice`, the
> mapping sends `{"type": "auto", "disable_parallel_tool_use": true}`, `auto` being Anthropic's default. Under
> `"none"`, whose object takes no such field, nothing is added, since no tool call can follow. `true` adds
> nothing, since Anthropic allows several tool calls by default.

With `"auto"`, Anthropic then returns at most one tool call. With `"required"` or a named tool it returns
exactly one, which is "at most one" combined with the choice's own minimum.

### llm-provider §8.2.1: forced tool choices

After the paragraph on the `"required"` → `"any"` rename:

> Anthropic rejects a forced choice, `{"type": "any"}` or `{"type": "tool"}`, on some models whatever the
> thinking settings, and on every model while manual extended thinking is on (`thinking: {type: "enabled"}`,
> sent through extras). The mapping sends the choice as mapped. It neither checks the model nor reads extras,
> so such a call fails with Anthropic's error, mapped per §8.2.3 to `provider_invalid_request`.

The spec text names no models, because the list changes as Anthropic ships them. `docs/compatibility.md`
records it (*Documentation*, below).

### llm-provider §8.2.1.1 and §8.2.2: unsigned thinking

**On send.** After the empty-signed-text sentence:

> A `ThinkingBlock` without a `signature` came from another provider, since Anthropic signs every thinking
> block it emits. The mapping strips it under §3.1.7, and a message the strip leaves with no content and no
> tool calls is rejected before sending (§3.1.7).

**On receive.** §8.2.2's `message` bullet gains:

> A `thinking` entry maps to a `ThinkingBlock` carrying its `signature`. An entry whose `signature` is absent,
> `null` or the empty string maps to a block without one (§3.1.4); the mapping MUST NOT fail the call over it.
> `raw` keeps the entry as sent, and a later send strips the block (§8.2.1.1). An entry with empty `thinking`
> and no signature carries nothing: it MUST be left out of the message and kept in `raw`, as an empty `text`
> entry is.

### llm-provider §8.2.1.2: tool results

**`is_error`.** The send rule's block becomes `{ "type": "tool_result", "tool_use_id": <tool_call_id>,
"content": <content> }`, plus `"is_error": true` when the message's `is_error` is `true`. The sentence sending
`is_error` through extras is removed. On receive, a block's `is_error: true` sets the `tool` message's
`is_error`.

**The reason for the collapse.** "The collapse is required because Anthropic forbids consecutive messages of
the same role" is replaced:

> The collapse follows Anthropic's tool-use rules, which ask for the results of one assistant turn's tool calls
> in a single `user` message, with the `tool_result` blocks first in it.

Anthropic's Messages reference says consecutive same-role turns "will be combined into a single turn", and its
release notes date that to October 2024.

### llm-provider §8.2.2: two text fixes

- **Empty text.** "A `text` entry with empty text and no `signature` MUST be left out" becomes "A `text` entry
  with empty text MUST be left out", since an Anthropic text block has no `signature` field.
- **`pause_turn`.** The row's note becomes: "a server-tool loop the provider paused. Anthropic continues it
  only when the paused response is sent back as the request's last message, which §5 does not allow, so
  `complete()` cannot continue it. The pause is preserved in `Response.raw.stop_reason`." The mapping to
  `"stop"` is unchanged.

### llm-provider §8.2.5 and §8.2.5.1: structured output

**The excluded `output_config`.** "When `complete()` is called without a `response_schema`, the request MUST
NOT include `output_config`" becomes:

> When `complete()` is called without a `response_schema`, the mapping adds no `output_config`, and the
> free-form wire shape is preserved. An extras `output_config` goes out as written (§8.2.1).

The sentence bound what the mapping adds. A caller sends `output_config.effort` on any call.

**`additionalProperties`.** A note follows the native-path description:

> Anthropic rejects an object schema that does not set `additionalProperties: false`. The mapping sends
> `response_schema` as written, so such a schema fails with Anthropic's error, mapped per §8.2.3.

**Coercion and manual extended thinking.** §8.2.5.1's coercion paragraph gains:

> Coercion forces a tool, so a coerced call fails where §8.2.1 says a forced choice does. Under manual
> extended thinking, which a caller turns on through extras, it goes out and fails with Anthropic's error,
> since the mapping does not read extras.

### llm-provider §8.3.1: where Gemini extras go

The *Undeclared `RuntimeConfig` fields* paragraph becomes:

> **Undeclared `RuntimeConfig` fields** pass through per §6's extras-pass-through contract, to one of two
> places. A key that names a top-level field of Gemini's `generateContent` request, such as `toolConfig`,
> `safetySettings` or `cachedContent`, goes at the request root, where Gemini reads it. Any other key goes
> under `generationConfig`, where Gemini reads its generation parameters. `generationConfig` itself is not
> routed to the root: its members are the keys that go under it. The mapping does NOT validate, rename, or
> transform undeclared keys, apart from the managed fields below.

The rule names the root fields by reference to Gemini's request rather than by a list. Gemini documents these
top-level fields today: `contents`, `systemInstruction`, `tools`, `toolConfig`, `safetySettings`,
`generationConfig` and `cachedContent`, plus `model`, which this mapping sends in the URL, and newer fields
such as `labels`, `serviceTier` and `cacheControl`.

A new paragraph follows it:

> **Managed fields at the root.** The mapping sets `contents`, `systemInstruction` and `tools` for its own
> correctness, and sends the bound model in the URL. Each of `model`, `contents`, `systemInstruction` and
> `tools` is a managed non-additive field on every call, as on §8.2: an extras value equal to what the mapping
> sends is a redundant no-op (for `model`, the bound model identifier), and any other is rejected pre-send with
> `provider_invalid_request`, including a value for a key the call does not send. `toolConfig` is managed
> member by member (§6) while `tool_choice` produces it: its `functionCallingConfig` member is the mapping's,
> and other members of an extras `toolConfig` merge. On a call that sets no `tool_choice`, an extras
> `toolConfig` goes out as written.

The `VALIDATED` sentence becomes: "it is reachable by sending `toolConfig` through extras on a call that sets
no `tool_choice`."

**Two spellings of a field name.** A new paragraph follows the managed root fields:

> Wherever this mapping matches an extras key against a Gemini request field, to route it to the root or to
> apply a managed-field rule, the field's snake_case proto name (`tool_config`, `max_output_tokens`) matches
> as its camelCase name does. Gemini parses the request as ProtoJSON, which accepts both. An extras key that
> names, in either spelling, a field the mapping is managing follows that field's rule, and the mapping sends
> the field once, under its camelCase name. Any other extras key goes out as the caller spelled it.

*Declared-field realizations* says the colliding extras key "is the **camelCase** wire name there". It gains
"or its snake_case proto name (`max_output_tokens`)". The rule also covers §8.3.5's managed fields and the
members of a `toolConfig` managed member by member.

ProtoJSON takes the last of two spellings of one field, or fails the parse where it can't do that. Without
this rule, an extras `max_output_tokens` goes out beside the mapping's `maxOutputTokens`, and one of the two
values wins with no error.

**`parallel_tool_calls`.** The *RuntimeConfig field mapping* gains: "`parallel_tool_calls`: Gemini has no
setting that limits the number of function calls in a response. On a call with tools, `false` is rejected
before sending with `provider_invalid_request`, and `true` sends nothing."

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
> A malformed `prompt_cache` or marker is still rejected before sending (§3, §6). Gemini's explicit cache, a
> `cachedContents` resource the caller creates and then references, is out of scope (§10).

In *Declared-field realizations*, "The mapping realizes no wire field for `prompt_cache`, so it manages none
for it" is replaced:

> `cacheControl`, the realization of `prompt_cache.automatic: false`, is a **conditionally managed,
> non-additive** field at the request root, under the rule §8.1.1 gives `prompt_cache_options`. While the
> mapping produces it, an extras `cacheControl` equal to the produced object is a redundant no-op, and any
> other is rejected pre-send with `provider_invalid_request` (§7). While `automatic` is not `false`, an extras
> `cacheControl` goes to the root as written.

`automatic: false` asks the provider not to cache on its own. Outside an explicit cache, all of Gemini's
caching is automatic, and `OFF` is the one control it offers. `prompt_cache` is a cost setting (§6), and the
cost `OFF` removes is the write. The reads it still allows return entries written earlier and don't change
the answer. The mapping uses the `generateContent` reference's spelling, `cacheControl` with `OFF`. Gemini's
caching guide writes `cache_control` with `"off"`, but its examples are for the Interactions API, a different
endpoint.

### llm-provider §8.3.1.2: tool errors on Gemini

"the mapping always wraps it as `{"result": <content>}`" becomes "the mapping wraps it as `{"result":
<content>}`, or as `{"error": <content>}` when the message's `is_error` is `true`, the key Gemini documents for
a function that failed". On receive, a `response` carrying an `error` key maps to a `tool` message with
`is_error: true`.

### llm-provider §8.3.5: the native path's managed fields

After the request shape:

> While the native path produces them, `responseMimeType` and `responseJsonSchema` are managed non-additive
> fields under `generationConfig`: an extras key of either name equal to the mapping's value is a redundant
> no-op, and a conflicting one is rejected pre-send with `provider_invalid_request`.

"the request MUST NOT include `responseMimeType` / `responseJsonSchema`" becomes "the mapping adds neither
`responseMimeType` nor `responseJsonSchema`; an extras key of either name goes out as written", matching
§8.2.5.

### observability §5.5.1: `is_error` on the record

`openarmature.llm.input.messages` serializes each message as `{role, content, tool_calls?, tool_call_id?}`. It
becomes `{role, content, tool_calls?, tool_call_id?, is_error?}`, with `is_error` present when it is `true`, so
the payload record shows what was sent. The Langfuse Generation's `input` parses the same attribute (§8.4.3) and
follows.

### Documentation

At acceptance, `docs/compatibility.md` records the vendor facts with their verification date:

- **Anthropic:**
  - `disable_parallel_tool_use` sits inside `tool_choice`; with `auto` it allows at most one tool call, and
    with `any` or `tool` exactly one.
  - `tool_result.is_error` is an optional boolean.
  - Text blocks carry no `signature`, and every thinking block carries one.
  - A `pause_turn` continues only with the paused response as the last message.
  - The `any` and `tool` tool choices return a 400 on Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5,
    Fable 5.1 and Mythos 5.1 whatever the thinking settings, and on every model under manual extended
    thinking. `auto` and `none` work on all of them.
  - A native schema needs `additionalProperties: false` on every object.
  - Consecutive same-role turns are combined.
- **OpenAI:** `parallel_tool_calls` defaults to `true`, and `false` allows zero or one tool call.
- **Gemini:**
  - `toolConfig`, `safetySettings` and `cachedContent` are top-level request fields.
  - A function response reports a failure under an `error` key.
  - Nothing limits parallel function calls.
  - `cacheControl` is a top-level request field. Its `mode: OFF` stops cache writes for the call and still
    allows cache reads. No request field turns implicit caching on or sets its lifetime. The caching guide's
    examples, for the Interactions API, write it `cache_control` with `"off"`.
  - From 2027-01-12, cache writes on Gemini 4 models cost 1.25 times the base input rate.
  - The request body is parsed as ProtoJSON, which accepts a field's snake_case proto name as well as its
    camelCase name.

Two facts are still to be checked before acceptance: whether Gemini 2.5 and 3 models accept `cacheControl`
(open question 4), and whether `generateContent` accepts snake_case field names. ProtoJSON requires it, but
Gemini's pages don't say so.

## Conformance test impact

Fixtures are written at acceptance. Numbers are assigned then. The existing directives cover every assertion
below (`expected_wire_request`, `expected.raises`, `attribute_parses_as_messages`), so the harness needs no new
directive.

**New, llm-provider:**

- §8.2 managed structural keys, on the pattern of 074: an extras `system` on a call with no system messages
  is rejected; an extras `tools` that differs from the call's is rejected; an extras `tool_choice` equal to the
  produced one is a no-op.
- §8.2 `output_config` on the native path: an extras `{effort: "low"}` merges; an extras `format` that differs
  is rejected; an extras `output_config` that is not an object is rejected; on a call without a
  `response_schema` an extras `output_config` goes out as written.
- `parallel_tool_calls: false`:
  - §8.1 sends `parallel_tool_calls: false`;
  - §8.2 sends `{"type": "auto", "disable_parallel_tool_use": true}` with no `tool_choice`,
    `{"type": "any", "disable_parallel_tool_use": true}` with `"required"`, and `{"type": "none"}` with `"none"`;
  - §8.3 rejects it before sending;
  - each mapping sends nothing for it on a call without tools.
- `is_error: true`:
  - §8.2 sends `tool_result.is_error: true`;
  - §8.3 sends `response: {"error": ...}`;
  - §8.1 sends the plain `tool` message;
  - `is_error` on a `user` message is rejected before sending.
- Unsigned thinking on §8.2:
  - a reply's `thinking` entry without a `signature` maps to an unsigned block;
  - an empty unsigned entry is left out;
  - an unsigned `ThinkingBlock` in a request is stripped.
- §8.3 routing:
  - an extras `toolConfig` with `VALIDATED` on a call with no `tool_choice` goes to the root;
  - an extras `safetySettings` goes to the root, and an extras `topK` goes under `generationConfig`;
  - with a `tool_choice` set, an extras `toolConfig` with a different `functionCallingConfig` is rejected, and
    one with another member merges;
  - an extras `systemInstruction` is rejected.
- §8.3.5: on a native call, an extras `responseMimeType` that differs is rejected; without a `response_schema`
  it goes out as written.
- §8.3 prompt caching:
  - `prompt_cache: {automatic: false}` sends `cacheControl: {"mode": "OFF"}` at the root;
  - `{automatic: false, ttl: "long"}` sends the same, with nothing for `ttl`;
  - with `automatic: false`, an extras `cacheControl` that differs is rejected;
  - without it, an extras `cacheControl` goes to the root as written.
- §8.3 snake_case keys:
  - an extras `max_output_tokens` that differs from the declared `max_tokens` is rejected;
  - with `automatic: false`, an extras `cache_control` equal to the produced object is a no-op, and the
    request carries `cacheControl` once;
  - an extras `safety_settings` goes to the root as written.

**New, observability:** a `tool` message with `is_error: true` appears with `is_error` in
`openarmature.llm.input.messages`.

**Changed:**

- Fixture 003's description says what its case tests.
- Fixture 115's description and header comment say Gemini has no caching field. Both are corrected. Its cases
  stand, since `automatic: true` still sends nothing.

Fixtures 109 and 118 already send two leading system messages.

## Versioning

MINOR. `is_error`, `parallel_tool_calls` and the member-by-member shape are additive. These changes are visible:

- **§8.3 extras that name a top-level request field now go to the root.** A caller who sent `toolConfig` or
  `safetySettings` through extras had it placed under `generationConfig`, where Gemini doesn't read it. The
  setting now takes effect.
- **§8.3 now rejects some extras before sending:** `model` other than the bound model, `contents`,
  `systemInstruction` and `tools`; a `toolConfig` whose `functionCallingConfig` conflicts with the call's
  `tool_choice`; a conflicting `responseMimeType` or `responseJsonSchema` on the native path; and a
  `cacheControl` that differs from the one `prompt_cache.automatic: false` produces.
- **§8.3 rejects `parallel_tool_calls: false`** on a call with tools.
- **§8.3 sends `cacheControl: {"mode": "OFF"}` for `prompt_cache.automatic: false`,** which sent nothing
  before. Such a call now stops writing to Gemini's cache.
- **§8.3 matches snake_case extras keys** as it does camelCase ones, for routing and for managed fields. One
  that conflicts with a managed field is now rejected before sending, where before it went out beside the
  mapping's key.
- **§8.2 no longer fails a reply over an unsigned `thinking` entry**, for an implementation that did.

The rest of §8.2 writes down what an implementation of the mapping already does: the managed structural keys,
`output_config` member by member, and the unsigned-block strip on send.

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
4. Gemini documents `cacheControl` with no list of models, and its examples use Gemini 4. If a Gemini 2.5 or 3
   model rejects the field, a call with `automatic: false` fails there, though §6 says a mapping that can't
   honor a well-formed `prompt_cache` does not reject it. Should the mapping then send `cacheControl` only to
   models that accept it? Whether older models accept it is to be checked before acceptance.

## Out of scope

- The coerced reply's shape, a caller's `tool_choice` ruling coercion out, and `output_content` on a block list.
  A separate proposal covers structured output with block-list content.
- Where Anthropic's `error.type` and `request_id` go, and statuses no table lists. They belong to the error
  model.
- How managed values compare as JSON, including an extras `null` for a key the call doesn't send.
- A signed Gemini thought block sent to Anthropic, which proposal 0128 left open.
- Gemini's explicit cache stays out of scope (§10), although `cachedContent` becomes reachable through extras.
