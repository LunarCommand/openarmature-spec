# 108: The Anthropic `prompt_cache` Setting

Verifies llm-provider §8.2.1 *Prompt caching* (proposal 0129). `prompt_cache.automatic: true` sends the
top-level `cache_control: {type: "ephemeral", ttl?}`, with `ttl` `"5m"` for `short` and `"1h"` for `long`.
`automatic: false`, and a `ttl` with no `automatic: true`, send no top-level `cache_control`. A malformed
`ttl` or `automatic` is rejected before sending, and a `null` counts as absent.

**Spec sections exercised:**

- llm-provider §8.2.1 *Prompt caching*: `automatic: true` realizes as the top-level `cache_control`, its
  `ttl` the vendor value of `prompt_cache.ttl`; `automatic: false` and an absent `automatic` send none.
- llm-provider §6 *Prompt caching*: the `short` and `long` classes map to `"5m"` and `"1h"` on §8.2; a
  `ttl` that is not `"short"` or `"long"`, or an `automatic` that is not a boolean, is rejected with
  `provider_invalid_request`; a `null` subfield counts as absent.
- llm-provider §3 *Cache breakpoints*: a marker's `ttl` follows the same rule, and a marker whose `ttl` is
  `null` takes the call's `prompt_cache.ttl`.

**Cases:**

1. `automatic_true_sends_top_level_cache_control`: `{automatic: true}` sends `cache_control: {type:
   "ephemeral"}`.
2. `automatic_true_ttl_short_sends_5m`: with `ttl: "short"`, `{type: "ephemeral", ttl: "5m"}`.
3. `automatic_true_ttl_long_sends_1h`: with `ttl: "long"`, `{type: "ephemeral", ttl: "1h"}`.
4. `automatic_false_sends_no_top_level_cache_control`: `{automatic: false}` sends no `cache_control`.
5. `ttl_alone_sends_no_top_level_cache_control`: `{ttl: "long"}` alone sends no `cache_control`.
6. `prompt_cache_ttl_medium_rejected_pre_send`: `{ttl: "medium"}` raises `provider_invalid_request`, and no
   request is sent.
7. `marker_ttl_medium_on_text_block_rejected_pre_send`: a text block marked `{ttl: "medium"}` raises the same
   way.
8. `prompt_cache_automatic_string_rejected_pre_send`: `{automatic: "true"}`, a string, raises the same way.
9. `null_prompt_cache_ttl_counts_as_absent`: `{automatic: true, ttl: null}` is sent, with the top-level
   `cache_control` exactly `{type: "ephemeral"}`.
10. `null_marker_ttl_takes_call_ttl`: on a call with `prompt_cache: {ttl: "long"}`, a text block marked
    `{ttl: null}` is sent with `cache_control: {type: "ephemeral", ttl: "1h"}`, and no top-level
    `cache_control`.

**What passes:**

- Each sent request matches its exact body above.
- Cases 6, 7 and 8 raise `provider_invalid_request` with no request on the wire.

**What fails:**

- A top-level `cache_control` for `automatic: false` or for a `ttl` alone, or none for `automatic: true`.
- A `ttl` of `"short"` or `"long"` sent as written rather than as `"5m"` or `"1h"`, or a `ttl` sent when
  `prompt_cache.ttl` is absent or `null`.
- A malformed `ttl` or `automatic` sent to the provider, or dropped silently with the call still sent.
- A `null` `ttl` rejected, or sent as JSON `null`.
- A marker whose `ttl` is `null` sent with no `ttl`, rather than the call's `"1h"`.
