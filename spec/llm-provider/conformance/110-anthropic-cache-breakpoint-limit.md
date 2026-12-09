# 110: The Anthropic Breakpoint Limit

Verifies llm-provider §8.2.1 *Cache breakpoints* (proposal 0129). Anthropic accepts at most four breakpoints
per request, and automatic caching takes one of them. The mapping counts the `cache_control` entries it would
send for markers, plus one when `prompt_cache.automatic` is `true`, and rejects a count above four before
sending. Markers merged onto one
element count once, and a marker that lands nowhere counts zero and sends nothing.

**Spec sections exercised:**

- llm-provider §8.2.1 *Prompt caching* and *Cache breakpoints*: the four-breakpoint limit counts entries,
  not markers, and counts automatic caching as one; a request over the limit is rejected with
  `provider_invalid_request`, and one at the limit is sent with the top-level `cache_control` beside the
  marker entries, the call's `ttl` reaching both.
- llm-provider §3 *Cache breakpoints*: markers on one element make one breakpoint; a marker that lands
  nowhere sends nothing and the request is otherwise sent as the same request unmarked would be; the limit is
  the one other pre-send rejection a marker can cause.
- llm-provider §3.1.7: the signed empty text block is dropped, so its marker lands nowhere.

**Cases:**

The fixture is a `calls:` document, so its cases are the entries of `calls`:

1. `calls[0]`: markers on the `Tool`, the system message and two `user` messages, with no automatic caching.
   Four entries, so the request is sent, with the exact body written.
2. `calls[1]`: five markers that make four entries, since the last `user` message and its last block are both
   marked. The request is sent with one `cache_control` on that block.
3. `calls[2]`: four markers that land, plus a marked `assistant` message holding only a thinking block and a
   marked signed empty text block in another `assistant` message. The last two send nothing and do not count,
   so the request is sent. The thinking-only message follows an unmarked message, so a marker moved back onto
   the previous block would change the request.
4. `calls[3]`: the same request without those two markers. `expected_wire_bytes_identical` compares its
   request bytes with those of `calls[2]`.
5. `calls[4]`: three markers with `prompt_cache: {automatic: true, ttl: "short"}`. Three entries plus the
   top-level field make four, so the request is sent, with the top-level `cache_control` and each marker's
   carrying `ttl: "5m"`.
6. `calls[5]`: `calls[0]` with `prompt_cache: {automatic: true}`. Four entries plus the top-level field make
   five, so the call raises `provider_invalid_request`, and no request is sent.

The five root mock responses serve `calls[0]` to `calls[4]` in order, and a call rejected before sending
consumes none. A request that `calls[5]` sends therefore finds no response, as under the pre-send-reject
convention (fixture 001's harness note).

**What passes:**

- `calls[0]`, `calls[1]` and `calls[4]` send their exact bodies, and `calls[2]` and `calls[3]` each send one
  request, byte-identical to each other.
- `calls[5]` raises `provider_invalid_request` with no request on the wire.

**What fails:**

- Rejecting four markers without automatic caching, rejecting three markers with it, or letting four markers
  with automatic caching through.
- Dropping the top-level `cache_control` when markers are present, or a marker entry without the call's
  `ttl`.
- Counting markers rather than entries, so `calls[1]` or `calls[2]` is rejected.
- Two `cache_control` entries on the block `calls[1]` marks twice.
- A `cache_control` on the thinking block or on the block before it, the signed empty block sent with a
  `cache_control`, or any other byte of `calls[2]`'s request that differs from `calls[3]`'s.
