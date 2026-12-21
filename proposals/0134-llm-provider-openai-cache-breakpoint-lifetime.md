# 0134: OpenAI Cache Breakpoints Carry No Lifetime

- **Status:** Accepted
- **Author:** Chris Colinsky
- **Created:** 2026-12-19
- **Accepted:** 2026-12-20
- **Targets:**
  - spec/llm-provider/spec.md: modifies §3 (*Markers on one element*: a mapping whose breakpoints take no
    lifetime sends the breakpoint without one); modifies §6 (*Prompt caching*: the §8.1 row of the lifetime
    class table); modifies §8.1.1 (a `prompt_cache_breakpoint` carries no `ttl`, and the `long` class has no
    wire form on this mapping).
  - spec/observability/spec.md: modifies §8.4.3 (*Usage keys*: why the short rate is the price of an OpenAI
    call that asks for the `long` class).
- **Related:** 0129, 0133

## Summary

On the OpenAI mapping (§8.1), a cache breakpoint marker sends `prompt_cache_breakpoint` with a `ttl` whenever
the marker or the call gives it a lifetime class. OpenAI's Chat Completions server rejects that `ttl` with a
400, so every such call fails. This proposal stops sending it. A breakpoint goes out as `{mode: "explicit"}`
alone. A breakpoint of the `short` class gets the same 30 minutes, because that is OpenAI's default today. A
caller who wants that lifetime pinned sets `prompt_cache: {ttl: "short"}`, which still goes on the request. The
`long` class has no wire form on Chat Completions and sends nothing there.

## Motivation

§8.1.1 gives a breakpoint `ttl: "30m"` for `short` and `"12h"` for `long`. OpenAI's two pages disagree on
whether Chat Completions takes either:

- The Chat Completions reference lists `ttl: optional "30m" or "12h"` on a content part's
  `prompt_cache_breakpoint`.
- The prompt-caching guide offers `"12h"` "in the Responses API", and its breakpoint `ttl` examples are
  Responses API requests.

Proposal 0129 followed the reference. The server follows the guide. Requests went to Chat Completions on
2026-12-17, on `gpt-5.6-luna`, `gpt-5.6-sol` and `gpt-5.6-terra`. All three reject a breakpoint's `ttl`:

| Sent | Result |
|---|---|
| A breakpoint of `{mode: "explicit"}`, on `system`, `user`, `assistant` and `tool` text parts | accepted |
| A breakpoint with `ttl: "30m"` or `ttl: "12h"` | 400, `Unknown parameter: 'messages[0].content[0].prompt_cache_breakpoint.ttl'` |
| `prompt_cache_options` with `ttl: "30m"`, with or without `mode: "explicit"` | accepted |
| `prompt_cache_options: {ttl: "12h"}` | 400, `Supported values are: '30m'` |

The Responses API accepted a breakpoint with either `ttl`, on `gpt-5.6-luna`.

Two kinds of call fail as a result: one with a breakpoint whose marker has a `ttl` of its own, and one that
sets `prompt_cache.ttl` and sends any breakpoint. A caller can't see the cause from the spec, which documents
both. Prompt caching changes what a call costs, never what the model answers (§3), so it shouldn't be what
makes the call fail. Fixture 113 asserts the rejected form, so a conforming implementation has to send it.

## Detailed design

### llm-provider §8.1.1: a breakpoint has no `ttl`

In *Cache breakpoints*, the first sentences, from "A cache breakpoint marker (§3) realizes as" through "and is
absent when the breakpoint has no class.", become:

> A cache breakpoint marker (§3) realizes as `prompt_cache_breakpoint: {mode: "explicit"}` on an OpenAI content
> part. The mapping MUST NOT send a `ttl` on it, whatever lifetime class the marker or the call gives the
> breakpoint (§3 *Markers on one element*, §6 *Prompt caching*), since Chat Completions rejects a request that
> carries one.

In *Prompt caching*, the sentences from "Chat Completions accepts only `"30m"` for the request-level `ttl`"
through "OpenAI's automatic breakpoint keeps its 30-minute default." become:

> Chat Completions accepts only `"30m"` for the request-level `ttl` and no `ttl` on a breakpoint. The request's
> `ttl` applies to every breakpoint, and it defaults to 30 minutes. So a breakpoint of the `short` class gets
> its lifetime without a field of its own. The `long` class has no wire form on this mapping: it sends nothing,
> on the request or on a breakpoint, and the entries the call writes get the 30-minute lifetime.

The `prompt_cache_options` table is unchanged. `ttl: "short"` still sends `ttl: "30m"` on the request, and
`ttl: "long"` still sends nothing there.

### llm-provider §6: the lifetime class table

The §8.1 row becomes:

| | `short` | `long` |
|---|---|---|
| §8.1 OpenAI | `"30m"` on the request, for `prompt_cache.ttl`; not sent on a breakpoint | (not sent) |

The sentence before the table ends "and each §8.X mapping sends the vendor value its class maps to:". It
becomes "and each §8.X mapping sends the vendor value its class maps to, where the vendor's request takes
one:".

§6 already covers a class a mapping can't honor: a mapping sends nothing for a setting its provider lacks, and
it MUST NOT reject the call. `long` on §8.1 is now such a case, as both classes are on §8.3.

### llm-provider §3: markers on one element

The rule that one breakpoint carries the longest class of its markers still holds on §8.2, which sends it. The
bullet gains two last sentences:

> The longest-class rule holds where the mapping's breakpoints take a lifetime. Where they take none, as on
> §8.1, the mapping MUST NOT send a lifetime on the breakpoint, whatever class the markers have.

### observability §8.4.3: the price of an OpenAI `long` call

*Usage keys* says an OpenAI call that writes with the `long` class is priced at the short rate because no key
the mapping could send would price it right. With no `long` form on the wire, the short rate is the right
price. The sentences from "An OpenAI call that writes with the `long` class" through the end of the paragraph
become:

> An OpenAI call that asks for the `long` class writes at OpenAI's 30-minute lifetime (llm-provider §8.1.1), so
> the short rate is its price. Chat Completions reports its writes without a lifetime split, and the mapping
> does not infer one from the request: llm-provider §6's usage fields carry what the provider reports.

The keys the Generation sends don't change.

### What stays the same

- A malformed `ttl`, on a marker or in `prompt_cache`, is still rejected before sending on every mapping (§3,
  §6).
- Where a breakpoint lands, and the one-part and per-block forms of a marked message, don't change.
- The span still records the caller's `prompt_cache` settings and where the markers sit (observability
  §5.5.16). It shows what the caller asked for, not what the mapping sent.

### Documentation

At acceptance, the OpenAI row of `docs/compatibility.md` says §8.1.1 follows the server, not the reference.

## Conformance test impact

No new fixture and no new directive. The changed cases compare the whole request body, so a `ttl` left on a
breakpoint fails them.

- **112** (`openai-prompt-cache-options`): the description of `automatic_false_ttl_long_sends_mode_only` says
  "The long class reaches the breakpoints only". It becomes "The long class has no wire form on this mapping".
  The case's assertions stand.
- **113** (`openai-cache-breakpoints`): the expected breakpoints in `calls[0]`, `[1]`, `[9]`, `[10]` and `[14]`
  become `{mode: explicit}`. Those calls themselves don't change, so each now checks that a class on the
  marker, on the call or on both puts no `ttl` on a breakpoint. `calls[9]`, `[10]` and `[14]` still check that
  two markers on one part make one breakpoint. A new call sets `prompt_cache: {automatic: false, ttl: "short"}`
  with a marker that has no `ttl` and a marker `{ttl: long}`. It checks that the request carries
  `prompt_cache_options: {mode: "explicit", ttl: "30m"}` while both breakpoints are `{mode: explicit}`. It is
  `calls[15]`, and the malformed-marker call, which has to come last, becomes `calls[16]`. The header comment,
  the call comments and the description are rewritten to match.
- **162** (`langfuse-cache-usage-keys`): the description of `openai_long_ttl_request_not_split` says the call's
  "breakpoint asks for the long lifetime". It becomes the caller that asks. The case asserts no request body, so
  its assertions stand.

Fixture 109 still covers the choice of the longest class and the call's class as a marker's default, on §8.2
(`merged_message_short_block_long_gives_1h` through `merged_no_class_and_short_with_call_long_gives_1h`).
Fixture 112's other cases cover the request-level field and don't change.

## Versioning

MINOR. One change is visible, on §8.1 only: a breakpoint no longer carries a `ttl`. Against OpenAI, a call that
carried one failed and now succeeds. A caller who asks for `long` gets a 30-minute lifetime on Chat
Completions, where the spec promised 12 hours and the server never gave it.

## Alternatives considered

- **Keep §8.1.1 and record the server's behavior in `docs/compatibility.md`.** The spec would keep requiring a
  request that OpenAI rejects, and a caller would have to learn from the compatibility page not to use a
  documented setting.
- **Stop sending only `"12h"`.** The server rejects the field itself, so `"30m"` fails the same way.
- **Reject the `long` class before sending on §8.1.** §6 forbids it. A config shared between providers would
  fail on OpenAI over a setting that only affects cost.
- **Send `prompt_cache_options.ttl: "30m"` when a marker is `short`.** A marker on one block would set a field
  for the whole request. A caller who wants that has `prompt_cache.ttl`.

## Open questions

None.

## Out of scope

- **A 12-hour lifetime on OpenAI.** Only the Responses API offers it, and §10 leaves that API out. If Chat
  Completions starts accepting a breakpoint `ttl`, as its reference already lists, a later proposal can send it
  again.
- **Models that reject both cache fields.** §8.1.1 already says the mapping sends what the caller asked for
  whatever the model, and that such a rejection maps by §8.1.3.
