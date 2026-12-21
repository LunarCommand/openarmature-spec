# 119: The `accept` Hook Rejects Valid Content Inside the Retry Loop

Verifies llm-provider §7.1's `accept` hook and §7's third `structured_output_invalid` case (proposal 0130).
The hook runs on an attempt whose content validated against `response_schema`, and on no other attempt. A
rejection fails the attempt as `structured_output_invalid`, with the hook's description as `error_message`,
verbatim, and the response's `output_content`, `finish_reason` and `usage`. The `reask` builder, the
classifier and the budget then apply as they do to a schema violation. Any string rejects, the empty string
included. The hook applies only to a call with a `response_schema`. An exception the hook raises propagates
unchanged and ends the call.

In cases 1 to 3, 7 and 8 every mock response validates against the schema, so each failure comes from the
hook. The `reask` template interpolates only `{error_message}`, which for a rejection is fixed by the hook, so
the correction is asserted exactly. That exact match is what shows the implementation added no text to the
description. Cases 5 and 6 give the hook an attempt it would reject but must never see.

**Spec sections exercised:**

- llm-provider §7.1 *Adaptive extensions*: `accept`, including the attempts it is not passed and an
  exception it raises.
- llm-provider §7: `structured_output_invalid` for content the hook rejected, and its `error_message`.
- llm-provider §7.1 *Per-attempt span emission*: `retry_reason` `reask` after a rejection.
- llm-provider §7.1 *Two kinds of retry*: `on_retry` is not called when no further request is sent.
- conformance-adapter §5.11: `accept`, including `raises`, `reask`, `wire_requests`, `backoff_calls`,
  `on_retry_calls` and `llm_spans`; §5.8: `raises` with `from_stand_in`; §5.12 and §5.13: `carries`,
  including the exact `error_message`.

**Cases:**

1. `rejection_then_acceptance`: the hook rejects attempt 0 and accepts attempt 1. Attempt 1 appends attempt
   0's output and `"Problem: age must be under 150. Return corrected JSON."`, the call returns attempt 1's
   object, and `backoff` is never called.
2. `every_attempt_rejected`: the hook rejects both attempts, the second with `"age 180 is still too high"`.
   The call raises `structured_output_invalid` with that description and attempt 1's `output_content`,
   `finish_reason` and `usage`.
3. `rejection_without_builder_raises_at_once`: no builder and the default classifier. The rejection raises
   on attempt 0, and one request is sent.
4. `accept_without_response_schema_rejected`: no `response_schema`. The call raises
   `provider_invalid_request` and sends nothing.
5. `schema_failure_not_passed_to_hook`: attempt 0 lacks `age`. The call raises `structured_output_invalid`
   whose `error_message` reports the violation at `#/age`.
6. `tool_call_reply_not_passed_to_hook`: attempt 0 returns a tool call. The call returns it with `parsed`
   absent, and one request is sent.
7. `empty_description_rejects`: the hook returns `""`. The call raises `structured_output_invalid` with
   `error_message` `""`, and one request is sent.
8. `hook_exception_propagates`: attempt 0's object validates and the hook raises a `provider_unavailable`
   error. The call raises that same error, one request is sent, and neither `on_retry` nor `backoff` is
   called. A `reask` template is supplied, so an implementation that treats the exception as a rejection
   sends a second request. The default classifier treats `provider_unavailable` as transient, so one that
   passes the exception to its classifier retries. Attempt 0 had no failure of its own, so its span carries
   no error category.

**What passes:**

- The appended messages, raised fields, raised exception, responses, request counts, callback calls and
  spans above.

**What fails:**

- A hook rejection treated as success, or as any category but `structured_output_invalid`.
- An `error_message` that differs from the hook's description in any character, such as a prefix naming the
  hook or a schema-violation report.
- In case 2, the first rejection's description raised in place of the last.
- `output_content`, `finish_reason` or `usage` taken from an earlier attempt, or left out.
- The hook run before validation, so case 5 raises with the hook's description, or run on a tool-call reply,
  so case 6 raises or sends a second request.
- The empty string treated as acceptance, so case 7 returns attempt 0's object.
- A second request in case 3, or any request in case 4.
- `backoff` called before the output retry in case 1.
- A retry after a rejection labeled `transient` or `structured_output_invalid`, since it appended a pair.
- In case 8, the hook's exception wrapped in another error or replaced by a categorized one, treated as a
  rejection and re-asked, or retried, or `on_retry` or `backoff` called.
- In case 8, an error category on attempt 0's span, such as the hook error's `provider_unavailable`.
