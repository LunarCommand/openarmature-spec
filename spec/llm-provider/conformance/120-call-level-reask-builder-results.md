# 120: The Reask Builder Returns a Correction, a Pair or No Re-Ask

Verifies llm-provider §7.1's three builder results (proposal 0130). A correction appends the attempt's output
and the correction, as before. A pair appends the builder's own `assistant` content in place of the output,
then its `user` content, and later attempts carry it as appended. No re-ask appends nothing, and the next
attempt resends the working transcript as it stands. A pair with empty `assistant` content fails the call
with `provider_invalid_request`, sends no further request, and leaves attempt 0's span with its own category.
When the builder raises instead of returning, its exception propagates unchanged, no further request is sent,
and attempt 0's span keeps its own category.

**Spec sections exercised:**

- llm-provider §7.1 *Adaptive extensions*: `reask`'s three results, the accumulating transcript, the
  empty-`assistant` rule and an exception the builder raises.
- llm-provider §7.1 *Per-attempt span emission*: `retry_reason` `reask` after a correction or a pair,
  `structured_output_invalid` after no re-ask, and the span of the last sent attempt when a failure is raised
  before the next request.
- llm-provider §7.1 *Two kinds of retry*: an output retry does not call `backoff`, and `on_retry` fires only
  before a retry that is sent.
- conformance-adapter §5.11: `reask` with `assistant`, `no_reask_when` and `raises`, `wire_requests`,
  `backoff_calls`, `on_retry_calls` and `llm_spans`; §5.8: `raises` with `from_stand_in`.

**Cases:**

1. `pair_replaces_the_echoed_output`: attempts 0 and 1 fail. Attempt 1 appends `"[previous reply omitted]"`
   as the `assistant` message and `"Return only the JSON object."` as the `user` message. Attempt 2 carries
   that pair and appends the same pair again. Neither failed output appears in any request.
2. `cutoff_plain_retry_then_correction`: attempt 0 is cut off (`finish_reason` `"length"`), so attempt 1
   appends nothing. Attempt 1 lacks `age`, so attempt 2 appends attempt 1's output and
   `'Fix {"name":"Ed"}'`. The retries carry `retry_reason` `structured_output_invalid`, then `reask`.
3. `empty_pair_assistant_fails_the_call`: the pair's `assistant` content is `""`. The call raises
   `provider_invalid_request`, one request is sent, `on_retry` is never called, and attempt 0's span carries
   `structured_output_invalid`.
4. `builder_exception_propagates`: attempt 0 lacks `age` and the builder raises a `provider_unavailable`
   error. The call raises that same error, one request is sent, neither `on_retry` nor `backoff` is called,
   and attempt 0's span carries `structured_output_invalid`. The default classifier treats
   `provider_unavailable` as transient, so an implementation that passes the exception to its classifier
   retries.

In cases 1 and 2, `backoff` is never called and `on_retry` is called with 0 and 1.

**What passes:**

- The appended messages, `retry_reason` values, callback calls, spans, request counts, raised category and
  raised exception above.

**What fails:**

- Case 1 appending a failed output, adding the pair to it rather than replacing it, or rebuilding attempt
  2's transcript from the raw outputs.
- Case 2 appending a pair after the cut-off attempt, or dropping the correction after attempt 1.
- Case 2 labeling attempt 1 `reask` or `transient`.
- Case 3 sending a second request, whether with an empty `assistant` turn or without one, or raising any
  category but `provider_invalid_request`.
- Case 3 calling `on_retry`, or putting `provider_invalid_request` on attempt 0's span.
- Case 4 wrapping the builder's exception in another error or replacing it with a categorized one, falling
  back to a plain retry, calling `on_retry` before the builder, or calling `backoff`.
- Case 4 giving attempt 0's span any category but `structured_output_invalid`, such as the builder error's
  `provider_unavailable`.
