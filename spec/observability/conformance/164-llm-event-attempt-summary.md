# 164: The Terminal LLM Event's Attempt Summary

Verifies graph-engine §6's `attempts` field and observability §5.5's `openarmature.llm.retry_reason` (proposal
0131). The call's terminal typed event lists one record per attempt whose request was dispatched, in attempt
order, each with `attempt_index`, `retry_reason`, `finish_reason`, `error_category` and `usage`. A transient
attempt produced no response, so its `finish_reason` and `usage` are null. A plain call has one record, and a
call rejected before sending has none. When the call's outcome is an attempt's own, the last record's
`finish_reason`, `usage` and, on a failure, `error_category` equal the event's. When the call fails after its
last dispatched attempt, no record describes the failure, the last record keeps its attempt's own outcome, and
the event's response-side fields are null. An exception with a §7 category from the `reask` builder or the
`accept` hook ends the call with an `LlmFailedEvent` of that category. From attempt 1 on, each attempt's span
carries `retry_reason`, whatever the payload flag says.

**Spec sections exercised:**

- graph-engine §6: `attempts` on `LlmCompletionEvent` and `LlmFailedEvent`, its record fields, the empty list
  for a call rejected before any request was dispatched, the failure raised after the last dispatched
  attempt with its null response-side fields and the last dispatched attempt's `structured_output_path`, and
  the failure event for a builder or hook exception with a §7 category.
- observability §5.5: `openarmature.llm.retry_reason` on spans with `attempt_index` 1 or more, never on
  attempt 0, and not gated by `disable_provider_payload`.
- llm-provider §7.1: `retry_reason`'s values, and the span of the last sent attempt when a failure is raised
  before the next request, with no error category when that attempt had no failure of its own.
- observability §11: the duration and token usage of an attempt the terminal event does not report, from the
  implementation's record, and no duration sample for a failure that sent no request.
- conformance-adapter §5.5 (`contains_event`, `event_counts`), §5.8 (`metrics`), §5.10 (the `<path_X>` binding
  token) and §5.11 (`calls_llm.retry`, the raising `reask` and `accept` stand-ins, `llm_spans`).

**Cases:**

1. `reask_success_two_records`: attempt 0 lacks `age`, and the re-ask's attempt 1 succeeds. Two records:
   attempt 0 with `structured_output_invalid`, `finish_reason` `stop` and usage `{20, 6, 26}`, and attempt 1
   with `retry_reason` `reask` and a null `error_category`, agreeing with the event's `finish_reason` and
   `usage`. Payloads are off, and attempt 1's span carries `retry_reason` `reask`.
2. `exhausted_call_records_every_attempt`: both attempts lack `age`. The failure event has two
   `structured_output_invalid` records, and the last agrees with the event's own category, finish reason and
   usage `{44, 6, 50}`. Payloads are on, and attempt 1's span carries `retry_reason` `reask`.
3. `transient_attempt_has_no_response`: a 503, then a success. Attempt 0's record has `provider_unavailable`
   and a null `finish_reason` and `usage`. Attempt 1's record and span carry `retry_reason` `transient`.
4. `call_without_retry_has_one_record`: no call-level retry. One record with a null `retry_reason`, and no
   `retry_reason` on the span.
5. `call_rejected_before_sending_has_no_records`: a conflicting `response_format` in extras is rejected
   before sending with `provider_invalid_request`. `attempts` is `[]`.
6. `failure_after_last_attempt_has_no_record`: the builder returns a pair with empty `assistant` content
   after attempt 0. The call fails with `provider_invalid_request`, one request is sent, and `attempts` holds
   attempt 0's `structured_output_invalid` record alone. The event's `finish_reason` and `usage` are null,
   and attempt 0's span keeps `structured_output_invalid`.
7. `builder_exception_with_category_ends_with_failure_event`: the builder raises after attempt 0, and the
   stand-in's exception carries `provider_unavailable`. The call ends with an `LlmFailedEvent` of that
   category, its `finish_reason` and `usage` null, and `attempts` holds attempt 0's
   `structured_output_invalid` record alone. Attempt 0's span keeps `structured_output_invalid`, and the event's
   `structured_output_path` binds the same `<path_a>` token as the span's path attribute.
8. `hook_exception_on_valid_content_keeps_a_null_category`: attempt 0's object validates and the hook raises
   a `provider_unavailable` error. The `LlmFailedEvent` carries that category, and attempt 0's record has a
   null `error_category` beside its `finish_reason` and usage. Its span carries no error category. With
   metrics on, attempt 0 records token usage `{20, 9}` and a duration without `error.type`, and the failure
   records no duration.

Every case asserts its event's count, so a caught attempt that wrongly emits its own typed event fails.

**What passes:**

- The records, event fields, spans and event counts above.

**What fails:**

- `attempts` missing, or listing only the last attempt.
- A record for an attempt that dispatched no request, so case 5's list is not empty.
- A transient attempt's record carrying a `finish_reason` or `usage`.
- A `structured_output_invalid` record without its response's `finish_reason` and `usage`.
- In cases 6 to 8, a record describing the failure raised after attempt 0, or attempt 0's record or span
  taking that failure's category.
- In cases 7 and 8, no `LlmFailedEvent`, though the call raised a §7 category.
- In case 7, a null `structured_output_path` on the event, or one that differs from the span's.
- In case 8, a non-null category on attempt 0's record or span, though the attempt validated, or an
  `error.type` on its duration, or a duration sample for the failure.
- `retry_reason` on attempt 0's span, or missing from attempt 1's span in either payload posture.
- A record's `retry_reason` that differs from its span's.
