# 148 — Langfuse Generation `usageDetails` omits input on a not-reported `prompt_tokens`

Verifies observability §8.4.3's omit-on-not-reported guard for the bundled Langfuse observer's
`generation.usageDetails` usage map (per proposal 0101). The `Embedding` / `Retriever` observations'
`usageDetails` already omit a not-reported figure (fixtures 140 / 142). The `Generation`'s usage carried
**no** per-counter null guard before this proposal. §8.4.3 now omits each `generation.usageDetails` key
whose source counter is not reported.

Mock usage `{prompt_tokens: null, completion_tokens: 5, total_tokens: 15}` — the `{null, 5, 15}` record
of 0101 (malformed `prompt_tokens` nulled per llm-provider §7 *Malformed usage counter*). The wire
carries `prompt_tokens: null` directly (the post-nulling state); this fixture renders a null counter, it
does not test the wire-malformed → `null` mapping (sibling llm-provider fixture). This is a **successful**
completion — the guard is on the ordinary success mapping, distinct from the failed-Generation path
(fixture 123).

This is the fourth LLM usage surface (span, histogram, and budget are fixture 147); the fixture closes
the leak on it.

**Spec sections exercised:**

- observability §8.4.3: each `generation.usageDetails` key is omitted when its source counter is not
  reported, so the Langfuse usage map carries only the counters the provider reported.
- llm-provider §7 *Malformed usage counter* — a malformed counter is not reported (that counter is
  `null`); the others stand.

**Cases:**

1. `generation_usage_omits_input_when_prompt_tokens_null` — one LLM-calling node; Langfuse observer,
   `disable_provider_payload: false`. Mock usage `{null, 5, 15}`. Asserts
   `generation.usageDetails.output = 5` and `generation.usageDetails.total = 15`, and that the `input` key
   is absent (`usageDetails_absent_keys: [input]`, as fixture 140 asserts its omission), with the rest of
   the Generation (model, output, metadata, DEFAULT level) unaffected. In the names of the case's two
   predicates, "usage" is the token counts, which they read from `generation.usageDetails`.

**What passes:**

- `generation.usageDetails` carries `output` = 5 and `total` = 15 and **no** `input` key.
- Model, output, and metadata (`finish_reason`, `system`, `response_model`, `response_id`) emit
  unchanged.

**What fails:**

- `generation.usageDetails.input` present (e.g. `0`, or `null`-typed) — a mapping that did not adopt the §8.4.3
  omit-on-not-reported guard.
- `output` or `total` dropped, or the observation misrendered.
