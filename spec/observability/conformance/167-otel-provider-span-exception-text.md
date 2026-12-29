# 167: Exception text on a failed OTel provider span

Verifies observability §4.2, §5.5.4 and §5.5.5 (proposal 0132): the OTel observer's
`disable_provider_payload` covers a failed provider span's exception text, the span's status description is a
classification under every posture, and a message the flag permits is capped.

**Spec sections exercised:**

- §4.2 *Status mapping*: the exception event on a provider span, and *Failed provider spans*. A failed LLM,
  embedding or rerank span is `ERROR` and carries its error category as `openarmature.error.category` and as
  its status description. A failed tool span's description is its `error.type` value.
- §5.5.4 *Opt-out flags*: with the flag `true`, the exception event carries `exception.type` and neither
  `exception.message` nor `exception.stacktrace`, on each of the four provider spans and on each attempt's
  span. The flag does not reach a node span.
- §5.5.5 *Truncation contract*: a permitted `exception.message` or `exception.stacktrace` is capped by the OTel
  observer.
- §6 and §8.4: a failed provider span's exception text follows the OTel observer's own flag.
- conformance-adapter §5.8 (the `exception_event` span-entry key) and §5.17 (`requires_capability`).

**Capability:** `provider_span_exception_stacktrace`, defined in this fixture's header. Case 14 asserts that a
stack trace is capped. §4.2 makes attaching one a SHOULD, so the case is gated on the capability. Case 3 runs
the same inputs ungated and asserts everything else.

**Cases:**

1. `llm_failure_default_posture_withholds_exception_text`: a reply with a string where the schema wants an
   integer raises `structured_output_invalid` under the default posture.
2. `llm_failure_flag_false_carries_message`: the same failure with the flag `false`.
3. `llm_failure_flag_false_message_capped`: a 503 with a 102,400-byte message, the flag `false` and a 256-byte
   cap.
4. `embedding_failure_default_posture_withholds_exception_text`: a 503 from an embedding call.
5. `rerank_failure_default_posture_withholds_exception_text`: a 503 from a rerank call.
6. `tool_failure_default_posture_withholds_exception_text`: a tool that raises, under the default posture.
7. `tool_failure_flag_false_carries_message`: the same tool failure with the flag `false`.
8. `node_span_keeps_exception_message_under_default_posture`: a provider failure that leaves its node,
   asserted on both the node span and the LLM span.
9. `reasked_attempt_span_withholds_exception_text`: attempt 0 fails the schema and a re-ask succeeds.
10. `embedding_failure_flag_false_message_capped`: a 503 from an embedding call with a 102,400-byte message, the
    flag `false` and a 256-byte cap.
11. `rerank_failure_flag_false_message_capped`: the same for a rerank call.
12. `tool_failure_flag_false_message_capped`: a tool that raises a 400-byte message, the flag `false` and a
    256-byte cap.
13. `langfuse_flag_false_leaves_otel_span_gated`: a 503 with payload on in Langfuse and the OTel observer at its
    default.
14. `llm_failure_flag_false_stack_trace_capped`: case 3's failure, asserting the stack trace. Gated on the
    capability above.

**What passes:**

- Every failed provider span is `ERROR`. Its status description is the category, or on a tool span the
  `error.type` value (cases 6, 7 and 12). A tool span carries no category.
- Under the default posture, the provider span's exception event has a non-empty `exception.type` and no
  `exception.message` or `exception.stacktrace`.
- With the flag `false`, `exception.message` is present (cases 2 and 7) and truncated to the observer's cap
  (cases 3, 10, 11 and 12). A stack trace the implementation attaches is truncated too (case 14).
- The node span's exception event keeps `exception.message` under the default posture (case 8).
- In case 9 the call succeeds, attempt 0's span is `ERROR` with a gated exception event, and attempt 1's span
  is `OK` with no exception event and no category.
- In case 13 the Generation carries `error_message`, and the LLM span carries only the exception type.

**What fails:**

- The exception event keeps the message or the stack trace under the default posture, on any one of the four
  provider spans or on an attempt the call recovered from.
- The exception event is dropped instead of gated, or carries an empty `exception.type`.
- The status description carries the exception message, as it can on a tool span.
- A tool span carries an error category.
- With the flag `false`, any one of the four provider spans leaves the message out.
- A permitted message is exported past the cap on any one of the four provider spans, or cut inside a
  multi-byte character.
- An attached stack trace is exported past the cap, in an implementation with the capability.
- The OTel span follows the Langfuse observer's flag, or carries the message because either flag permits it.
- The flag also strips the node span's exception message.
