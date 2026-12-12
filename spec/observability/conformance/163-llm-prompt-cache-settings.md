# 163: LLM Prompt-Cache Settings and Breakpoint Locators

Verifies observability §5.5.16 (proposal 0129): the LLM span records the call's `prompt_cache` settings and
where its `cache_breakpoint` markers sit, the Langfuse Generation carries the same values in
`modelParameters` and `metadata`, and graph-engine §6's `LlmCompletionEvent` and `LlmFailedEvent` carry
them as `prompt_cache` and `cache_breakpoints`. The usage counts show what a call's caching did; these show
what the caller asked for, which is what explains a miss. They are settings and positions, not payload, so
neither `disable_provider_payload` nor `disable_genai_semconv` gates them, and the marker itself never
appears in a payload.

**Spec sections exercised:**

- observability §5.5.16: the three span attributes, the locator forms and their order, message indices
  counted in the list as sent, a locator for a marker that lands nowhere, a malformed subfield left out, and
  neither opt-out flag gating them.
- observability §8.4.3: `modelParameters.prompt_cache_automatic`, `modelParameters.prompt_cache_ttl` and
  `metadata.cache_breakpoints`, each emitted only when its source is set, ungated by the payload flag, and
  carried by a failed Generation.
- observability §5.5.1 and §5.5.4: `openarmature.llm.input.messages` leaves the marker out, and
  `disable_genai_semconv` gates the §5.5.2 request parameters.
- observability §5.5.7 and graph-engine §6: `prompt_cache` and `cache_breakpoints` on both typed events,
  `input_messages` without the marker and as the list as sent, and, for a call rejected before sending, the
  caller's request without the malformed subfield.
- llm-provider §3, §4 and §6: the marker on a message, a block and a `Tool`, `prompt_cache` in the config,
  and the pre-send rejection of a malformed `ttl`.
- llm-provider §8.1.1, §8.1.3 and §8.1.5.1: a `Tool` marker sends nothing on OpenAI, an HTTP 400 maps to
  `provider_invalid_request`, and the fallback's directive goes directly after the last marked system
  message.
- conformance-adapter §5.1, §5.5, §5.10, §5.17 and §8.4: `calls_llm`'s `config` and `tools`, the `mock_llm`
  mapping form with `capabilities`, `typed_observers` with `contains_event`, `otel_observer`, `<any-string>`,
  the `llm_prompt_augmentation_fallback` gate, and `prompt_cache` as an exact position.

**Cases:**

1. `settings_and_locators_on_span_generation_and_event`: `prompt_cache: {automatic: false, ttl: "long"}`, a
   marked tool, a marked system message and a marked text block, with the payload flag at its default. The
   span carries `automatic: false`, `ttl: "long"` and `["tools[0]", "messages[0]",
   "messages[1].content[1]"]`. The Generation carries `prompt_cache_automatic: false` and
   `prompt_cache_ttl: "long"` in `modelParameters` and the same list in `metadata.cache_breakpoints`. The
   `LlmCompletionEvent` carries `prompt_cache: {automatic: false, ttl: "long"}` and the same list.
2. `ttl_alone_emits_ttl_only`: `prompt_cache: {ttl: "short"}` and no marker. Only the `ttl` attribute and
   `modelParameters.prompt_cache_ttl` are emitted, and the event's `prompt_cache` is exactly `{ttl:
   "short"}`, with `cache_breakpoints: []`.
3. `block_locator_before_its_message`: a marked first block of `messages[1]` and a marked `messages[1]` give
   `["messages[1].content[0]", "messages[1]"]` on the span and the event.
4. `no_settings_no_markers_emits_none`: no `prompt_cache` and no marker. The span carries none of the three
   attributes, the Generation none of the three fields, and the event carries `prompt_cache: {}` and
   `cache_breakpoints: []`.
5. `genai_semconv_flag_does_not_gate_cache_settings`: with `disable_genai_semconv: true`, a temperature,
   both settings and a marked message, the span carries all three attributes and no
   `gen_ai.request.temperature`.
6. `tool_only_marker_still_has_locator`: the only marker sits on a tool, which sends nothing on OpenAI
   (llm-provider fixture 113 covers the wire). The span and the event still carry `["tools[0]"]`.
7. `marker_left_out_of_payload`: with `disable_provider_payload: false`, a marked system message and a
   marked text block. Each message of the event's `input_messages` and of the span's
   `openarmature.llm.input.messages`, and each content block, has no `cache_breakpoint`. The event's
   `cache_breakpoints` and the span's locator attribute list both markers.
8. `http_400_failure_keeps_settings_and_locators`: a marked call whose mock returns HTTP 400 fails with
   `provider_invalid_request`. The error span, the failed Generation and the `LlmFailedEvent` carry the
   settings and the locator.
9. `pre_send_malformed_ttl_left_out_of_event`: `prompt_cache: {automatic: false, ttl: "medium"}` is rejected
   before sending, and the `LlmFailedEvent`'s `prompt_cache` is exactly `{automatic: false}`.
10. `prompt_augmentation_locators_count_directive_message`: gated on `llm_prompt_augmentation_fallback:
    true`. The mock lacks `response_format`, and the call passes a `response_schema`, a marked
    string-content system message and a marked string-content user message. The span and the
    `LlmCompletionEvent` carry `["messages[0]", "messages[2]"]`, and the event's `input_messages` is exactly
    the system message, a system message whose content is `<any-string>`, and the user message. The event's
    `structured_output_path` is `prompt_augmentation`.
11. `null_ttl_counts_as_absent`: `prompt_cache: {automatic: true, ttl: null}` and no marker. The `null` counts
    as absent, so only the `automatic` attribute and `modelParameters.prompt_cache_automatic` are emitted, and
    the event's `prompt_cache` is exactly `{automatic: true}`.

**What passes:**

- Each setting the call supplied appears on the span, in `modelParameters` and in the event's `prompt_cache`,
  and nothing appears for a setting it did not supply.
- Locators name each marked element, in the order the elements end in the request, with tools first and a
  message's marked blocks before the message.
- The values appear under the default payload flag, under `disable_genai_semconv: true`, and on a failed
  call.
- No message or block in either payload surface carries `cache_breakpoint`.
- On the prompt-augmentation path, message indices count the directive's message.

**What fails:**

- Gating the settings or locators on `disable_provider_payload` (cases 1, 8) or on `disable_genai_semconv`
  (case 5).
- Emitting an attribute or Langfuse field for a setting the call did not supply or supplied as `null` (cases
  2, 4, 11), or filling in a default in the event's `prompt_cache` (cases 2, 4, 9, 11).
- Leaving out a tool's locator, or the locator of a marker that sends nothing on the wire (cases 1, 6).
- Ordering a message's locator before its marked block's (case 3), or tools after messages (case 1).
- Carrying `cache_breakpoint` on a message or block in `input_messages` or `openarmature.llm.input.messages`
  (case 7).
- Dropping the settings or locators from the error span, the failed Generation or the `LlmFailedEvent`
  (case 8).
- Keeping the malformed `ttl` in the event's `prompt_cache`, or dropping the sound `automatic` with it
  (case 9).
- Counting message indices in the caller's list rather than the list as sent, or placing the directive
  anywhere but directly after the marked system message (case 10).

**Limits.** Case 9 asserts only the event, since whether a call rejected before sending gets an LLM span is
not settled (observability §5.5.16), as in fixture 161's pre-send case. Case 10 matches the directive's
content with `<any-string>`, since its text is the implementation's own. A marker's own `ttl` is not
recorded on any surface, so no case asserts one.
