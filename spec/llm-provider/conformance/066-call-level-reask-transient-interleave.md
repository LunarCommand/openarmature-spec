# 066: A Transient Retry Inside a Re-Ask Loop Resends the Previous Request

Verifies llm-provider §7.1's handling of a transient failure interleaved in a reask-enabled loop with an
override schedule of `[0.3, 0.6]` (proposals 0095 and 0130). Attempt 0 returns JSON missing the required
`age`, which the `reask` builder makes retryable. Attempt 1, the first output retry, takes the schedule's
first entry (temperature 0.3) and carries attempt 0's corrective pair, but returns HTTP 503. Attempt 2 is a
transient retry: it resends attempt 1's request, the same temperature and the same accumulated transcript,
after the loop calls `backoff(1)`. It returns the corrected object, so the call succeeds.

The user corrections are asserted with `content_contains`, because the template interpolates the
implementation-defined `{error_message}`. The `assistant` output is asserted exactly.

**Spec sections exercised:**

- llm-provider §7.1 *Adaptive extensions*: `reask` makes `structured_output_invalid` retryable, and a
  transient retry appends no pair.
- llm-provider §7.1 *Two kinds of retry*: an output retry takes the next schedule entry, a transient retry
  resends the previous attempt's request, and only a transient retry calls `backoff`, with the failed
  attempt's index.
- llm-provider §7.1 *Per-attempt span emission*: `retry_reason` records the prior attempt's failure, so
  attempt 1 carries `reask` though it failed with a 503, and attempt 2 carries `transient`.
- conformance-adapter §5.11: `reask`, `per_attempt_override`, `wire_requests`, `backoff_calls` and
  `llm_spans`.

**Cases:**

One call: attempt 0 returns `{"name":"Eve"}`, attempt 1 returns HTTP 503, attempt 2 returns
`{"name":"Eve","age":50}`.

- Attempt 0 sends temperature 0.0 and the caller's messages.
- Attempt 1 sends temperature 0.3 and appends attempt 0's output and a correction containing `Fix` and
  `{"name":"Eve"}`.
- Attempt 2 sends temperature 0.3 and the same two appended messages.
- `backoff` is called once, with 1.
- Attempt 0 carries no `retry_reason`, attempt 1 carries `reask`, and attempt 2 carries `transient`.

The named claims check that the transient retry carries the accumulated transcript, that `retry_reason`
tells the two retries apart, that `reask` makes the failure retryable, that the caller's `messages` are
unchanged, and that three attempts emit three LLM spans.

**What passes:**

- The sampling, appended messages, `backoff` calls and spans above, and the corrected `parsed` value
  returned.

**What fails:**

- Attempt 2 at temperature 0.6, as an implementation that indexes the schedule by retry number sends, or at
  0.0, or with its appended messages differing from attempt 1's, such as a fresh pair for the 503.
- `backoff` called before attempt 1, which is an output retry, or with any index but 1.
- Attempt 1 labeled `transient`, or attempt 2 labeled `reask`.
- The 503 not retried, or the re-ask not made retryable, so the call raises.
