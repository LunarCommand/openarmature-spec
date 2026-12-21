# 121: A Retry's Kind Decides What It Changes

Verifies llm-provider §7.1 *Two kinds of retry* on its worked example (proposal 0130). An output retry takes
the next schedule entry, appends what the builder returned, and does not call `backoff`. A transient retry
resends the previous attempt's request, the same merged configuration and the same working transcript, after
the loop calls `backoff` with the failed attempt's index.

**Spec sections exercised:**

- llm-provider §7.1 *Two kinds of retry*: the schedule counted over output retries, a transient retry
  resending the previous request, and only a transient retry calling `backoff`.
- llm-provider §7.1 *Backoff behavior*: `attempt_index` is the index of the attempt that failed.
- llm-provider §7.1 *Per-attempt span emission*: `retry_reason` from the prior attempt's failure.
- conformance-adapter §5.11: `per_attempt_override`, `reask`, `wire_requests`, `backoff_calls`,
  `on_retry_calls` and `llm_spans`.

**Cases:**

One call of four attempts: a 503, content missing `age`, a 503, then success.

- Attempt 1 resends attempt 0's request: temperature 0.0 and nothing appended.
- Attempt 2 is output retry 0: temperature 0.3, with attempt 1's output and `'Fix {"name":"Flo"}'` appended.
- Attempt 3 resends attempt 2's request: temperature 0.3 and the same pair.
- `backoff` is called with 0 and then 2, and `on_retry` with 0, 1 and 2.
- The retries carry `retry_reason` `transient`, `reask` and `transient`.

**What passes:**

- The sampling, appended messages, `backoff` calls and spans above, and the mock's final response returned.

**What fails:**

- Attempt 1 at temperature 0.3, or attempt 2 at 0.6, as an implementation that indexes the schedule by
  retry number sends.
- Attempt 3 at temperature 0.6 or 0.0, or with a second pair appended.
- `backoff` called before attempt 2, or with indexes other than 0 and 2.
- `on_retry` skipped before attempt 2, as an implementation that fires it only before a wait does.
- A `retry_reason` taken from the attempt's own outcome rather than the prior attempt's failure.
