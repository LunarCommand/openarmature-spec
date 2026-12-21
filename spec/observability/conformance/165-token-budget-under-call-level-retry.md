# 165: The Token-Budget Signal Under Call-Level Retry

Verifies observability §5.5.15 and §7 under call-level retry (proposal 0131). Each attempt's span carries
`openarmature.llm.token_budget.exceeded` evaluated from that attempt's own usage. The WARNING record, the
Langfuse WARNING level and `token_budget_exceeded` flag, and the §11.2 token-budget instruments come once per
call, from the terminal typed event's usage. A call whose last attempt is within budget emits no WARNING record
and increments no counter. When the terminal event carries no usage, only the attempt spans carry an
evaluation. A WARNING record names the attempt it evaluated.

**Spec sections exercised:**

- observability §5.5.15: per-attempt span evaluation, the once-per-call surfaces, and the terminal event
  with no usage.
- observability §7: the token-budget WARNING record carries `openarmature.llm.attempt_index` and
  `openarmature.llm.retry_reason`.
- observability §8.4.3: the Langfuse level and `token_budget_exceeded` flag come from the last attempt, and
  the flag is absent when no bound is evaluable once per call.
- observability §11: the token-budget instruments once per call, each attempt's own token usage and
  duration, and no duration sample for a failure that sent no request.
- conformance-adapter §5.5 (`log_records`, `log_records_absent`, `langfuse_trace`), §5.8 (`metrics`), §5.11
  (`llm_spans`) and §5.17 (`requires_capability`).

**Capability:** `token_budget_warning_log_record`, defined in this fixture's header. Case 2 asserts the WARNING
record's presence, which §5.5.15 makes a SHOULD, so it is gated on the capability. Cases 1 and 3 assert the
record's absence, which holds for every implementation, so they are ungated.

**Cases:**

1. `earlier_attempt_over_last_attempt_within`: a total budget of 50. Attempt 0 is cut off with usage
   `{20, 64, 84}`, over the bound. The stand-in returns no re-ask for `length`, and attempt 1 returns usage
   `{20, 5, 25}`, within it. Attempt 0's span carries `exceeded` true and attempt 1's false. No WARNING record,
   a `DEFAULT` Langfuse level with `token_budget_exceeded` false, no exceeded counter, and one utilization
   observation of 0.5. Each attempt records its own token usage and duration.
2. `last_attempt_over_record_names_the_attempt` (gated): an input budget of 30. Attempt 0 reports 20 prompt
   tokens and attempt 1, the re-ask, 40. One WARNING record, carrying `attempt_index` 1 and `retry_reason`
   `reask`. Attempt 0's span carries `exceeded` false and attempt 1's true, and the Langfuse flag is true.
3. `failure_after_last_attempt_spans_only`: an input budget of 10. Attempt 0 reports 20 prompt tokens, and
   the builder's empty pair fails the call with `provider_invalid_request`. The failure event's `usage` is
   null, so there is no WARNING record, no `token_budget_exceeded` on the failed Generation and no
   token-budget instrument. Attempt 0's span still carries `exceeded` true. The failure sent no request of its
   own, so it adds no duration sample, and the metrics are attempt 0's token usage and duration alone.

**What passes:**

- The spans, events, log records, Langfuse fields and metrics above.

**What fails:**

- A WARNING record, a Langfuse WARNING level, a `true` flag or an exceeded counter for case 1, which went over
  only on an attempt the call recovered from.
- More than one utilization observation in case 1, or one taken from attempt 0.
- Every attempt's span evaluated from the terminal event, so case 1's attempt 0 reads false or case 2's
  attempt 0 reads true.
- In case 2, a WARNING record without `attempt_index` 1 and `retry_reason` `reask`, or one record per
  attempt.
- In case 3, a once-per-call evaluation from attempt 0's usage: a WARNING record, a flag or a token-budget
  instrument.
- In case 3, a duration sample for the empty-pair failure, which sent no request.
