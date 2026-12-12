# 162: Langfuse Cache Usage Keys

Verifies observability §8.4.3's usage keys for cache reads and writes (proposal 0129). The Generation sends
its usage as `usageDetails`, never as the deprecated `usage`. Cache reads go to `input_cache_read`, cache
writes to `input_cache_creation`, and writes made with the `long` lifetime class to
`input_cache_creation_1h`. `input` leaves out the read and write counts, because Langfuse prices each key as
its own bucket. `total` is the provider's `total_tokens`. A key is omitted when its source counter is not
reported or when its subtraction comes out negative, and a reported zero is sent as `0`.

**Spec sections exercised:**

- observability §8.4.3: the `usageDetails` rows, the rule that the usage is never sent as `usage`, the
  omission rule for a not-reported counter and for a negative subtraction, and `total` as the provider's
  total.
- observability §5.5 and §5.5.3.1: the span's `openarmature.llm.usage.prompt_tokens` and its three cache
  attributes, among them `openarmature.llm.cache_creation.long_ttl.input_tokens`.
- llm-provider §8.1.2: `cached_tokens` and `cache_creation_tokens` from `prompt_tokens_details`, and no
  long-lifetime part.
- llm-provider §8.2.2: `prompt_tokens` as `input_tokens` plus both cache counters, the cache fields, and
  `cache_creation_long_ttl_tokens` from `cache_creation.ephemeral_1h_input_tokens`.
- conformance-adapter §5.5: the `mock_llm` mapping form with `mapping: anthropic`.

**Cases:**

1. `openai_read_and_write_leave_input`: `prompt_tokens` 1000, `cached_tokens` 600, `cache_write_tokens` 300
   and `completion_tokens` 5 give `{input: 100, input_cache_read: 600, input_cache_creation: 300, output: 5,
   total: 1005}`, with `input_cache_creation_1h` absent. The span carries `prompt_tokens` 1000, the read
   count 600 and the write count 300.
2. `openai_read_only_omits_creation`: `prompt_tokens` 1000 and `cached_tokens` 800 alone give `input` 200 and
   `input_cache_read` 800, with `input_cache_creation` absent.
3. `openai_prompt_tokens_not_reported_omits_input`: `prompt_tokens` not reported, `cached_tokens` 800,
   `completion_tokens` 5 and `total_tokens` 1005. `input` is absent, and `input_cache_read` 800, `output` 5
   and `total` 1005 are still sent.
4. `openai_negative_input_omitted`: `prompt_tokens` 100 and `cached_tokens` 800. `input` would be negative,
   so it is omitted, and `input_cache_read` is 800.
5. `openai_no_cache_counters_no_cache_keys`: no cache counters. The Generation sends `{input: 100, output: 5,
   total: 105}` and none of the three cache keys.
6. `openai_reported_zeros_kept`: `cached_tokens` 0 and `cache_write_tokens` 0 give `input_cache_read: 0` and
   `input_cache_creation: 0` beside `input: 100`, `output: 5` and `total: 105`.
7. `openai_long_ttl_request_not_split`: a call with `prompt_cache: {automatic: false, ttl: "long"}` and a
   marked system message, whose mock reports `prompt_tokens` 1000, `cache_write_tokens` 300 and
   `completion_tokens` 5, gives `{input: 700, input_cache_creation: 300, output: 5, total: 1005}`, with
   `input_cache_read` and `input_cache_creation_1h` absent.
8. `anthropic_long_lifetime_writes_get_own_key`: under `mapping: anthropic`, `input_tokens` 20,
   `cache_read_input_tokens` 1000 and `cache_creation_input_tokens` 500, split as 200 short and 300 long,
   with `output_tokens` 5, give `{input: 20, input_cache_read: 1000, input_cache_creation: 200,
   input_cache_creation_1h: 300, output: 5, total: 1525}`. The span carries `prompt_tokens` 1520, the read
   count 1000, the write count 500 and the long-lifetime count 300.
9. `anthropic_long_lifetime_writes_above_writes_omit_creation`: under `mapping: anthropic`, `input_tokens`
   20, `cache_read_input_tokens` 0 and `cache_creation_input_tokens` 300, with a `cache_creation` object
   reporting 500 long-lifetime writes, more than the writes. `input_cache_creation` would be negative, so it
   is omitted, and the Generation sends `{input: 20, input_cache_read: 0, input_cache_creation_1h: 500,
   output: 5, total: 325}`. The span carries `prompt_tokens` 320, the reported read count 0, the write count
   300 and the long-lifetime count 500.

Every case lists `usage` in the Generation's `absent_keys`. Every OpenAI case asserts
`openarmature.llm.cache_creation.long_ttl.input_tokens` absent from the span, and each case lists in
`usageDetails_absent_keys` the keys whose counts are not reported. Every case also lists
`input_cache_creation_5m`, a key Langfuse's Anthropic definitions also price, so the same writes sent under a
second key fail.

**What passes:**

- The Generation's usage is in `usageDetails`, and there is no `usage` field.
- `input` is `prompt_tokens` less the read and write counts, and each cache count has its own key.
- `input_cache_creation` is the write count less the long-lifetime part, and `input_cache_creation_1h` is the
  long-lifetime part, which only the Anthropic mapping reports.
- `total` is the provider's total in every case, including the Anthropic cases, where it is the derived
  `total_tokens`.
- A key whose count is not reported, or whose subtraction is negative, is missing, and the others are sent.

**What fails:**

- Sending the usage as `usage`, or as both fields (every case).
- Sending `prompt_tokens` as `input` with the cache counts left in it (cases 1, 2, 7, 8, 9).
- Leaving out a cache key whose count is reported (cases 1 to 4 and 6 to 9).
- Sending `input` from a not-reported `prompt_tokens`, as `0` for example (case 3), or as a negative number
  or `0` when the subtraction is negative (case 4).
- Sending a not-reported cache count as `0` or `null` (cases 2, 3, 4, 5, 7).
- Dropping a reported zero from the Generation (cases 6, 9) or from the span (case 9).
- Inferring a long-lifetime part from the request's `ttl: "long"` (case 7), or sending
  `input_cache_creation_1h` for any OpenAI call (cases 1 to 7).
- Summing the keys for `total` instead of sending the provider's total (cases 3, 4).
- Leaving the long-lifetime writes inside `input_cache_creation` (case 8), or sending a negative or `0`
  `input_cache_creation` when the long-lifetime part exceeds the writes (case 9).
- Sending the writes under a second key, such as `input_cache_creation_5m`, so Langfuse counts them twice
  (every case).
- A span missing `prompt_tokens` or a cache attribute (cases 1, 8, 9), or carrying
  `openarmature.llm.cache_creation.long_ttl.input_tokens` for an OpenAI call (cases 1 to 7).
