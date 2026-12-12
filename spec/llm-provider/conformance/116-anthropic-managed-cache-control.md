# 116: The Anthropic Top-Level `cache_control` Is Managed While Produced

Verifies llm-provider §8.2.1 *Prompt caching* (proposal 0129). `prompt_cache.automatic: true` realizes as the
top-level `cache_control`, a conditionally managed, non-additive field. While the mapping produces it, an
extras `cache_control` equal to it is a no-op, and a conflicting one is rejected before sending. While the
mapping produces none, the field is not managed, and an extras `cache_control` is sent as written.

**Spec sections exercised:**

- llm-provider §8.2.1 *Prompt caching*: the top-level `cache_control` is managed while the mapping produces
  it; while `automatic` is not `true`, an extras `cache_control` rides untouched.
- llm-provider §6 *Managed-field collision*, clause (b): a field realizing a declared field is managed only
  while the mapping produces it, including when the declared field is set but produces no key; a
  non-additive managed field takes an equal extras value as a no-op, judged by decoded-value deep equality,
  and rejects a conflicting one before sending.
- llm-provider §8.2.1 *Cache breakpoints*: the four-breakpoint limit counts marker entries, plus one only
  when `prompt_cache.automatic` is `true`, so an extras `cache_control` is not counted.
- llm-provider §7: `provider_invalid_request` at pre-send validation, with no request sent.

**Cases:**

1. `extras_cache_control_matching_produced_is_no_op`: `{automatic: true, ttl: "short"}` produces `{type:
   "ephemeral", ttl: "5m"}`, and an equal extras value is a no-op. The wire carries the field once.
2. `extras_cache_control_conflicting_with_produced_rejected_pre_send`: `{automatic: true}` produces `{type:
   "ephemeral"}`, and an extras `{type: "ephemeral", ttl: "1h"}` conflicts with it. The call raises
   `provider_invalid_request`, and no request is sent.
3. `no_prompt_cache_extras_cache_control_sent_verbatim`: with no `prompt_cache`, an extras `cache_control` is
   sent as written.
4. `automatic_false_extras_cache_control_sent_verbatim`: with `{automatic: false}`, the same.
5. `ttl_short_alone_extras_cache_control_sent_verbatim`: with `{ttl: "short"}` alone, the same, though the
   extras `ttl` is `"1h"`.
6. `extras_cache_control_not_counted_toward_limit`: with no `prompt_cache`, an extras `cache_control` and four
   markers that land are sent, the extras value as written beside the four marker entries.

**What passes:**

- Cases 1, 3, 4, 5 and 6 send exactly the bodies written, with one top-level `cache_control`.
- Case 2 raises `provider_invalid_request` with no request on the wire.

**What fails:**

- Rejecting an extras `cache_control` equal to the produced one, or sending it twice.
- Sending a conflicting extras value, letting it replace the produced one, or dropping it silently.
- Treating the field as managed while the mapping produces none, so that cases 3, 4 or 5 are rejected or their
  extras value is dropped or rewritten.
- Counting the extras `cache_control` toward the limit, so that case 6 is rejected.
