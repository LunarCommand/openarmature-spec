# 113: OpenAI Sends Cache Breakpoints on Content Parts

Verifies llm-provider §3 *Cache breakpoints*, §3.1.1, §3.1.2, §4, §8.1.1 *Cache breakpoints* and §8.1.1.1
(proposals 0129 and 0134). On the §8.1 mapping a `cache_breakpoint` marker becomes `prompt_cache_breakpoint:
{mode: explicit}` on an OpenAI content part, with no `ttl` whatever lifetime class the marker or the call gives
it. A marked message with string content goes out as a one-part array. A marked message with a block list takes
the breakpoint on its last content part. Markers that land on one part make one breakpoint. Markers with no
content part to land on send nothing, and a malformed marker is rejected before sending, even on a `Tool`.

The fixture is a `calls:` document, so that its one `expected_wire_bytes_identical` group can compare the
request holding the markers that land nowhere with the same request without them. That check does not fix the
content form the spec leaves open for an assistant message with tool calls and no content.

**Spec sections exercised:**

- llm-provider §3 *Cache breakpoints*: where a message marker lands, markers on one element, a marker that lands
  nowhere, and a malformed marker.
- llm-provider §3.1.1, §3.1.2 and §4: the marker on a text block, an image block and a `Tool`.
- llm-provider §6 *Prompt caching*: on this mapping neither lifetime class is sent on a breakpoint, and the
  call's `short` is sent on the request.
- llm-provider §8.1.1 *Prompt caching*: `prompt_cache_options` on a request that also carries breakpoints.
- llm-provider §8.1.1 *Cache breakpoints*: no `ttl` on a breakpoint, the one-part array for a marked
  string-content message of every role, the last content part after the strip and the drop, tool calls not
  being content parts, the per-block parts of a marked assistant message, and no rejection for more than four
  breakpoints.
- llm-provider §8.1.1 role table: an unmarked assistant message joins its text blocks with no separator.
- llm-provider §8.1.1.1: a marked block's entry carries `prompt_cache_breakpoint`.

**Cases:**

- `calls[0]`: a user message with two marked text blocks and two marked image blocks. A marker with no `ttl` and
  a marker `{ttl: short}` each give `{mode: explicit}`, on both kinds of part.
- `calls[1]`: with `prompt_cache: {ttl: long}`, a marker with no `ttl` and a marker `{ttl: null}` each give
  `{mode: explicit}`. No `prompt_cache_options` is sent.
- `calls[2]`: marked string-content `system`, `user`, `assistant` and `tool` messages each go out as a one-part
  array carrying the breakpoint. The unmarked messages keep the string form.
- `calls[3]`: an assistant message with text blocks `"First part."` and `"Second part."`, the first marked,
  sends two text parts with the breakpoint on the first only.
- `calls[4]`: the same message unmarked sends `content: "First part.Second part."`.
- `calls[5]`: the same message marked as a whole sends two parts with the breakpoint on the second.
- `calls[6]`: a marked assistant message with one text block and two tool calls takes the breakpoint on its text
  part.
- `calls[7]`: a marked assistant message `[text "Result ready.", text "" signed]` takes the breakpoint on
  `"Result ready."`, since the drop removes the signed empty block.
- `calls[8]`: a marked assistant message `[text "Result ready.", thinking]` takes it on `"Result ready."`, since
  the strip removes the thinking block.
- `calls[9]`: a marked message whose last block is also marked sends one breakpoint on that part, with no `ttl`,
  with the message's marker `short` and the block's `long`, and the other way round.
- `calls[10]`: with no call `ttl`, a `short` marker merged with a marker that has none, and two markers with
  none, each give one `{mode: explicit}`.
- `calls[11]`: five markers on five parts are all sent, and the request is not rejected.
- `calls[12]` and `calls[13]`: `calls[12]` holds a marked tool-call-only assistant message with `content: ""`, a
  marked assistant message holding only a thinking block and tool calls, a marker on a `Tool`, and a marker on a
  signed empty text block followed by an unmarked text block. `calls[13]` is the same request without those
  markers. Both are sent, and their bytes are identical.
- `calls[14]`: on a call with `prompt_cache: {ttl: long}`, a message marked with no `ttl`, merged with its last
  block's `short` marker, sends one breakpoint with no `ttl`.
- `calls[15]`: with `prompt_cache: {automatic: false, ttl: short}`, the request carries `prompt_cache_options:
  {mode: explicit, ttl: "30m"}`. A marker with no `ttl` and a marker `{ttl: long}` each give `{mode: explicit}`.
- `calls[16]`: a call whose only marker sits on a `Tool`, with `{ttl: medium}`, raises
  `provider_invalid_request`, and no request is sent.

**What passes:**

- `calls[0]` to `calls[11]`, `calls[14]` and `calls[15]` send the exact bodies shown and return the mock's
  `Response`.
- `calls[12]` and `calls[13]` each send one request, and the two requests are byte-identical.
- `calls[16]` raises before sending.

**What fails:**

- A marker left off its part, put on another part, or sent as a second breakpoint on a part that already
  carries one.
- A `ttl` on any breakpoint, whether a vendor value such as `"30m"` or `"12h"` or a class name, and whether it
  comes from the marker (`calls[0]`, `[9]`, `[10]`, `[15]`) or the call (`calls[1]`, `[14]`, `[15]`).
- `calls[15]` sent without `prompt_cache_options`, or without its `ttl`, because the request carries
  breakpoints.
- A marked string-content message kept as a string, or an unmarked one sent as an array.
- A marked assistant message sent as one joined part, or the joined string using a separator.
- A request rejected, or a breakpoint dropped, because it carries more than four breakpoints.
- `calls[12]` rejected, or differing from `calls[13]` in any byte, such as a `prompt_cache_breakpoint` on a
  part or a tool, or the last assistant message sent as parts.
- `calls[16]` sending a request, or ignoring the malformed marker because a `Tool` marker sends nothing.
