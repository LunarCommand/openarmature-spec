# 115: Gemini Sends Nothing for Prompt Caching

Verifies llm-provider §8.3.1 *Prompt caching* (proposal 0129). Gemini caches implicitly and has no request
field to turn caching on or off or to give it a lifetime, so the §8.3 mapping sends nothing for `prompt_cache`
or for a `cache_breakpoint` marker. A request carrying them goes out as the same request without them. A
malformed setting is still rejected before sending, though Gemini would send nothing for it.

**Spec sections exercised:**

- llm-provider §8.3.1 *Prompt caching*: nothing is sent for `prompt_cache` or a marker, and a malformed one
  is still rejected before sending.
- llm-provider §3 *Cache breakpoints*: a marker with nowhere to land on the wire is not rejected, and a
  marker whose `ttl` is not `"short"` or `"long"` is rejected with `provider_invalid_request`.
- llm-provider §6 *Prompt caching*: a mapping that cannot honor a well-formed `prompt_cache` does not reject
  it, and a malformed `ttl` or `automatic` is rejected with `provider_invalid_request`.
- llm-provider §8.3.1.1: an empty signed text block is sent with its signature, marked or not.

**Cases:**

The fixture is a `calls:` document, so its cases are the entries of `calls`:

1. `calls[0]`: `prompt_cache: {automatic: true, ttl: "short"}`, which §8.1 and §8.2 would each send, and
   markers on the system message, a text block of the first `user` message, the `Tool`, and an empty signed
   text block in the `assistant` message.
2. `calls[1]`: the same request with no `prompt_cache` and no markers. `expected_wire_bytes_identical`
   compares its request bytes with those of `calls[0]`.
3. `calls[2]`: `prompt_cache: {ttl: "medium"}` raises `provider_invalid_request`, and no request is sent.
4. `calls[3]`: `prompt_cache: {automatic: "true"}`, a string, raises the same way.
5. `calls[4]`: a marker `{ttl: "medium"}` on a message raises the same way.

The two root mock responses serve `calls[0]` and `calls[1]` in order, and a call rejected before sending
consumes none. A request that `calls[2]`, `calls[3]` or `calls[4]` sends therefore finds no response, as under
the pre-send-reject convention (fixture 001's harness note).

**What passes:**

- `calls[0]` and `calls[1]` send byte-identical request bodies, and the empty signed block goes out as
  `{text: "", thoughtSignature: "sig-e"}`.
- `calls[2]`, `calls[3]` and `calls[4]` each raise `provider_invalid_request` with no request on the wire.

**What fails:**

- Any byte of `calls[0]`'s request that differs from `calls[1]`'s, such as a `cache_control` or
  `prompt_cache_options` key carried over from another mapping, or a field added for a marker.
- The marked empty signed block dropped, or sent without its signature.
- `calls[0]` rejected because Gemini cannot honor its `prompt_cache` or its markers.
- A malformed setting sent, or let through because Gemini sends nothing for it.
