# 166: A Retried Call's Generation Counts Every Attempt

Verifies observability §8.4.3 under call-level retry (proposal 0131). The call still renders as one Generation.
Its `usageDetails` counts every attempt the call dispatched: each key is the sum, over the terminal event's
`attempts`, of the value §8.4.3's rows give for that attempt's usage, with the omission and subtraction rules
applied to each attempt on its own. An attempt with a null usage contributes nothing, and a failed Generation
whose own category carries no response still carries earlier attempts' usage. When the call made more than
one attempt, `metadata.call_attempts` carries the attempt records, each with all five keys, ungated by the
payload flag. A single-attempt call omits it.

**Spec sections exercised:**

- observability §8.4.3: *Usage under call-level retry*, *The attempt summary*, the narrowed rule that a
  failed Generation of another category has `usageDetails` absent, the omitted negative subtraction, and the
  call-level retry paragraph, with `metadata.finish_reason` from the terminal event.
- observability §3.4: `call_attempts` as a key the Generation writes (fixture 028 covers its reservation).
- graph-engine §6: the `attempts` records the Generation renders.
- conformance-adapter §5.5 (`langfuse_trace`) and §5.11 (`calls_llm.retry`).

**Cases:**

1. `reask_sums_usage_and_carries_attempts`: attempt 0 reports 100 prompt tokens with 60 read from the cache
   and 10 completion tokens. The re-ask's attempt 1 reports 130 prompt tokens, no cache read, and 12
   completion tokens. `usageDetails` is `{input: 170, input_cache_read: 60, output: 22, total: 252}`, with no
   cache-creation key. `call_attempts` holds both records, and `metadata.finish_reason` is `stop`.
2. `transient_attempt_adds_nothing`: a 503, then a success with usage `{5, 1, 6}`. `usageDetails` is attempt
   1's alone, and `call_attempts` holds both records, attempt 0's with a null `usage` and `finish_reason`.
3. `single_attempt_call_omits_call_attempts`: no call-level retry. `usageDetails` is the one attempt's, and
   `call_attempts` is absent.
4. `failed_generation_carries_earlier_usage`: attempt 0 lacks `age` with usage `{20, 6, 26}`, and the re-ask's
   attempt 1 gets a 503. The `ERROR` Generation for `provider_unavailable` carries `usageDetails` `{input: 20,
   output: 6, total: 26}` and both records in `call_attempts`, and no `metadata.finish_reason`, since the
   failure event's is null.
5. `per_attempt_rules_differ_from_summing_first`: attempt 0 reports 50 prompt tokens with 80 read from the
   cache, and a total of 60. Attempt 1 reports 130 prompt tokens, 12 completion tokens and a total of 150.
   Attempt 0's `input` comes out negative and is left out, so `usageDetails` is `{input: 130,
   input_cache_read: 80, output: 22, total: 210}`.

Every case keeps the default payload posture, so `call_attempts` is shown to be ungated.

**What passes:**

- The `usageDetails`, absent keys, `call_attempts` and Generation fields above.

**What fails:**

- `usageDetails` taken from the last attempt alone: case 1 sends `input` 130 and no `input_cache_read`, and
  case 4 sends no `usageDetails`.
- The cache read subtracted from the summed `input` once instead of from attempt 0's `prompt_tokens`: case 5
  sends `input` 100. Cases 1 to 4 cannot tell the two apart.
- `input_cache_read` omitted because attempt 1 does not report it (cases 1 and 5).
- `total` computed as a sum of buckets rather than of the attempts' `total_tokens`: case 5 sends 232.
- `metadata.finish_reason` taken from an earlier attempt in case 4.
- A transient attempt contributing to `usageDetails`.
- `call_attempts` missing on a retried call, gated by the payload flag, or present on a single-attempt call.
