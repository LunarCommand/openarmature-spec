# 117: OpenAI Manages prompt_cache_options Only While It Produces It

Verifies llm-provider §6 *Managed-field collision*, clause (b), and §8.1.1 *Prompt caching* (proposal 0129).
`prompt_cache_options` is the wire realization of the declared `prompt_cache`, a conditionally managed,
non-additive field. While the mapping produces it, an equal extras value is a no-op and a conflicting one is
rejected before sending. While the mapping produces no `prompt_cache_options`, the field is not managed and an
extras value rides untouched. That holds when `prompt_cache` is absent and also when it is set to a value that
produces no key. `prompt_cache_key` is never managed.

**Spec sections exercised:**

- llm-provider §6 *Managed-field collision*: clause (b) manages a field only while the mapping produces it; the
  non-additive arm's no-op and pre-send rejection.
- llm-provider §8.1.1 *Prompt caching*: `prompt_cache_options` is conditionally managed and non-additive;
  `{automatic: true}` and `{ttl: long}` produce no key; `prompt_cache_key` rides untouched.

**Cases:**

1. `extras_equal_to_produced_is_no_op`: with `{automatic: false}`, an extras `prompt_cache_options:
   {mode: explicit}` equals the produced object. The request carries it once.
2. `extras_conflicting_with_produced_rejected_pre_send`: with `{automatic: false}`, an extras
   `prompt_cache_options: {mode: implicit}` conflicts with the produced `{mode: explicit}`. The call raises
   `provider_invalid_request`, and no request is sent.
3. `no_prompt_cache_extras_rides_untouched`: with no `prompt_cache`, an extras `prompt_cache_options:
   {mode: explicit, ttl: "30m"}` is sent verbatim.
4. `automatic_true_extras_rides_untouched`: with `{automatic: true}`, which produces no key, the same extras
   value is sent verbatim.
5. `ttl_long_extras_rides_untouched`: with `{ttl: long}`, which produces no key, the same extras value is sent
   verbatim.
6. `extras_prompt_cache_key_rides_untouched`: with `{automatic: false}`, an extras `prompt_cache_key:
   "tenant-42"` is sent verbatim beside the produced `prompt_cache_options: {mode: explicit}`.

**What passes:**

- Cases 1 and 3 to 6 send the exact bodies shown.
- Case 2 raises before sending.

**What fails:**

- Case 1 rejected, or the object sent twice.
- Case 2 sending a request, with either value winning or the extras value dropped.
- Cases 4 and 5 rejected, or the extras value dropped or changed, because `prompt_cache` is set. Clause (b)
  manages the field while the mapping produces it, not while the declared field is set.
- Case 3 rejected, or the extras value dropped or changed.
- Case 6 rejected, or `prompt_cache_key` dropped or merged into `prompt_cache_options`.
