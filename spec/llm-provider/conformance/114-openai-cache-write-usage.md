# 114: OpenAI Reports Cache Writes in Usage

Verifies llm-provider §6 `usage` and §8.1.2 (proposal 0129). The §8.1 mapping reads
`usage.prompt_tokens_details.cache_write_tokens` into `usage.cache_creation_tokens`, with the same reported-zero
semantics as `cached_tokens`. Chat Completions usage does not split cache writes by lifetime, so
`usage.cache_creation_long_ttl_tokens` stays absent, even on a call that asked for the long class.

**Spec sections exercised:**

- llm-provider §6 `usage`: `cache_creation_tokens` is populated when the provider reports a cache-write count,
  and `cache_creation_long_ttl_tokens` is absent when the provider does not report writes by lifetime.
- llm-provider §8.1.2: `usage.cache_creation_tokens` from `prompt_tokens_details.cache_write_tokens`, and
  `usage.cache_creation_long_ttl_tokens` left absent.

**Cases:**

1. `cache_read_and_write_reported`: `prompt_tokens_details: {cached_tokens: 800, cache_write_tokens: 200}` gives
   `cached_tokens: 800` and `cache_creation_tokens: 200`, with `cache_creation_long_ttl_tokens` absent. The call
   sets `prompt_cache: {ttl: long}` and marks its system message.
2. `cache_write_tokens_reported_zero`: `cache_write_tokens: 0` gives `cache_creation_tokens: 0`, with
   `cache_creation_long_ttl_tokens` absent.

**What passes:**

- Each case's `Response.usage` has every value stated, and no `cache_creation_long_ttl_tokens`.

**What fails:**

- `cache_creation_tokens` left absent while the response reports `cache_write_tokens`.
- A reported `cache_write_tokens: 0` dropped, so `cache_creation_tokens` is absent instead of `0`.
- `prompt_tokens` changed from the reported count, for example by adding the cache counts to it.
- `cache_creation_long_ttl_tokens` populated, for example by counting the writes as long because the call asked
  for the long class.
