# 112: OpenAI Sends prompt_cache as prompt_cache_options

Verifies llm-provider §6 *Prompt caching* and §8.1.1 *Prompt caching* (proposal 0129). On the §8.1 mapping,
`prompt_cache` realizes as the request-body object `prompt_cache_options`. `automatic: false` sends
`mode: "explicit"` and `ttl: "short"` sends `ttl: "30m"`. `automatic: true` and `ttl: "long"` send nothing on
the request. The object is sent only when a subfield produces a key, and then with only those keys. A malformed
`ttl` or `automatic` is rejected before sending.

**Spec sections exercised:**

- llm-provider §6 *Prompt caching*: the TTL class table, and the pre-send rejection of a malformed `ttl` or
  `automatic`.
- llm-provider §8.1.1 *Prompt caching*: the `prompt_cache_options` table, and the rule that the object is
  sent only when it has a key.

**Cases:**

1. `automatic_false_ttl_short_sends_mode_and_ttl`: `{automatic: false, ttl: short}` sends
   `{mode: explicit, ttl: "30m"}`.
2. `ttl_short_alone_sends_ttl_only`: `{ttl: short}` sends `{ttl: "30m"}`, with no `mode`.
3. `automatic_false_ttl_long_sends_mode_only`: `{automatic: false, ttl: long}` sends `{mode: explicit}`, with
   no `ttl`.
4. `ttl_long_alone_sends_nothing`: `{ttl: long}` sends no `prompt_cache_options`.
5. `automatic_true_alone_sends_nothing`: `{automatic: true}` sends no `prompt_cache_options`.
6. `automatic_true_ttl_long_sends_nothing`: `{automatic: true, ttl: long}` sends no `prompt_cache_options`.
7. `automatic_true_ttl_short_sends_ttl_only`: `{automatic: true, ttl: short}` sends `{ttl: "30m"}`, with no
   `mode`.
8. `no_prompt_cache_sends_nothing`: a call with no `prompt_cache` sends no `prompt_cache_options`.
9. `ttl_medium_rejected_pre_send`: `{ttl: medium}` raises `provider_invalid_request`, and no request is sent.
10. `automatic_string_rejected_pre_send`: `{automatic: "true"}`, a string, raises `provider_invalid_request`,
    and no request is sent.

**What passes:**

- Cases 1 to 8 send the exact bodies shown, with `prompt_cache_options` as stated or absent.
- Cases 9 and 10 raise before sending.

**What fails:**

- `mode: "implicit"`, or an empty `prompt_cache_options`, sent for `automatic: true`.
- `ttl: "12h"` sent on the request for `ttl: "long"`.
- A `mode` key where `automatic` is unset or `true`, or a `ttl` key where `ttl` is unset or `long`.
- The declared name `prompt_cache` on the wire.
- Cases 9 and 10 sending a request, or dropping the malformed value and sending the rest.
