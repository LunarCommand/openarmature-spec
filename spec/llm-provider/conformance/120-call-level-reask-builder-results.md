# 120: The Reask Builder Returns a Correction, a Pair or No Re-Ask

Verifies llm-provider §7.1's three builder results (proposal 0130). A correction appends the attempt's output
and the correction, as before. A pair appends the builder's own `assistant` content in place of the output,
then its `user` content. No re-ask appends nothing, and the next attempt resends the working transcript as it
stands. A pair with empty `assistant` content fails the call with `provider_invalid_request`.

**Spec sections exercised:**

- llm-provider §7.1 *Adaptive extensions*: `reask`'s three results and the empty-`assistant` rule.
- llm-provider §7.1 *Per-attempt span emission*: `retry_reason` `reask` after a correction or a pair, and
  `structured_output_invalid` after no re-ask.
- llm-provider §7.1 *Two kinds of retry*: an output retry does not call `backoff`.
- conformance-adapter §5.11: `reask` with `assistant` and `no_reask_when`, `wire_requests`, `backoff_calls`
  and `llm_spans`.

**Cases:**

1. `pair_replaces_the_echoed_output`: attempt 1 appends `"[previous reply omitted]"` as the `assistant`
   message and `"Return only the JSON object."` as the `user` message. Attempt 0's output appears nowhere.
2. `cutoff_plain_retry_then_correction`: attempt 0 is cut off (`finish_reason` `"length"`), so attempt 1
   appends nothing. Attempt 1 lacks `age`, so attempt 2 appends attempt 1's output and
   `'Fix {"name":"Ed"}'`. The retries carry `retry_reason` `structured_output_invalid`, then `reask`, and
   `backoff` is never called.
3. `empty_pair_assistant_fails_the_call`: the pair's `assistant` content is `""`. The call raises
   `provider_invalid_request`, and one request is sent.

**What passes:**

- The appended messages, `retry_reason` values, request count and raised category above.

**What fails:**

- Case 1 appending attempt 0's output, or adding the pair to it rather than replacing it.
- Case 2 appending a pair after the cut-off attempt, or dropping the correction after attempt 1.
- Case 2 labeling attempt 1 `reask` or `transient`.
- Case 3 sending a second request, whether with an empty `assistant` turn or without one, or raising any
  category but `provider_invalid_request`.
