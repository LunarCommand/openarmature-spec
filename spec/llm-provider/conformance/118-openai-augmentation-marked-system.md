# 118: OpenAI Prompt Augmentation Leaves Marked System Messages Intact

Verifies llm-provider §8.1.5.1 *Marked system messages* and §8.1.1 *Cache breakpoints* (proposal 0129). When
the caller marked a system message, the prompt-augmentation fallback puts its schema directive in a system
message of its own, directly after the last marked system message. It never extends a marked system message or
comes before one, so the prefix each marked message caches is the one the caller built. The cases assert the
caller's messages by position with `expected_wire_request_at`, and never the directive's text.

**Spec sections exercised:**

- llm-provider §8.1.5.1 *Marked system messages*: the directive goes in its own system message directly after
  the last marked system message, and the caller's messages keep their order and form.
- llm-provider §8.1.5.1 steps 1 and 2: the fallback request carries no `response_format`.
- llm-provider §8.1.1 *Cache breakpoints*: a marked string-content system message goes out as a one-part array
  carrying its breakpoint.

**Cases:**

1. `marked_system_then_user_directive_follows_marked`, gated on `llm_prompt_augmentation_fallback`
   (conformance-adapter §5.17). A marked system message, then a user message. No `response_format` is sent,
   `messages[0]` is the marked message as a one-part array carrying its breakpoint, `messages[1]` is a system
   message, and `messages[2]` is the user message, so the directive's own system message sits directly after
   the marked one.
2. `marked_system_then_user_holds_on_either_path`, ungated, on the same inputs. `messages[0]` is the marked
   message as in case 1, which holds on the native path and on the fallback.
3. `unmarked_then_marked_system_directive_follows_marked`, gated like case 1. An unmarked system message, a
   marked one, then a user message. No `response_format` is sent, `messages[0]` is the unmarked message as its
   string, `messages[1]` the marked one as a one-part array, `messages[2]` a system message, and `messages[3]`
   the user message.
4. `unmarked_then_marked_system_holds_on_either_path`, ungated, on the same inputs. `messages[0]` and
   `messages[1]` as in case 3.
5. `marked_then_unmarked_system_directive_follows_marked`, gated like case 1. A marked system message, an
   unmarked one, then a user message. No `response_format` is sent, `messages[0]` is the marked message as a
   one-part array, `messages[1]` is a system message, `messages[2]` the unmarked message as its string, and
   `messages[3]` the user message, so the directive sits directly after the last marked system message, not
   after the last system message.
6. `marked_then_unmarked_system_holds_on_either_path`, ungated, on the same inputs. `messages[0]` as in case
   5.

In every case the mock's capability metadata says the server lacks `response_format`, the call passes a
`response_schema`, and the response parses to `{value: 42}` on either path.

**What passes:**

- Cases 1, 3 and 5 send no `response_format`, and the asserted messages sit at the stated positions, exactly as
  stated.
- Cases 2, 4 and 6 send the asserted messages exactly as stated, on either path.
- Every case returns `parsed: {value: 42}`.

**What fails:**

- The directive appended to the text of a marked system message, or put in a message before it.
- In case 3, the directive appended to the unmarked system message, or put between the unmarked and the
  marked one.
- In case 5, the directive put after the unmarked system message, the last system message, rather than
  directly after the marked one.
- The directive put anywhere but directly after the last marked system message, so the user message is not at
  the stated index.
- The directive sent in a message whose role is not `system`.
- The marked system message sent as a string, without its breakpoint, or with the directive in its part.
