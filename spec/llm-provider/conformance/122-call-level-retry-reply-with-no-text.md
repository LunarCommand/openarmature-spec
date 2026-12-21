# 122: A Reply With No Text Gets a Plain Retry, Not a Re-Ask

Verifies llm-provider §7.1's rule that a `structured_output_invalid` failure whose reply has no text is not
re-asked (proposal 0130), on the path where a classifier still allows the retry. Attempt 0 is cut off with
empty content, so the failure's `output_content` is `""`. The `reask` builder is not invoked. The classifier
allows `structured_output_invalid`, so attempt 1 is an output retry that appends nothing: it takes the
schedule's first entry, does not call `backoff`, and carries `retry_reason` `structured_output_invalid`.

Fixture 101 covers the same rule without a classifier, where the failure raises at once.

**Spec sections exercised:**

- llm-provider §7.1 *Adaptive extensions*: no re-ask for a reply with no text.
- llm-provider §7.1 *Two kinds of retry*: a retry after `structured_output_invalid` is an output retry even
  when nothing is appended.
- llm-provider §7.1 *Per-attempt span emission*: `retry_reason` `structured_output_invalid` when the reply
  had no text and a classifier allowed it.
- llm-provider §3 *An empty response*.
- conformance-adapter §5.11: `reask`, `classifier`, `per_attempt_override`, `wire_requests`, `backoff_calls`,
  `on_retry_calls` and `llm_spans`.

**Cases:**

One call: attempt 0 returns `""` with `finish_reason` `"length"`, and attempt 1 returns a valid object.
Attempt 1 sends temperature 0.3 with nothing appended, `backoff` is never called, and `on_retry` is called
once, with 0.

**What passes:**

- The sampling, appended messages, `backoff` calls and spans above, and the mock's final response returned.
- The builder not being invoked, asserted as the named claim `reask_builder_not_invoked`.

**What fails:**

- An empty `assistant` turn appended, or the builder's correction appended without it.
- Attempt 1 at temperature 0.0, as an implementation that treats this retry as transient sends, or `backoff`
  called before it.
- Attempt 1 labeled `reask` or `transient`.

**Limits.** That the builder was not invoked is asserted as a named claim. An implementation that invoked it
and threw its result away would send the same requests.
