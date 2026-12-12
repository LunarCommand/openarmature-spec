# 111: Anthropic Cache Usage

Verifies llm-provider §8.2.2's `usage` mapping (proposal 0129). Anthropic's `input_tokens` counts only the
tokens after the last cache breakpoint, so `prompt_tokens` adds the cache reads and writes to it. The two
cache counters map to `cached_tokens` and `cache_creation_tokens`, and the one-hour writes to
`cache_creation_long_ttl_tokens`. A cache counter that is missing or `null` adds nothing, and a malformed one
makes `prompt_tokens` and `total_tokens` not reported. On a stream the counts come from `message_start`, and a
`null` counter in `message_delta` replaces nothing.

**Spec sections exercised:**

- llm-provider §8.2.2 `usage`: `prompt_tokens` ← `input_tokens` + `cache_read_input_tokens` +
  `cache_creation_input_tokens`; `cached_tokens` and `cache_creation_tokens` from the two counters, `0` a
  reported zero; a `null` counter treated as not carried; `cache_creation_long_ttl_tokens` ←
  `cache_creation.ephemeral_1h_input_tokens`, absent when it or the `cache_creation` object is absent or
  `null`.
- llm-provider §6 `usage`: `prompt_tokens` counts every input token, cached and written included.
- llm-provider §7 *Malformed usage counter*: a derived `prompt_tokens` with a malformed cache counter is not
  reported, and neither is the total derived from it; a cache counter the response does not carry adds
  nothing.
- llm-provider §8.2.6: the merge keeps `message_start`'s `cache_creation` object, and a `null` counter in
  `message_delta`, `input_tokens` included, replaces nothing, in `raw` as well.

**Cases:**

Every case asserts all six `usage` fields, each by value or by absence.

1. `cache_counters_add_into_prompt_tokens`: `input_tokens: 20`, `cache_read_input_tokens: 1000` and
   `cache_creation_input_tokens: 500`, split 200 and 300 in `cache_creation`, give `prompt_tokens: 1520`,
   `total_tokens: 1525`, `cached_tokens: 1000`, `cache_creation_tokens: 500` and
   `cache_creation_long_ttl_tokens: 300`.
2. `no_cache_counters_prompt_tokens_is_input_tokens`: with no cache counters, `prompt_tokens` is 20, and the
   three cache fields are absent.
3. `null_cache_read_counter_not_carried`: `cache_read_input_tokens: null` gives `prompt_tokens: 520`,
   `total_tokens: 525`, no `cached_tokens` and `cache_creation_tokens: 500`. The object reports
   `ephemeral_1h_input_tokens: 0`, so `cache_creation_long_ttl_tokens` is a reported `0`.
4. `malformed_cache_counter_prompt_tokens_not_reported`: `cache_read_input_tokens: "1000"`, a string, leaves
   `prompt_tokens` and `total_tokens` not reported and `cached_tokens` absent, while `completion_tokens: 5`,
   `cache_creation_tokens: 500` and `cache_creation_long_ttl_tokens: 300` stand.
5. `no_cache_creation_object_long_ttl_absent`: with no `cache_creation` object,
   `cache_creation_long_ttl_tokens` is absent.
6. `null_cache_creation_object_long_ttl_absent`: with `cache_creation: null`, it is absent too.
7. `cache_creation_without_1h_count_long_ttl_absent`: with a `cache_creation` object that has no
   `ephemeral_1h_input_tokens`, it is absent as well, not `0`.
8. `streamed_usage_from_message_start`: `message_start` carries case 1's counts and object, and
   `message_delta` carries `output_tokens: 5`. The record equals case 1's.
9. `streamed_null_delta_counters_replace_nothing`: `message_delta` also carries `input_tokens: null` and
   `cache_read_input_tokens: null`. The record equals case 8's, and `raw.usage` keeps `message_start`'s
   counts with `output_tokens: 5`.

**What passes:**

- Each case's usage record as listed, with the absent fields absent.
- Case 9's `raw.usage` equal to the merged usage written.

**What fails:**

- `prompt_tokens`, and so `total_tokens`, taken from `input_tokens` alone when the response carries cache
  counters.
- A cache field left absent when its counter is present, a reported `0` dropped, or a missing or `null`
  counter reported as `0`.
- A `null` counter, or a missing one, that makes `prompt_tokens` not reported.
- A malformed counter coerced to a number, or `input_tokens` alone substituted for `prompt_tokens`, or the
  call raising because of the counter.
- `cache_creation_long_ttl_tokens` set when the `cache_creation` object is missing or `null`, or reports no
  one-hour count.
- On a stream, the `cache_creation` object lost in the merge, a `null` counter in `message_delta` replacing
  `message_start`'s count, or the `null` written into `raw`.
