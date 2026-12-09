# 109: Anthropic Cache Breakpoints

Verifies llm-provider §8.2.1 *Cache breakpoints* (proposal 0129). A `cache_breakpoint` marker realizes as
`cache_control: {type: "ephemeral", ttl?}` on the wire element it marks. A marked message takes it on the
last block of its wire content that can carry it, `tool_use` blocks included and thinking blocks skipped.
Markers that land on one element make one breakpoint with the longest lifetime class. A marked system
message turns `system` into one text block per system message. On the prompt-augmentation fallback, the
directive stays out of every element the caller marked.

**Spec sections exercised:**

- llm-provider §8.2.1 *Cache breakpoints*: where `cache_control` goes for a `Tool`, a text or image block, a
  `user` or `assistant` message, a `tool` message and a `system` message; a marked message's wire content and
  its last block that can carry a breakpoint; the `system` array form.
- llm-provider §8.2.1.1: a marked message with non-empty string content goes out as a one-block array, and an
  unmarked one keeps the string form; empty content adds no block.
- llm-provider §3 *Cache breakpoints*: a marker's class is its own `ttl`, else the call's; markers on one
  element make one breakpoint with the longest class, and none when none has one; a `null` marker is no
  marker.
- llm-provider §3.1.7: the signed empty text block is dropped before the marker lands.
- llm-provider §8.2.5.1: the prompt-augmentation directive never goes into a marked block or message; with a
  marked system message it goes in a block of its own after the caller's, and when it would go inside a
  marked message it goes in `system`.

**Cases:**

1. `markers_on_tool_system_user_message_and_text_block`: on a call with `prompt_cache: {ttl: "long"}`, the
   `Tool` and the system message, marked with no `ttl`, carry `ttl: "1h"`. A string-content `user` message
   and a text block, each marked `{ttl: "short"}`, carry `ttl: "5m"`. The marked `user` message is a
   one-block array, and the unmarked `assistant` message keeps its string.
2. `marker_on_tool_message`: a marked `tool` message's `tool_result` block carries `cache_control`.
3. `assistant_ending_in_thinking_block_marks_last_text_block`: a marked `assistant` message `[text, text,
   thinking]` takes the breakpoint on its second text block.
4. `assistant_ending_in_redacted_thinking_block_marks_last_text_block`: the same with a redacted-thinking
   block last.
5. `assistant_string_content_two_tool_calls_marks_second_tool_use`: a marked `assistant` message with string
   content and two tool calls takes the breakpoint on the second `tool_use` block.
6. `assistant_thinking_text_two_tool_calls_marks_second_tool_use`: the same with `[thinking, text]` content.
7. `tool_call_only_assistant_marks_second_tool_use`: a marked tool-call-only `assistant` message with
   `content: ""` takes it on the second `tool_use` block and sends no text block.
8. `user_text_then_image_marks_image_block`: a marked `user` message `[text, image]` takes it on the image
   block.
9. `assistant_signed_empty_text_dropped_marks_text_a`: a marked `assistant` message `[text "a", text ""
   signed]` takes it on `"a"`, since the drop removes the signed empty block.
10. `merged_message_short_block_long_gives_1h`: a message marked `short` whose last block is marked `long`
    sends one `cache_control` on that block, with `ttl: "1h"`.
11. `merged_message_long_block_short_gives_1h`: the message `long` and the block `short` give `ttl: "1h"`
    too.
12. `merged_short_and_no_class_gives_5m`: with no `prompt_cache`, a `short` marker merged with a marker that
    has no class gives `ttl: "5m"`.
13. `merged_no_class_markers_give_no_ttl`: two markers with no class give `{type: "ephemeral"}` alone.
14. `merged_no_class_and_short_with_call_long_gives_1h`: on a call with `prompt_cache: {ttl: "long"}`, a
    message marked with no `ttl` takes the call's class, so merged with its last block's `short` marker it
    gives `ttl: "1h"`.
15. `first_of_two_system_messages_marked_sends_two_blocks`: `system` is two text blocks, the first
    `"You are terse.\n\n"` with `cache_control` and the second `"Today is Monday."` alone.
16. `no_marked_system_message_keeps_system_string`: with only a `user` message marked, `system` is the joined
    string.
17. `null_system_marker_keeps_system_string`: a system message whose `cache_breakpoint` is `null` leaves
    `system` a string.
18. `prompt_augmentation_marked_system_message`: on the fallback, `system[0]` is exactly the marked block,
    text and `cache_control`, `system[1]` is a text block, and `messages` is exactly the caller's list.
19. `prompt_augmentation_marked_then_unmarked_system_message`: on the fallback, with a marked system message,
    an unmarked one and a `user` message, `system[0]` is exactly the marked block, `"You are terse.\n\n"`
    with `cache_control`, `system[1]` is exactly the unmarked block, and `messages` is exactly the caller's
    list, so the directive went after the caller's blocks.
20. `prompt_augmentation_marked_user_message`: on the fallback, the only message is a marked string-content
    `user` message, and `messages[0]` is exactly that message as a one-block array carrying `cache_control`.

No case carries more than four markers, so the breakpoint limit never applies. Cases 18 to 20 run for every
adapter. The mock's capability metadata says the model lacks native structured output, and the call passes
its own tool, so tool coercion is unavailable. Each asserts that the request carries no `output_config` and no
`tool_choice`, so neither the native path nor coercion ran. None asserts the directive's text, which is the
implementation's own; `expected_wire_request_at` reaches only the elements named above. Case 20 does not
assert where the directive went: a separate message after the marked one leaves the marked prefix intact,
which §8.2.5.1 allows.

**What passes:**

- Cases 1 to 17 send exactly the request bodies written.
- Cases 18 to 20 send the elements written at their paths, carry no `output_config` or `tool_choice`, and
  return `parsed: {value: 42}`.

**What fails:**

- A `cache_control` on the wrong element: on a thinking or redacted-thinking block, on the text block of a
  message with tool calls, on the first of two `tool_use` blocks, or on the signed empty block.
- A text block sent for empty `assistant` content, or the signed empty block sent at all.
- A marked string-content message sent as a string, or an unmarked one sent as an array.
- A marker without a `ttl` that ignores the call's `prompt_cache.ttl`, a marker's own `ttl` overridden by the
  call's, or a merge that compares the markers' own `ttl`s before giving a marker the call's class.
- Two `cache_control` entries for markers on one element, or a merged breakpoint that takes the shorter
  class, the block's class alone, or a class when no marker has one.
- `system` sent as one joined block when a system message is marked, block texts without the `"\n\n"`
  separator, `system` sent as an array when no system message is marked, or a `null` marker treated as a
  marker.
- On the fallback, the directive placed inside the marked system block, before it or between the caller's
  system blocks, added to the message list when a system message is marked, or put inside the marked `user`
  message.
