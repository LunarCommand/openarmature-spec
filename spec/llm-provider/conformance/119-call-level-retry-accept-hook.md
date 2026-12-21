# 119: The `accept` Hook Rejects Valid Content Inside the Retry Loop

Verifies llm-provider §7.1's `accept` hook and §7's third `structured_output_invalid` case (proposal 0130).
The hook runs on an attempt whose content validated against `response_schema`. A rejection fails the attempt
as `structured_output_invalid`, with the hook's description as `error_message`, verbatim, and the response's
`output_content`, `finish_reason` and `usage`. The `reask` builder, the classifier and the budget then apply
as they do to a schema violation. The hook applies only to a call with a `response_schema`.

Every mock response validates against the schema, so each failure comes from the hook. The `reask` template
interpolates only `{error_message}`, which for a rejection is fixed by the hook, so the correction is asserted
exactly. That exact match is what shows the implementation added no text to the description.

**Spec sections exercised:**

- llm-provider §7.1 *Adaptive extensions*: `accept`.
- llm-provider §7: `structured_output_invalid` for content the hook rejected, and its `error_message`.
- llm-provider §7.1 *Per-attempt span emission*: `retry_reason` `reask` after a rejection.
- conformance-adapter §5.11: `accept`, `reask`, `wire_requests`, `backoff_calls` and `llm_spans`;
  §5.12 and §5.13: `carries`, including the exact `error_message`.

**Cases:**

1. `rejection_then_acceptance`: the hook rejects attempt 0 and accepts attempt 1. Attempt 1 appends attempt
   0's output and `"Problem: age must be under 150. Return corrected JSON."`, the call returns attempt 1's
   object, and `backoff` is never called.
2. `every_attempt_rejected`: the hook rejects both attempts. The call raises `structured_output_invalid`
   with `error_message` `"age must be under 150"` and attempt 1's `output_content`, `finish_reason` and
   `usage`.
3. `rejection_without_builder_raises_at_once`: no builder and the default classifier. The rejection raises
   on attempt 0 with the same fields, and one request is sent.
4. `accept_without_response_schema_rejected`: no `response_schema`. The call raises
   `provider_invalid_request` and sends nothing.

**What passes:**

- The appended messages, raised fields, request counts, `backoff` calls and spans above.

**What fails:**

- A hook rejection treated as success, or as any category but `structured_output_invalid`.
- An `error_message` that differs from the hook's description in any character, such as a prefix naming the
  hook or a schema-violation report.
- `output_content`, `finish_reason` or `usage` taken from an earlier attempt, or left out.
- A second request in case 3, or any request in case 4.
- `backoff` called before the output retry in case 1.
- A retry after a rejection labeled `transient` or `structured_output_invalid`, since it appended a pair.
