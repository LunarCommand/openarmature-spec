# 061: Call-Level Retry Applies the Override Schedule to Output Retries

Verifies llm-provider §7.1's `per_attempt_override` and *Two kinds of retry* (proposals 0095 and 0130). The
schedule applies to output retries, the retries after a `structured_output_invalid` attempt, and entry *j*
goes to the *j*-th of them. Attempt 0 uses the caller's base config. A transient retry takes no entry and
resends the previous attempt's request, and only a transient retry calls `backoff`. `on_retry` fires before
every retry.

**Spec sections exercised:**

- llm-provider §7.1 *Adaptive extensions*: `per_attempt_override`.
- llm-provider §7.1 *Two kinds of retry*: the schedule over output retries, a transient retry resending the
  previous request, and only a transient retry waiting.
- llm-provider §7.1 *Per-attempt span emission*: `retry_reason` `structured_output_invalid` for an output
  retry that appended nothing, and `transient` for a transient retry.
- conformance-adapter §5.11: `classifier`, `per_attempt_override`, `wire_requests`, `backoff_calls`,
  `on_retry_calls` and `llm_spans`.

**Cases:**

1. `schedule_applies_to_output_retries`: two schema failures, then success, under a classifier that allows
   `structured_output_invalid` and no `reask` builder. The attempts send temperatures 0.0, 0.3 and 0.6,
   nothing is appended, `backoff` is never called, `on_retry` is called with 0 and 1, and both retries
   carry `retry_reason` `structured_output_invalid`.
2. `transient_retry_resends_previous_request`: two 503s, then success, with the same schedule. Every attempt
   sends temperature 0.0, `backoff` and `on_retry` are each called with 0 and then 1, and both retries carry
   `retry_reason` `transient`.

The named claims `base_attempt_uses_caller_config` and `caller_config_unmutated` check that attempt 0 sends
the caller's `config` and that the caller's `config` is unchanged after the call. `n_attempts_emit_n_llm_spans`
checks one LLM span per attempt.

**What passes:**

- The sampling, appended messages, `backoff` and `on_retry` calls and spans above, and the mock's final
  response returned.

**What fails:**

- Case 1 sending 0.0 on a retry, or 0.6 on the first output retry.
- Case 2 sending 0.3 or 0.6 on a transient retry, as an implementation that indexes the schedule by retry
  number does.
- `backoff` called before an output retry in case 1, or with any index but the failed attempt's in case 2.
- `on_retry` skipped before the output retries in case 1, as an implementation that fires it only before a
  wait does.
- A retry in case 1 labeled `transient`, or one in case 2 labeled anything but `transient`.
- Attempt 0 carrying a `retry_reason`.
