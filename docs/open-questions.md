# Open questions backlog

Unresolved open questions surfaced in Accepted proposals. Captured here so
they don't get lost between releases, and so a future proposal drafting in
a related area can find prior discussion of the topic in one place.

This page does not list open questions from Draft proposals — those are
in-flight and get resolved during the acceptance pass. Once a proposal is
Accepted, any remaining Open Questions section migrates here.

**Status tags:**

- **still-relevant** — unresolved, still defers cleanly. Likely addressed by
  a follow-on proposal when signal accumulates.
- **resolved-by-acceptance** — the proposal's acceptance pass effectively
  decided the question (e.g., by picking one of two alternatives in the
  proposal text). Kept on the page for retrieval, marked as closed.
- **resolved-by-NNNN** — a *later* numbered proposal settled the question.
  Kept on the page for retrieval, marked as closed, with a pointer to the
  proposal that decided it.
- **inherited** — restates a constraint from an earlier proposal; not a
  novel question. Kept for cross-referencing only.
- **candidate-for-new-proposal** — signal has accumulated; this OQ should
  drive a new proposal.

**Grooming cadence:** trigger-based. The questions get classified here when
(a) a proposal is being drafted in a related area, (b) ~5 acceptance passes
have stacked since the last grooming, or (c) every 6 months as a fallback —
whichever fires first. This page is the load-bearing artifact; the cadence
is just "keep it not-too-stale."

---

## graph-engine

### 0010 — bounded drain timeout

- **Cancellation mechanism for an in-flight observer.**
  [resolved-by-acceptance] — the spec resolved this as "implementation-
  defined" with the constraint that "the hard deadline itself is not
  negotiable." Implementations document their cancellation mechanism
  (`task.cancel()` in Python, `AbortSignal` in TypeScript, refusing to
  hand the worker the next event once the deadline is within an
  observer's expected latency budget, etc.). The spec sets the
  behavioral contract; impls pick the how.
- **Summary shape across languages.**
  [resolved-by-acceptance] — the spec resolved this by mandating the
  minimum fields (`undelivered_count`, `timeout_reached`) and leaving
  the carrier shape (Python `dict`/dataclass, TypeScript object, etc.)
  to per-language ergonomics. Implementations MAY add richer fields.

### 0012 — completed event after edges

- **Existing fixture 014 sub-case for routing_error.**
  [resolved-by-acceptance] — proposal text resolved to "020 alone (keeps
  fixtures topical)." The decision is embedded in the conformance suite as
  fixture 020.
- **Edge_exception fixture coverage today.**
  [still-relevant] — the proposal noted a phase 6.1 investigation would
  potentially surface coverage gaps. Hasn't been swept since.

### 0054 — per-invocation event drain

- **Ambient-scope drain helper (implicit `invocation_id`).**
  [still-relevant] — v1 chose an explicit `invocation_id` parameter for
  `drain_events_for`; an ambient-scope helper that infers the current
  invocation can land later if ergonomics warrant. No signal accumulated.

## pipeline-utilities

### 0004 — middleware

- **Per-conditional-branch middleware.**
  [still-relevant] — deferred at acceptance; workaround documented
  (set a state marker at the routing node and branch on it inside per-node
  middleware). Revisit if real workflows surface that the workarounds don't
  cover. No signal accumulated yet.

### 0009 — per-instance fan-out resume

- **Does configurable batching also apply to subgraph-internal saves?**
  [still-relevant] — subgraph internals fire saves per §10.3 (unchanged from
  0008), and a long-running subgraph with many inner nodes could face
  similar volume concerns to fan-outs. Proposal explicitly scopes the §10.11.4
  batching knob to fan-out internals only for clarity; a follow-on can
  extend if signal demonstrates the need.
- **Should `fan_out_progress` be visible in the `list()` summary?**
  [still-relevant] — a user inspecting saved invocations might want to see
  "fan-out X is at instance 800 of 1000" without loading the full record.
  Lean was NOT-in-v2; add as a separate optimization if backends want richer
  summaries.
- **What happens if the graph topology changed between crash and resume
  (e.g., the user edited the fan-out's inner subgraph)?**
  [inherited] — restates 0008's "out of scope" declaration for
  resume-after-code-change. The resumed graph MUST be structurally
  identical to the original. Not a novel question; kept for cross-reference.

### 0011 — parallel branches

- **Branch ordering source.**
  [resolved-by-acceptance] — proposal's "lean" became the spec: insertion-
  order semantics mandated; implementations may use any equivalent shape
  (§11.1).
- **Cancellation precision under `fail_fast`.**
  [still-relevant] — when branch A fails under fail_fast, branches B and C
  are cancelled. If branch B's subgraph was mid-checkpoint-save, does the
  cancellation interact with checkpointing? Proposal noted "need to verify
  when both proposals are accepted." Both (0008 and 0011) are now Accepted;
  the verification hasn't been done. Revisit if a real workload surfaces an
  inconsistency.
- **Concurrency bound for parallel branches.**
  [still-relevant] — deferred at acceptance; M is small in practice. No
  signal accumulated.
- **Top-level timeout for parallel-branches node.**
  [still-relevant] — deferred at acceptance; users wrap with their own
  middleware or wait for a future timeout-middleware proposal.

### 0050 — retry and degradation primitives

- **Multiplicative retry-budget cap.**
  [still-relevant] — per-call and per-node retry budgets can compound
  multiplicatively; v1 leaves this uncapped and documents it in the
  common-mistakes list rather than enforcing a combined ceiling. Revisit
  if a real workload is bitten by the compounding.
- **Typed middleware-event variant.**
  [still-relevant] — retry / degradation emit a framework-emitted event in
  v1; a future proposal MAY promote it to a typed variant family (like the
  LLM / tool event variants) if accumulation warrants.

### 0068 — failure-isolation event structured cause chain

- **§6.1 retry classification stays single-level while §6.3 cause resolution
  walks the full chain.** [still-relevant] — 0068's §6.3 cause chain walks the
  entire cause chain (skipping all `node_exception` carriers) to derive the
  reported category, while §6.1's default retry classifier checks only the
  exception and its direct cause (single-level). The asymmetry is deliberate,
  not an oversight: retry's usual placement is the inner node body (≤1 wrap), so
  single-level suffices there, and having an *outer* retry (e.g. at an instance /
  branch placement) re-run an entire subgraph because of a deeply-nested
  transient is the wrong grain. After 0068, the failure-isolation *event* can
  report a nested originating cause that an outer retry at the same placement
  would not itself have retried — the event and the retry decision answer
  different questions. Revisit only if retry-at-a-non-node-placement-over-
  deeply-nested-carriers becomes a real workload need; the fix would be a shared
  "resolve actionable category through carriers" primitive used by both §6.1 and
  §6.3 (a §6.1 behavior change, its own proposal). 0065's acceptance already
  flagged the §6.1 nested-wrapper wording as a separate §6.1 concern; this
  records the post-0068 shape.

### 0074 — failure-isolation cause-chain catch

- **Richer §6.4 classification surface (predicates over the cause chain).**
  [still-relevant] — 0074's catch matches against a category set with a
  predicate escape hatch; a future proposal could promote a richer
  predicate-over-the-full-chain classification surface if usage
  accumulates. The category-set + escape hatch suffice for now.

### 0075 — parallel lightweight / conditional branches

- **"At least one branch must dispatch" guard.**
  [still-relevant] — an all-branches-skipped parallel node is a silent
  no-op in v1; a small additive follow-on (a node-level flag asserting at
  least one branch dispatches) can add the guard if workflows want it. Not
  a v1 concern.

## llm-provider

### 0019 — multi-provider wire-format extension

- **Numbering convention for §8 subsections.**
  [resolved-by-acceptance] — proposal text picked §8.1, §8.2, … nesting;
  the alternative (§8 → §8 OpenAI-compatible + §8.6+ Anthropic) was rejected
  in the acceptance pass.
- **Per-mapping section structure for §8.X.**
  [resolved-by-0026] — proposal 0026 locked the canonical §8.X template
  (Request mapping / Response mapping / Error mapping / Concurrency /
  Structured output) as a SHOULD-level recommendation, with allowance
  for sub-subsections and provider-specific top-level additions. When a
  §8.X proposal diverges, the proposal text SHOULD explain why so
  reviewers can confirm the divergence is structural rather than
  ergonomic. Shipped in spec v0.20.1.
- **What "Cross-language ambition" means in practice.**
  [still-relevant] — the §8 default placement rule says any mapping with
  multi-language ambition lives in spec. The first concrete test will be
  whether the spec maintainer accepts a new §8.X proposal on the grounds of
  "TypeScript port anticipated" or requires a concrete TypeScript
  implementation in flight. Lean was "former is fine"; worth clarifying in
  the first §8.X follow-on if reviewers push.
- **Byte-stable wire-mapping assertions across implementations.**
  [candidate-for-new-proposal] — the §8.X wire mappings are end-to-end
  tested via `expected_wire_request` captures (each impl compares against
  its language-native JSON shape). A future cross-impl conformance dimension
  could assert that the wire body produced by two implementations for the
  same spec input is byte-stable (similar in spirit to §10.11.1's
  exactly-once reducer invariants). Surfaced during 0025's implementation
  work as an observation that the matcher infrastructure is already in place
  — what's missing is the fixture shape that exercises cross-impl byte
  equality. Defer until a real cross-impl scenario surfaces; today this is
  single-impl territory (only the Python impl ships an §8.X mapping).
  Note: proposal 0047 (Accepted 2026-06-01) landed intra-impl byte
  stability, which is a distinct concern from this OQ's cross-impl framing
  — cross-impl byte equality remains deferred per the §5.5.1 caveat.

### 0024 — LLM span payload + GenAI semconv

No remaining open questions. Four questions raised during scope discussion
(payload default-off framing, request-parameter namespacing, tool-call
bundling, `gen_ai.system` override mechanism) were resolved during proposal
draft and are normative in spec text.

### 0025 — tool_choice

No remaining open questions. Two draft-time questions (force-specific shape:
discriminated-union vs flat; interaction with `finish_reason: "error"`
responses) were resolved in pre-PR review — discriminated-union shape kept
for extensibility; constraint-applies-to-request framing (response is what
the provider sent) is the spec's normative position without an explicit
response-side clause.

### 0032 — RuntimeConfig surface refinements

- **Null-skip rule location.**
  [resolved-by-acceptance] — placed in §6 (general declared-field
  semantics); future §8.X wire mappings inherit uniform null-skip behavior
  without re-derivation. The rule expresses what `None` / `undefined` means
  semantically, not how a specific wire format serializes it.
- **Range validation timing.**
  [resolved-by-acceptance] — deferred to the provider, surfaced via
  `provider_invalid_request`. Vendor ranges differ and the framework's job
  is to forward intent untouched.
- **Stop-field naming.**
  [resolved-by-acceptance] — declared field is `stop_sequences` matching
  the cross-vendor OpenTelemetry GenAI semconv and Anthropic / Gemini
  wire-key convention; the §8.1 OpenAI-compatible wire mapping translates
  to OpenAI's shorter request-body key `stop`.

### 0037 — Anthropic Messages wire-format mapping (§8.2)

- **Six design decisions resolved at draft.**
  [resolved-by-acceptance] — structured-output approach (native via
  `output_config.format` with tool-call-coercion and prompt-augmentation
  fallbacks); `max_tokens` required (pre-send rejection when absent);
  multiple `system` messages (concatenated with `\n\n` separator);
  extended-thinking treatment (§3.1 thinking + redacted-thinking blocks
  added as spec-level types with provider-bound round-trip signatures);
  prompt caching scope (out of scope for 0037); `tool` role round-trip
  (translates to/from `tool_result` content blocks per §8.2.1.2).

### 0038 — Google Gemini wire-format mapping (§8.3)

- **Gemini `seed` / `frequency_penalty` / `presence_penalty` support.**
  [resolved-by-acceptance] — verified against current Gemini
  `GenerationConfig`; §8.3.1 direct-maps all seven §6 declared fields (no
  `provider_invalid_request` for sampling fields, matching §8.1).
- **Full `finishReason` enum coverage.**
  [resolved-by-acceptance] — §8.3.2 maps `BLOCKLIST` /
  `PROHIBITED_CONTENT` / `SPII` to `content_filter`;
  `MALFORMED_FUNCTION_CALL` / `UNEXPECTED_TOOL_CALL` / `LANGUAGE` /
  `OTHER` to `"error"`; image-generation-only variants out of scope and
  fall to the `"error"` fallback.

### 0062 — LLM completion streaming

- **Direct node-body stream consumption.**
  [still-relevant] — v1 streaming is observer-only (token events on the
  event stream); a direct consumption mode (incremental parsing, early
  stop, an async-iterator return shape from `complete()`) is purely
  additive and deferred until a consumer needs it.
- **Tool-call argument delta token events.**
  [still-relevant] — v1 streams content and reasoning deltas only; the
  `delta_kind = "tool_call"` value is reserved for a follow-on that
  streams tool-call argument deltas.

### 0128: streaming wire mappings for Anthropic and Gemini

- **Where a streamed Gemini signature lands, and whether Gemini signs
  thought parts.** [still-relevant]: llm-provider §6's exception for
  Gemini signed parts covers every placement: on the first piece of a part,
  on the last non-empty piece, or on a trailing empty part. Google's
  documentation names only the trailing empty part for a stream, and does
  not describe a signed thought part. A live stream would settle both. If a
  signature only ever arrives on a trailing empty text part, the exception
  reduces to that one extra empty block, and the signed-thought rule stays
  as a guard.
- **How a mapping knows a signature is another provider's.**
  [still-relevant]: §3.1.7 requires a mapping to strip signatures produced
  by a different provider, but no record says which provider produced a
  block. A block's shape used to hint at it: only Anthropic signed thinking
  blocks and only Gemini signed text blocks. With a signed Gemini thought
  part the shapes overlap. Settling it, for example with a provider tag on
  a signed block, is a §3 change of its own.
- **What in an error shows that the provider rejected a content part.**
  [still-relevant]: llm-provider §8.1.3, §8.2.3 and §8.3.3 each map a
  content-part rejection to `provider_unsupported_content_block`, but none
  says what in the error body shows it: the message text, or a structured
  detail such as a field violation on a `parts` path. Fixtures 016, 039 and
  049 pin the rows with a message that names the rejected media. A signal
  checked against each vendor's error responses would make the rule
  testable beyond that.

### 0129: prompt caching across providers

- **Whether OpenAI shows several assistant text parts as it shows their
  joined text.** [still-relevant]: llm-provider §8.1.1 sends an `assistant`
  message on which a cache breakpoint lands as one text part per text block,
  and an unmarked one as their joined string. No OpenAI page says whether
  the model sees the two the same. If it does not, marking would change what
  the model reads, against §3's rule that a marker affects cost only. Two
  ways out, to be chosen only if a difference is shown: send every
  `assistant` message with a block list as parts, marked or not, at the cost
  of changing unmarked wire bytes and fixtures 043, 053 and 107; or revisit
  how a marked `assistant` message goes out.

### 0130: call-level retry refinements

- **Whether a rejection by the `accept` hook should say so.** [still-relevant]:
  a `structured_output_invalid` that llm-provider §7.1's `accept` hook raises
  carries the hook's description as `error_message`, and nothing else tells it
  apart from a schema violation. A field naming the rejection's source,
  `schema` or `accept`, would let a `reask` builder branch on it without
  reading the description's text. Neither the case behind proposal 0130 nor the
  observability mappings need it so far.
- **What the failure event carries when the builder or the hook raises.**
  [resolved-by-0131]: an exception with a §7 category from the `reask`
  builder or the `accept` hook ends the call with an `LlmFailedEvent` of that
  category (graph-engine §6), and its `attempts` end with the last dispatched
  attempt's own record. An attempt the hook raised on, having no failure of
  its own, carries no error category on its record or span (llm-provider
  §7.1). An exception without a §7 category emits no failure event. What that
  leaves open is under 0131 below.

## retrieval-provider

### 0059 — embedding provider

- **Tiered payload preview mode.**
  [still-relevant] — embedding payloads are all-or-nothing under
  `disable_provider_payload`; a future observability proposal MAY add a
  tiered preview (truncated input strings + first-N vector dimensions).
  Out of scope for 0059.
- **`gen_ai.operation.name` adoption.**
  [still-relevant] — not adopted in v1 (upstream Development); operation
  discrimination rides span name + provider. MAY be added in a follow-on
  when upstream reaches Stable, per the stable-only adoption policy.

### 0078 — Jina wire-format mapping

- **Widening `input_type`'s normative value space.**
  [resolved-by-0099] — the framing was wrong: recognition is **per-mapping,
  not protocol-level**. §2 already types `input_type` as an extensible string
  and already delegates the decision ("additional well-known values MAY be
  recognized by mappings whose backend supports them"), so no §2 change is
  needed for a mapping to accept `classification` / `clustering`. 0099
  exercised that for §8.4 Cohere, whose backend supports them uniformly.
  What survives is the reason a mapping may still decline: **model-dependent
  backend support**. Jina's `task` values differ across its embedding models
  (some accept `classification` but not `clustering`; some accept neither),
  and a provider is bound to a model identifier with no capability registry,
  so §8.2 keeps its closed set and its non-retrieval tasks continue to ride
  the extras bag — which works there because `task` is an *undeclared* key
  and is omitted when `input_type` is absent.

### Cross-cutting — `model` / `response_model` response-vs-event consistency

- **A provider that returns a malformed, absent, or empty-string model
  identifier is handled inconsistently between a response and its own typed
  event.** [candidate-for-new-proposal] — surfaced drafting 0100 / 0101, which
  scoped it out to keep the ancillary-figure rule clean; 0104 added the
  **empty-string** dimension by pinning that an empty-string `response_id` is
  absent (not present-as-`""`) — the parallel empty-string question for the
  non-nullable `model` / `response_model` is left to this same pass (does the
  bound-id fallback treat `""` as absent, the way `response_id` now does?).
  `EmbeddingResponse.model` / `RerankResponse.model` (retrieval §4 / §6) are
  **non-nullable**, with an established fallback to the bound model
  identifier where the provider returns none (§8.4). But the typed events
  carry a separately-declared `response_model` (graph-engine §6,
  `string | null`), and the OTel span sources `gen_ai.response.model` from
  it — so the response and its own event already disagree about whether the
  provider's returned model can be absent. llm-provider is worse: its §6
  `Response` declares **no** `response_model` at all, yet
  `LlmCompletionEvent.response_model` and `gen_ai.response.model` both exist
  and are sourced from `raw`. So a provider returning `model: 7` has no
  defined outcome on any of these surfaces. 0100 / 0101 pin the *usage* and
  *response_id* figures and deliberately leave `model` / `response_model` to
  a dedicated pass, because reconciling it means deciding whether the
  bound-id fallback applies to a *malformed* (not merely absent) value, and
  aligning the non-nullable response field with the nullable event field —
  a model-identity question, not a usage-figure one.

### Cross-cutting — should §7's payload enumeration generalize?

- **A type-malformed payload field outside the four enumerated invariants has
  no defined outcome.** [candidate-for-new-proposal] — surfaced drafting 0100,
  which deliberately declined to answer it. retrieval-provider §7 defines
  `provider_invalid_response` by a **closed list**: "missing required fields,
  or a violation of the capability's cross-impl invariants (embedding §4 —
  mismatched vector count, inconsistent dimensions; rerank §6 — out-of-range
  or duplicate `index`, more results than `top_k`)". A `relevance_score`
  returned as the string `"0.9"`, or an `index` as `"2"`, is neither missing
  nor an enumerated invariant violation — so nothing today forbids a tolerant
  implementation from coercing it, and nothing requires a strict one to raise.
  Two conforming implementations diverge.
  Evidence the general rule does not already exist: **0097 had to add a
  per-field raise rule** for a malformed `document` echo. If §7's enumeration
  were general, it would not have needed to.
  0100 pins the *ancillary* side (a malformed `usage` counter or `response_id`
  is not reported → absent, never a raise) and explicitly adds **no** payload
  obligation, precisely so this question is not smuggled into it. The payload
  side wants its own answer: generalize §7 to "any type-malformed payload
  field raises", field-by-field like 0097, or state that tolerant coercion is
  permitted. Whichever, it needs fixtures — today there are none for a
  type-malformed payload field outside the four invariants.

### Cross-cutting — extras key vs mapping-managed wire field

- **What happens when an extras-bag key collides with a wire field the
  mapping itself manages?** [resolved-by-0105] — 0105 added the general rule
  to llm-provider §6 (*Managed-field collision*, inherited by retrieval §10):
  posture **(a)** below — a managed field governs a colliding key, **merged**
  where list-shaped, **rejected pre-send** where a conflicting **non-additive**
  value — a scalar mode-switch or an object the mapping constructs wholesale (a
  matching value is a no-op); each §8.x mapping MUST enumerate its managed
  keys. It ratified 0099's `embedding_types` merge as an instance and declared
  the fail-loud `truncate` / `truncation` flags managed scalars (§8.1 / §8.2 /
  §8.4). Kept below for retrieval. Original framing (deferred by 0099, which
  pinned one instance and explicitly declined the general rule):
  llm-provider §6 says an *undeclared* field is forwarded to the wire body
  **untouched** and "MUST NOT translate, rename, or otherwise transform" it —
  but scopes that to what "the wire-format mapping (§8)" defines, and says
  nothing about a key the mapping also **manages**. Two conforming
  implementations can therefore diverge: one forwards untouched, one lets the
  mapping win, one silently drops the extra.
  0099 resolved the §8.4 Cohere `embedding_types` instance as an explicit,
  **mapping-local exception**: the mapping manages the key (it must request
  `"float"` for its own response consumer), so an extras-supplied value is
  *merged* with `"float"` rather than replacing it — an override would strip
  the very key the mapping reads and fail the call. The same shape recurs
  wherever a mapping manages a wire field and also advertises extras (§8.4's
  `truncate` / `input_type`, §8.2's `truncation` / `task`, §8.3's note that a
  server extending the wire "with its own `input_type`-style field" takes it
  through the bag — which proposal 0122 later settled: the extras container is
  addressable separately from the declared fields, so such a key IS expressible
  and the collision rule governs it).
  A general rule belongs in llm-provider §6 with an §8 pointer. Candidate
  postures: (a) a managed field always wins — a colliding extras key is
  merged where the field is list-shaped, else rejected pre-send; (b) extras
  always win (maximally transparent, but lets a caller break a mapping's own
  response consumer — exactly the failure 0099 prevented); (c) per-field,
  declared by each mapping (precise, but re-derived per vendor and leaves the
  default undefined). Auditing every §8.x mapping for managed-field-vs-extras
  interactions is most of the work.
- **Remaining follow-on (post-0105): the *declared-field-vs-extras* collision,
  and the `encoding_format` scalar.** [resolved-by-0108] — **Resolved:** 0108 settles the
  declared-field-vs-extras collision (`stop` / `stream` / Jina `task`) under a single
  general rule — a wire key realizing a declared field is a managed field *while
  producing it* (llm-provider §6 clause (b), inherited by retrieval §10), unifying it
  under 0105's merge/reject arms; the declared-field-absent escape hatch is preserved.
  `encoding_format` was separately resolved by 0106 (base64 output-encoding decode,
  retrieval §8.3). Original framing: 0105 added
  the general managed-field rule and enumerated the *managed-internal* keys
  across both capabilities (retrieval `embedding_types` merge + the §8.1 / §8.2 /
  §8.4 truncation-flag reject; llm-provider §8.1 structural `model` / `messages` /
  `tools` / `tool_choice`, §8.1.5 `response_format`, §8.1.6 `stream_options`
  reject). What it **deferred** is a structurally different collision: a wire key
  that **realizes a declared OA field** shadowed by an extras key of the wire
  name — **§8.2 Jina `task`** (from the declared `input_type`), llm **`stop`**
  (from `stop_sequences`), and llm **`stream`** (from `complete(stream=…)`). These
  are *not* the managed-internal-field rule (the caller has a declared way to set
  the field; the extras key uses the wire name); the design question — does the
  wire-name extras override the declared-field realization, or is it rejected /
  merged — needs its own pass and must be settled uniformly for all three, since
  they share the mechanism. Also open: **§8.3's `encoding_format`** (a scalar
  mode-switch structurally parallel to the reject arm — see the §8.3 base64 entry
  below, and the deferred output-encoding work; a reject-now would become a
  reject-then-reverse once base64 output support lands). Each needs a per-field
  decision.

### Cross-cutting — §8.3 `encoding_format: "base64"` advertised via extras

- **§8.3 advertises a knob that would break its own response consumer.**
  [resolved-by-0106] — surfaced auditing 0099. §8.3 says the mapping
  "does not send `encoding_format` by default (OpenAI's wire default is
  `\"float\"`); `\"base64\"` rides the extras-pass-through bag." Unlike 0099's
  `embedding_types` case this is *not* a managed-field collision — the key is
  undeclared and unmanaged, so it reaches the wire untouched exactly as
  llm-provider §6 requires. That is the problem: OpenAI then returns
  `data[].embedding` as base64 **strings**, which this mapping consumes as
  float vectors, blowing §4's dimensionality invariants and failing the call
  `provider_invalid_response`. So the sentence advertises a working knob that
  cannot work — the same false-promise shape 0099 purged from §8.4, and now
  the one left unpinned. Options: state that the mapping requires `float` and
  define what happens when `base64` is supplied (reject pre-send, or decode
  it), or stop advertising the knob. Needs a proposal either way, since it
  changes §8.3 behavior. **Resolved by 0106** (Accepted, v0.101.0): the consumer
  **decodes** it — `data[].embedding` is read by wire shape (number array →
  verbatim; base64 string → little-endian float32 decode; any other shape, or a
  malformed base64, → `provider_invalid_response`), `encoding_format` stays an
  unmanaged extras key (shape-driven, not a managed-field collision), and float
  stays the wire default.

### Cross-cutting — §8 embedding-mapping per-call input caps

- **Chunk-and-stitch when input exceeds the vendor per-call cap.**
  [resolved-by-0092] — surfaced drafting 0091 (Cohere embeddings).
  Cohere `/v2/embed` caps inputs at 96 per request, and 0091 specs mandatory
  client-side chunk-and-stitch for it (the §8.1 TEI rerank-chunking argument
  applied to embeddings, where each vector is independent of the others in its
  batch). But the other accepted embedding mappings — §8.1 TEI `/embed`, §8.2
  Jina, §8.3 OpenAI — do not address their own per-call input caps (OpenAI's
  ~2048-input limit, Jina's batch limits, TEI's `max-client-batch-size`), so a
  caller embedding more inputs than a mapping's cap has undefined behavior
  there. A follow-on could settle this uniformly — either a general §8 rule
  ("an embedding mapping MUST chunk-and-stitch when input exceeds the vendor
  per-call cap, preserving input order") or per-mapping additions — rather than
  each vendor mapping re-deriving it. 0091 closed only the Cohere instance;
  **proposal 0092 (Accepted, v0.87.0) added the general §8 *Batch chunking*
  rule** — every embedding mapping now chunk-and-stitches over its provider's
  documented per-call cap (TEI `max-client-batch-size`, OpenAI 2048, Cohere 96;
  Jina is cap-free), with the caps recorded in `docs/compatibility.md`.

## observability

### 0132: provider-span exception text under the payload flag

- **Whether the typed failure event should carry a stack trace.** [still-relevant]:
  with `disable_provider_payload` on, a provider span's exception event drops
  its stack trace, and the typed failure event carries the message but no trace.
  So a provider failure the node body catches has no surface that carries its
  stack trace under the default posture. Nobody has asked for one, and the flag
  can be turned off on the OTel observer.
- **Whether an attempt record should carry the attempt's exception message.**
  [still-relevant]: a call emits one terminal event, so an attempt that a retry
  follows has no failure event. With `disable_provider_payload` on, its message
  goes to the caller's `on_retry` callback, and for a structured-output failure
  to the `reask` builder, and to no event or backend. When the builder then
  raises, no further request is sent and `on_retry` does not fire either. The
  attempt's record in graph-engine §6's `attempts` carries the error category. A
  message there would also reach the Langfuse Generation's `call_attempts`, so
  it would need the payload flag.

### 0131: a retried call's attempts on the record

- **Whether an attempt record should carry the attempt's request settings.**
  [still-relevant]: graph-engine §6's `attempts` records carry each attempt's
  outcome and usage, not the settings its request was sent with, such as the
  temperature a `per_attempt_override` entry set. Each attempt's span already
  carries its request settings (0126), and the case behind proposal 0131 did
  not ask for them. They can be added later without breaking a reader.
- **Whether an attempt record should carry its latency.** [still-relevant]:
  `LlmCompletionEvent.latency_ms` does not say what it covers under call-level
  retry, `LlmFailedEvent.latency_ms` covers one attempt, and each attempt's
  span carries that attempt's duration. A per-attempt latency on the record
  would put every attempt's latency on the Langfuse Generation's
  `call_attempts`.
- **A callback exception without a §7 category.** [still-relevant]: when the
  `reask` builder or the `accept` hook raises an exception that carries no
  llm-provider §7 category, often a bug in the caller's own code, graph-engine
  §6 emits no failure event, so the call has no terminal event. Its Langfuse
  Generation is missing, and with it the cost of the attempts the call
  dispatched. The OTel spans keep each attempt's usage. Reporting such a
  failure on the event would need an event that can carry a failure outside
  the §7 categories.
- **A duration sample for a call rejected before sending.** [still-relevant]:
  observability §11 records no duration sample for a failure raised after a
  call's last dispatched attempt, because it sent no request. A call the
  implementation's pre-send validation rejects sends no request either, but
  §11 still names its `LlmFailedEvent` as the source of a failed call's
  duration sample. Proposal 0131 settled only the first case.

### 0126: structured-output failure completeness

- **Whether `tool_coercion` should join the diagnostic.** [still-relevant]: a
  synthetic tool's input schema is also a constraint, so a coerced call that
  fails may also mean it was not honored. It is excluded because the failure
  event's `finish_reason` for a coerced call is not defined: a coerced response
  stops with `tool_calls`, which graph-engine §6 says a `structured_output_invalid`
  failure never carries. No fixture asserts the `tool_coercion` path value
  either, since the observability mock presents an OpenAI-compatible provider.
- **Residual false positives.** [still-relevant]: Anthropic's `pause_turn` maps
  to a `finish_reason` of `"stop"`, and the event does not carry the raw stop
  reason, so a paused turn whose content is incomplete JSON meets the condition
  without the constraint having been dropped. Forwarded stop settings the
  exclusion does not name, such as a token-id stop list some OpenAI-compatible
  servers accept, are residual cases of the same kind.
- **`native_unenforced` has no fixture.** [resolved-by-0127]: forcing it depends on
  llm-provider §8.1.5's SHOULD to send `strict: false` for a schema outside strict
  mode, so a case could fail an implementation that conforms. 0127 gates observability
  161's native cases on the `llm_strict_native_schema` capability, and the cases
  gated on `false` assert the `native_unenforced` path.
- **Langfuse rendering of the path.** [still-relevant]: the path attribute has no
  §8.4 mapping. It is a classification rather than harvested content, so the
  exhaustive-mapping rule does not require one, and a Langfuse user loses only
  the inspection surface. Mapping it to `generation.metadata` is cheap if wanted.
- **Verify the vendor facts before accept.** [resolved-by-acceptance]: checked at
  accept against current documentation and SDK sources. OpenAI's SDK types define
  an optional `refusal` on the message and `delta.refusal` on stream chunks, its
  cookbook shows the Chat Completions `refusal` field in use, and its
  `finish_reason` has no refusal value. A refusal's own `finish_reason` is
  reported as `"stop"` by secondary sources only, which the rule does not depend
  on, since it maps to `content_filter` whatever OpenAI reports. OpenAI ties
  schema adherence to `strict: true`. Anthropic's capitalization caveat and
  Gemini's JSON Schema subset are as stated. The OpenTelemetry check corrected one
  claim: the span-specific `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT` reaches span
  events in the JavaScript SDK but not in the Python SDK, while the general
  `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` bounds the exception record in both when
  the span-specific variable is unset.
- **Content or tool calls beside a refusal.** [still-relevant]: OpenAI's SDK
  types make a message's `content`, `refusal` and `tool_calls` independent
  optional fields, and no documentation checked at accept shows a refusal
  beside either. If one occurred, the two paths would assemble it differently.
  Beside content, the atomic rule keeps only the refusal text, while a stream
  carries both as content deltas in arrival order. Beside tool calls, the
  atomic rule does not fire, so the content stays null, while a stream still
  assembles the refusal pieces as content. llm-provider §6's structural
  identity rule forbids that difference. Aligning the two waits on evidence
  that either case occurs.
- **Whether static detection of a missing native capability should be a MUST.**
  [candidate-for-new-proposal]: fixture 161's prompt-augmentation case reaches the
  fallback through llm-provider §8.1.5.1's static detection, which the spec states
  as a SHOULD, and llm-provider fixture 027 already treats it as required. It
  waits on a prior question: the fallback appends a schema directive the
  implementation writes, which sits uneasily with the charter's principle 7, *No
  built-in prompts*. Making the fallback mandatory would harden that tension
  before it is settled.
- **Whether a call rejected before sending gets an LLM span.** [still-relevant]:
  observability §5.5 requires "a span per LLM provider attempt", and a call
  rejected before any request is sent may or may not count as one. Fixture 161's
  pre-send case therefore asserts only the typed event's null path, and fixture
  163's pre-send case only the event's `prompt_cache`, since observability
  §5.5.16 leaves it open too. Settling it would let a fixture assert the path
  attribute's absence, and the cache-setting attributes, on that span too.
- **What an implementation does with a `$schema` it does not recognize.**
  [still-relevant]: llm-provider §5 reads a `response_schema` that declares no
  `$schema` as draft 2020-12, so that validation does not depend on the
  validator. A declared `$schema` the validator does not recognize, such as the
  `https` form of the draft-07 URI, is not covered. JSON Schema 2020-12 Core
  §8.1.2.1 makes that case implementation-defined, so one implementation can
  read the schema as 2020-12, ignoring a draft-07 keyword such as `dependencies`
  without notice, while another rejects it with `provider_invalid_request`.

### 0119 — error-message cap and reserved keys

- **The directive vocabulary has a systemic documentation gap, and 0119 patched
  only its edge.** [candidate-for-new-proposal] — 0119 documented five
  primitives that were used by fixtures and defined nowhere (`content_repeat`,
  `attribute_truncation`, `base64_data_synthetic`, `payload_byte_cap`, plus the
  new `message_repeat`).
  A sweep during drafting found at least fifteen more directive-shaped keys with
  no definition, among them `capture_as`, `expected_failure_isolation_event`,
  `no_spans_emitted`, `run_tool`, `recoverable_state` and `render_variables`.
  Several are expected-outcome assertions, the category where an adapter silently
  not implementing one turns a fixture green for the wrong reason. 0120 settled
  **where** a definition may live but deliberately left this population alone,
  since identifying which keys are genuinely directives needs the
  open-versus-closed vocabulary question it put out of scope. The node-level
  `calls_tool` block remains the sharpest instance: many fixtures declare it, and
  neither it nor any of its five sub-keys (`tool_name`, `tool_call_id`,
  `arguments`, `mock_tool`, `stores_result_in`) is defined anywhere, while two
  sections cite `mock_tool` as though one of them were.
- **Whether the error-message cap should be configurable separately from the
  attribute cap.** [still-relevant] — 0119 reuses the single per-observer cap on
  the grounds that one bound is easier to reason about than two. A caller wanting
  generous payload attributes and a tight bound on error text needs a second
  knob, which belongs to the proposal that has a caller asking for it.
- **Where truncation assertions belong in the directive vocabulary.**
  [resolved-by-acceptance] — `metadata_truncation` sits in §5.5 beside
  `metadata_absent`, its stated analogue, and `attribute_truncation` in §5.11
  beside `attributes_absent`. That mirrors the existing organization rather than
  reorganizing it, which a later pass may still want to do.
- **Structured payload channels have no truncation rule.** [candidate-for-new-proposal]
  — §5.5.5's two source-less values are both strings, so the algorithm applies
  unchanged. `embedding.output` (§8.4.5) is a third source-less payload channel
  and it is **not** covered: its vectors reach no OTel attribute, unlike the
  rerank output which §5.5.13 carries as `openarmature.rerank.results`, and it
  can be arbitrarily large. Extending the cap to it was drafted into 0119's
  accept and withdrawn, because §5.5.5 serializes, cuts at a code-point boundary
  and appends a marker, which would render a numeric array as a marker-bearing
  string and §8.4.5 defines no such shape. Closing this needs a defined
  rendering for a truncated structured value (drop trailing elements, or emit a
  count, or something else) rather than a scope extension, plus a fixture.
- **observability §8.7's Tool arm is normative but has no fixture.**
  [resolved-by-0125] — **closed by proposal 0125**, which added fixture
  160's sixth case. The arm now has coverage and all four of §8.7's
  counterparts are gated.

  Kept rather than deleted because the entry records a claim that was wrong
  twice. An earlier revision called the arm **blocked** on `calls_tool` and
  `mock_tool` being undefined in conformance-adapter §5; that was corrected in
  v0.118.1 after the Python implementation retracted its half. Those directives
  are still undefined and still tracked separately, but other fixtures rest
  on the vocabulary and fixture 098 case 2 already drove `mock_tool: {raises: ...}`
  into a Langfuse Tool observation, so it never blocked anything.

  This entry then predicted the arm would close "with the change that documents
  the `calls_tool` family". That was also wrong. 0125 closed it **without**
  touching that family, by setting the cap to §5.5.5's 256-byte minimum and
  carrying a literal message, precisely so the family could stay a separate
  question.

### 0125 — Tool arm and caller-set fixture coverage

- **Whether §8.4.2's caller set should be asserted on the Embedding and
  Retriever observation types too.** [candidate-for-new-proposal] — the row says
  the caller-supplied metadata set reaches EVERY Observation. Fixture 027 pins
  that on Span and Generation, and 0125 added the Tool one. **Embedding** and
  **Retriever** remain unpinned by any fixture. Neither has been observed to
  fail, and asserting them is a broader sweep than 0125 took on, but the
  asymmetry is now two types rather than three and is worth closing in one pass
  rather than one type per defect report.
- **Whether the low-cap route should become the house pattern for
  oversized-message cases.** [candidate-for-new-proposal] — fixture 160's Tool
  case sets the cap to §5.5.5's 256-byte minimum and carries a short literal
  message, because `message_repeat` does not reach `mock_tool`. The other three
  arms synthesize with `message_repeat` at a 1024-byte cap. The low-cap route
  needs no synthesis primitive and is easier to read, but it makes the cap the
  variable under test rather than the message, and fixture 160 now carries two
  idioms for one behaviour. Settling it would likely mean either extending
  `message_repeat` to `mock_tool` (which needs the `calls_tool` family
  documented) or converting the other three.

### 0124 — orphan provider span parent resolution

- **§6's synthesis trigger binds four event kinds and is fixture-gated on
  one.** [candidate-for-new-proposal] — the trigger is stated over any event
  whose span resolves under §5.5's *Lineage-resolved parent*, which §5.5 shares
  with the embedding (§5.5.8), tool-execution (§5.5.11) and rerank (§5.5.13)
  spans. `calls_llm_from_wrapper` is the only orphan-wrapper primitive the
  conformance adapter defines, so every fixture exercising the trigger does so
  through an LLM call. An implementation that resolves structurally for LLM
  events and temporally for the other three passes the suite. The four span
  kinds have separate OTel and Langfuse mapping paths, so that is a reachable
  divergence rather than a theoretical one.

  The gap pre-dates 0124: §5.5 already shared the orphan fallback across all
  four kinds with only LLM fixture-covered. What 0124 changes is that the
  synthesis trigger now depends on that shared rule, which makes it matter more.

  Closing it needs orphan-wrapper primitives for the other three, none of which
  exists: `calls_llm_from_wrapper` has no embedding, rerank or tool counterpart.
  That is the real constraint. It is **not** blocked on `calls_tool` being
  undefined, which an earlier revision of this entry claimed; the tool-call
  machinery is already in use across the observability fixtures.

- **Whether the structural-resolution rule should be stated once in §4.3**
  rather than appended to §5.5. [candidate-for-new-proposal] — §4.3 owns the
  parent-child rules §5.5 defers to, so the principle arguably belongs there and
  would then cover any future span kind. §5.5 is where the fallback is defined
  and where an implementer looks, which is why 0124 put it there. The two
  placements are not exclusive, and a later pass may state it in §4.3 and have
  §5.5 defer.
- **How a relative span start-ordering constraint could be asserted at all.**
  [candidate-for-new-proposal] — moving the synthesis trigger earlier does not
  remove the case where a span synthesized at drain time starts after a span it
  adopts as a child, which is malformed in every trace viewer. An earlier
  revision of 0124 forbade it with a MUST NOT, withdrawn because nothing can
  test it: `expected.span_tree` carries a name, subset attribute assertions,
  status, optional links and children, the Langfuse observation shape is equally
  start-time-free, and §10 excludes timing-derived attributes and exact
  timestamps from what the suite asserts. So an implementation whose synthesized
  parent starts after its own child passes the whole suite. Closing it needs a
  relative start-ordering assertion shape on **both** observer surfaces plus a
  §10 carve-out narrow enough not to reintroduce timestamp comparison generally.

### 0121 — diagnostic event names

- **Whether the token-budget and mode-(a) names belonged in this proposal.**
  [resolved-by-acceptance] — both were included so §7's table is the complete set
  rather than the two fixture 158 happens to assert. Neither is fixture-gated and
  both keep their existing obligation levels (SHOULD and MAY). The accept also
  cross-referenced their emission sites, so every name in the table is reachable
  from the site that emits it rather than only from the table.
- **Whether `EventName` should also carry openarmature's non-diagnostic records.**
  [still-relevant] — 0121 covers records signalling a condition openarmature
  specifies. Whether ordinary framework logging should be event-named is a broader
  question about openarmature's logging surface, deliberately out of scope.


### 0034 — caller-supplied invocation metadata

- **Six design choices resolved at draft.**
  [resolved-by-acceptance] — namespace prefix on OTel
  (`openarmature.user.*`, reserving the prefix for caller-supplied
  metadata going forward); cross-cutting scope (every span — invocation,
  node, subgraph, fan-out instance, LLM provider, retry attempt —
  matching `correlation_id`'s cross-cutting pattern); Langfuse placement
  (top-level on both `trace.metadata` and `observation.metadata` for
  direct UI filtering); API-boundary validation (reject namespace
  collisions at `invoke()` before any work begins, per-language error
  idiom); detached trace propagation (invocation-scoped, flows through
  detached children unchanged); frozen at invoke time as the original
  baseline (mid-invocation augmentation added by follow-on proposal
  0040; read symmetry added by follow-on proposal 0048 — the
  `get_invocation_metadata()` primitive returns an immutable mapping
  snapshot scoped to the current async context, mirroring the
  write-side copy-on-write isolation).

### 0040 — mid-invocation metadata open-span update

- **Five design decisions resolved at draft.**
  [resolved-by-acceptance] — MUST-level mandate conditioned on backend
  SDK support for in-place update (universal across mapped backends
  today); scope of "open spans" (augmenting context's own open spans
  and open descendants sharing the mutated copy; never ancestor or
  sibling spans — the per-async-context COW boundary); framework-
  emitted augmentation-event mechanism (RECOMMENDED; alternatives
  producing the same spans are permitted); distinct event kind not a
  new node `phase` (carries no `pre_state` / `post_state` / `error`;
  not subject to phases-subscription filtering); 029 / 030 tree shape
  with inner-node level as a real node-execution span per §4.
  Subsequent follow-on proposal 0045 rewrote §3.4's ancestor / sibling
  boundary into a lineage-aware three-rule structure (call-stack
  ancestor chain MUST, sibling MUST NOT, shared-parent MUST NOT) to
  cover nested fan-out / parallel-branches cases the original 0040
  scope didn't address. Proposal 0048 added the read-side symmetric
  primitive (`get_invocation_metadata()`) that consumes the same
  copy-on-write state 0040's augmentation event signals to backends —
  reads do NOT emit augmentation events.

### 0041 — reserve OA-emitted Langfuse metadata keys

- **Four design decisions resolved at draft.**
  [resolved-by-acceptance] — reserve-at-API-boundary chosen over
  nesting (which breaks Langfuse top-level filtering) and over
  precedence (which silently drops caller data); reservation is
  universal / backend-set-independent (same caller code is valid
  against any wired backend); exact whole-key match (not prefix);
  list-maintenance rule requires future top-level OA metadata keys
  to extend the reserved set in the introducing proposal. Subsequent
  follow-on proposal 0042 extended the set with `branch_name`,
  `detached`, `detached_from_invocation_id` per the maintenance rule.

### 0051 — Langfuse trace I/O deprecation caveat

- **Langfuse SDK v5 migration.**
  [still-relevant] — no proposal for a v5 migration ahead of vendor
  publication, and no placeholder Draft; deferred until Langfuse publishes
  v5 migration guidance. Tracked against `docs/compatibility.md`. An
  external trigger, not a planned follow-on.

### 0053 — shared-parent boundary clarification

- **Dedicated pure-serial-lineage conformance fixture.**
  [still-relevant] — the shared-parent rule is exercised by existing
  fixtures; an optional follow-on MAY add a dedicated pure-serial-lineage
  fixture if cross-impl coverage warrants. Minor.

### 0061 — detached-trace invocation span

- **Detached-trace subgraph-wrapper span naming vs §4.5.**
  [still-relevant] — surfaced during the 0061 acceptance review. §4.5's
  span-names table names a subgraph span after *the SubgraphNode's name in
  the parent graph* (e.g. `dispatch`), but the detached-trace fixtures name
  the subgraph-wrapper span at the detached trace's root after the *compiled
  subgraph* (`long_running_workflow` in fixture 008, `detached_workflow` in
  fixture 058), not the dispatching node. This is pre-existing in fixture 008
  and is now pinned for 058 by 0061's acceptance; 0061 deliberately did not
  touch it (its charter was the invocation-span root, not subgraph-span
  naming). A future observability proposal could clarify §4.5 to state the
  naming rule *per trace* — the detached trace's outermost subgraph renders
  under its own compiled name while the parent trace's dispatch span keeps the
  SubgraphNode name — or reconcile the fixtures the other way. Low-stakes (a
  cosmetic span label, no identity or correlation impact), so it defers
  cleanly until a related observability proposal is in flight.

### 0063 — tool-execution observability

- **Upstream GenAI tool semconv adoption.**
  [still-relevant] — v1 mirrors tool attributes under the `openarmature.*`
  namespace (the upstream `execute_tool` span / `gen_ai.tool.*` surface is
  Development); a follow-on adopts the upstream names when they become
  recognized-core / Stable, per the stable-only policy. Related to the
  0073 `gen_ai.system` migration question.
- **Independent per-operation tool-payload privacy gating.**
  [still-relevant] — tool payloads reuse `disable_provider_payload` for
  now; a future proposal can introduce per-operation gating if a consumer
  demonstrates the need.

### 0073 — GenAI semconv adoption reconciliation

- **Timing of the `gen_ai.system` → `gen_ai.provider.name` migration.**
  [still-relevant] — 0073's post-adoption retention rule keeps OA emitting
  `gen_ai.system` even though upstream removed it in favor of
  `gen_ai.provider.name` (itself Development). A future proposal decides when to
  migrate — when `gen_ai.provider.name` reaches Stable, or when the ecosystem
  has demonstrably moved to it. Tracked in `docs/compatibility.md`.
- **Whether the core-vs-peripheral `gen_ai.*` classification should be enumerated
  normatively.** [still-relevant] — 0073 uses a descriptive criterion
  ("recognized by the broad installed base") applied per attribute as proposals
  add them, rather than a fixed list of "core" names. A future proposal MAY
  enumerate the core set if the criterion proves ambiguous in practice.

### Cross-cutting — Langfuse observation-type coverage

- **§8 maps onto a subset of Langfuse's observation types; the
  remaining types are each gated on an OA construct that doesn't yet
  exist.** [still-relevant] — surfaced during proposal 0059 drafting via
  verification against current Langfuse docs. Langfuse exposes 10
  observation types: `Event`, `Span`, `Generation`, `Agent`, `Tool`,
  `Chain`, `Retriever`, `Evaluator`, `Embedding`, `Guardrail`. The
  existing `spec/observability/spec.md` §8 mapping uses `Trace`,
  `Generation`, `Span`, `Event`; proposal 0059 adds `Embedding`;
  proposal 0060 adds `Retriever`; proposal 0063 adds `Tool`. The other
  four (`Agent`, `Chain`, `Evaluator`, `Guardrail`) are unmapped.

  **"Full coverage" is not a single mapping proposal.** The structural
  reason: OA's observability types its spans by *execution role*
  (invocation / node / subgraph / fan-out / LLM / embedding / rerank),
  while these five Langfuse types are typed by *application semantics*
  (this is an agent step / a tool call / a guardrail). OA has no
  semantic-role layer, so each unmapped type needs an OA construct that
  doesn't exist — it can't be conjured by a Langfuse mapping alone. Per-type
  verdict (after verifying each type's Langfuse semantics against current docs):

  - **Tool** ("a tool call, e.g. to a weather API") — **mapped by
    proposal 0063 (tool-execution observability), Accepted.** 0063 adds the
    `ToolCallEvent` / `ToolCallFailedEvent` typed variants (graph-engine
    §6) + a node-body instrumentation scope, and maps tool execution onto
    Langfuse's dedicated `Tool` observation type. OA supplies the
    observability primitive; the tool-loop itself stays a user-authored
    graph (orchestration is not an OA primitive). This closed the `Tool`-type
    gap on 0063's acceptance.
  - **Evaluator** ("assess relevance/correctness/helpfulness") — needs
    an OA **evaluation capability** that doesn't exist. Out of scope until
    such a capability is proposed on its own merits (its Langfuse mapping
    rides on it).
  - **Guardrail** ("protects against malicious content or jailbreaks") —
    needs an OA **guardrail capability** that doesn't exist. Same posture
    as Evaluator.
  - **Agent / Chain** — **declined.** OA's structural span typing is
    deliberate; an OA agent *is* a graph (already `Trace` + spans) and an
    OA subgraph *is* a `Span`. Mapping these semantic-role types would
    require a user-facing annotation surface ("mark this subgraph as an
    agent / chain") that OA does not have and does not want. The dedicated
    Langfuse types add no semantic precision over the existing `Trace` /
    `Span` mapping for OA's model.

### 0083 — a declared `token_budget` bound of `0`

- **What should a `0` token-budget bound signal?** [candidate-for-new-proposal]
  — surfaced implementing 0083. prompt-management §3 declares the bounds
  **non-negative**, so `0` is a legal `input_max_tokens` / `total_max_tokens`,
  but the observability text never defines the `0` case, and `0` makes the §11.2
  utilization ratio (`actual / 0`) undefined. §5.5.15's `exceeded` attribute is a
  strict `>` (`usage.prompt_tokens > input_max_tokens`), so a `0` bound is
  **already** exceeded by any positive usage — the `exceeded` span attribute and
  the §11.2 exceeded **counter** are therefore defined for `0` (they fire). The
  only genuinely-undefined surface is the **utilization histogram** (no ratio for
  a `0` denominator). Two things to pin, either of which needs a fixture and so a
  proposal:
  1. **Normatively define the utilization `÷0` handling** — the recommended
     interim is to **skip the histogram sample** for a `0` denominator (an omitted
     sample beats a synthesized sentinel bucket), while `exceeded` and the counter
     fire per §5.5.15. Without a fixture, two impls could diverge (skip vs
     sentinel vs skip-everything).
  2. **Consider tightening prompt-management §3 to positive bounds (`>= 1`)** —
     which would make `0` invalid at the source and moot the whole question. This
     is a **breaking** §3 change and would need its own proposal; noted as the
     cleanest long-term option, not a commitment.

## Forward-looking provider capabilities

Each new provider domain lands as its own capability following the
`<domain>-provider` naming convention (`llm-provider`,
`retrieval-provider`, etc.) — new domains land as separate capabilities
rather than as extensions to existing ones. Two domains in the
short-horizon roadmap below.

### Cross-cutting — `voice-provider` capability

- **`SpeechToTextProvider` + `TextToSpeechProvider` protocols on a new
  voice-provider capability.** [candidate-for-new-proposal] — voice
  agents (real-time chat with ASR transcription + TTS replies) are a
  growing OA-relevant use case. ASR shape: audio → transcript text;
  TTS shape: text → audio bytes. Both fit Langfuse's `Generation`
  observation type cleanly (each carries model + usage + input + output).
  Capability follows the retrieval-provider pattern: per-protocol typed
  events (`SpeechToTextEvent` + `SpeechToTextFailedEvent`,
  `TextToSpeechEvent` + `TextToSpeechFailedEvent`); per-model binding;
  error categories inherited from llm-provider §7; privacy posture
  inherits the `disable_provider_payload` flag established in proposal
  0059. Audio payloads have their own privacy framing (audio is
  directly intelligible as speech; same threat-model weight as raw
  text). Probably a 2-proposal batch like retrieval-provider, or one
  combined proposal — to be decided when the capability is drafted.
- **Composes with a real-time runtime; does not replace one.** OA owns
  the provider contracts, typed events, and observability; the real-time
  media runtime — audio transport (WebRTC / WebSocket), frame processing,
  buffer management, and barge-in *mechanics* — is out of scope. A
  voice-provider capability composes *underneath* a runtime like Pipecat
  (which already plugs swappable vendor STT / TTS stages), the way
  `llm-provider` composes under an application's own control flow.
  Deepgram is a natural first `§8` realization: it spans STT, TTS, and
  endpointing in one vendor, so modeling its contract exercises the whole
  surface and generalizes to AssemblyAI / Speechmatics / Cartesia /
  ElevenLabs. Deepgram's bundled *Voice Agent API* (STT+LLM+TTS in one
  socket) is a useful counterpoint — OA models the *component* providers that the
  caller composes, not an all-in-one turnkey.
- **Streaming shape is duplex / continuous, not request / response.** The
  "audio → transcript text" shape above under-models real ASR: streaming
  STT is a persistent bidirectional stream (client → server audio frames,
  server → client `interim → final` transcript events, plus endpointing /
  VAD signals) — a different shape than 0062's unidirectional LLM token
  stream. Typed events would carry the interim / final distinction (an
  interim transcript event superseded by a final one). This grows the
  queued *full streaming wire* discussion with a duplex case it doesn't
  yet cover.
- **Latency is the first-class observable.** Voice UX turns on
  time-to-first-audio, endpoint-to-first-token, TTS time-to-first-byte,
  and turn duration. The OA-shaped contribution is a speech extension of
  the GenAI / OTel semconv (§11-style metrics + spans for the STT / TTS /
  turn latencies), which no runtime standardizes across vendors.
- **Interruption / barge-in is mostly runtime, with one contract sliver.**
  The mechanics (detecting the interrupt, flushing audio) belong to the
  runtime, but *cancelling the in-flight turn* — the LLM completion + TTS
  synthesis — maps onto OA's existing middleware cancellation-propagation
  (0004); the voice case is a concrete driver for that contract.
- **Turn boundaries are a separate cross-cutting question** — endpointing
  is the voice trigger for a turn abstraction shared with the chat harness
  and event-driven runtimes; see *Forward-looking turn model* below.

### Cross-cutting — `multimodal-provider` capability

- **`ImageGenerationProvider` + `ImageEditProvider` protocols on a new
  multimodal-provider capability.** [candidate-for-new-proposal] —
  image generation in agent + content workflows; image-edit + vision
  for multimodal pipelines (text+image → image, or image+text → text
  for image understanding). Shape: text prompt → image output for
  generation; image+prompt → image for edit. Both fit Langfuse's
  `Generation` observation type with binary-payload outputs. Capability
  follows the retrieval-provider pattern: per-protocol typed events,
  per-model binding, inherited error categories, inherited privacy
  flag. Image payloads are payload-bearing under the same threat
  model as text (images are directly intelligible content; same
  default-suppression posture as `input_messages` /
  `EmbeddingResponse.vectors`). Video generation NOT in scope under
  this capability — different cost / latency / streaming-shape; lands
  separately if downstream demand surfaces.

## Forward-looking turn model

### Cross-cutting — modality-agnostic turn boundary

- **A "turn" recurs across surfaces with different boundary triggers.**
  [candidate-for-new-proposal] — a *voice* turn ends at audio endpointing
  / utterance-end (a provider-emitted signal), a *chat* turn ends at
  message submit (harness-chat, 0056), an *event-driven* turn ends at an
  external event boundary (an event-driven runtime's turn edge). If OA
  models the turn boundary abstractly — a contract independent of what
  produces it — the voice harness, the chat harness, and event-driven
  runtimes all compose on the same abstraction: the framework owns the
  turn *contract*, not the transport that produces it. Ties to
  harness-chat (0056), sessions (0020 — cross-invocation state and
  checkpoint points), and HITL. Open sub-questions: what a turn-boundary
  event is and who emits it (provider vs harness vs external runtime);
  how in-turn cancellation (voice barge-in) relates to the boundary; how
  the boundary lines up with session / checkpoint persistence points.
  Surfaced exploring a Deepgram / Pipecat voice harness; belongs to the
  harness / voice work queued behind the discussion set. Captured so it
  isn't re-derived — not proposal-ready.

## prompt-management

### 0033 — prompt-management surface refinements

- **`sampling` field name.**
  [resolved-by-acceptance] — settled at `sampling`; bounds the field
  to its actual contents (sampling parameters mirroring
  `RuntimeConfig`). Alternatives `prompt_config` / `runtime` /
  `params` overpromise scope, are ambiguous out of context, or
  collide with `parameters` in llm-provider §4 (and `model_config`
  is Pydantic-reserved).
- **`LabelResolver` section placement.**
  [resolved-by-acceptance] — new §7 with existing §7-§13 renumbered
  to §8-§14. Sibling placement matches the dependency graph (the
  resolver is a first-class primitive `PromptManager` consumes) and
  gives the primitive its own discoverable section.
- **Langfuse Prompt-entity reference location.**
  [resolved-by-acceptance] —
  `Prompt.observability_entities['langfuse_prompt']` (typed field).
  Replaces proposal 0031's implementation-defined `metadata`-key
  placeholder; the `observability_entities` mapping accommodates
  future observability backends (Phoenix, Honeycomb LLM lens)
  without per-vendor pollution on Prompt's primary surface.

## sessions

### 0020 — sessions capability

- **Reducer semantics for §4.1 full-state load.**
  [still-relevant] — spec mandates REPLACE (loaded state replaces
  the supplied initial state). A caller needing merge logic can do
  it explicitly in user code. Revisit if a real workload
  demonstrates the recommendation is wrong; mild signal would
  warrant a follow-on.
- **`SessionRecord` field set RECOMMENDED extensions.**
  [still-relevant] — spec leaves backend extensions (`created_at`,
  `updated_at`, version counter) backend-defined. A follow-on could
  name extensions RECOMMENDED for cross-backend consistency in
  observability dashboards. Mild signal accumulated by writing the
  initial sessions backend; not yet enough to drive a follow-on.
- **Migration in core proposal vs spin-off.**
  [resolved-by-acceptance] — proposal included migration in core §7.
  Reviewers can split it out via a follow-on if migration grows
  complex enough to warrant its own spec; the §7 migration section
  lifts out cleanly.
- **`session_state_migration_chain_ambiguous` vs sharing checkpoint
  category.**
  [resolved-by-acceptance] — separate categories; the two lifecycle
  scopes benefit from distinct error surfaces for observability and
  operator tooling.
- **`with_session_store()` registration scope.**
  [resolved-by-acceptance] — per-graph registration, consistent with
  `with_checkpointer` from proposal 0008.

## conformance-adapter

### 0127: matching rules and definitions for the assertion directives

These are the questions the 0127 audit found. The capability questions are left to their capability specs, so
0127 does not change the fixtures that depend on them. The last item waits on the named-claims proposal.

- **Does a plain subgraph node dispatch its own started/completed pair?** [still-relevant]: graph-engine
  fixtures 013 and 019 list no events for it, while graph-engine §6's "Each node attempt produces a
  started/completed event pair" and observability §4.1 imply it does. Now that a list of observed events is
  complete, the answer decides both fixtures.
- **Which terminal event does an attempt emit when an outer middleware recovers its raise?**
  [still-relevant]: pipeline-utilities 006 and 061 assert opposite answers, so no implementation passes
  both.
- **What is a checkpoint position's `namespace`?** [still-relevant]: pipeline-utilities §10.2 defines it
  "per graph-engine §6", which includes the node's own name. Fixtures 024, 025, 026, 029 and 070 write the
  path that contains the node.
- **Does a branch cancelled under `fail_fast` before it ran dispatch `started`?** [still-relevant]:
  pipeline-utilities §11.5 is silent, and observability 119's span tree depends on it.
- **What is a detached subgraph span named?** [still-relevant]: observability 008, 033 and 058 use the
  subgraph's name, while observability §4.5 names a subgraph span after the node in the parent graph.
- **Is migration-chain ambiguity detected at registration?** [still-relevant]: sessions §13 makes it a
  SHOULD and pipeline-utilities §10.12.1 a MUST. sessions 009's `raised_at: registration` depends on which
  governs.
- **Where does a fan-out's `fan_out_empty` category live?** [still-relevant]: pipeline-utilities §9.1 says
  the engine raises a `node_exception` "with category `fan_out_empty`" without saying where.
  pipeline-utilities 023's `fan_out_category`, and its `category`, depend on the answer.
- **How is single-text assistant content sent on the OpenAI wire?** [still-relevant]: after thinking blocks
  are stripped, llm-provider §8.1.1 does not fix whether it is a string or a block array. llm-provider 043
  and 053 pin a string.
- **What does a typed implementation raise for a missing required content field?** [still-relevant]:
  llm-provider §3 lets it reject at construction with an error that is not `provider_invalid_request`.
  llm-provider 018 and 020 expect the provider category.
- **Should harness-chat §5.2 require `error_category` on an errored turn?** [still-relevant]: 0127 removes
  the assertions because the field is optional. Requiring it would restore them.
- **What category does a failed node's span carry?** [still-relevant]: observability §4.2 and §5.2 set
  `openarmature.error.category` to "the §4 category identifier", and observability 119 asserts
  `node_exception` where a provider error was raised. observability 007 asserts `provider_rate_limit` in the
  same situation. No implementation passes both.
- **Must every chunk request be sent when one chunk fails?** [still-relevant]: retrieval-provider §8's batch
  chunking says to issue one request per chunk, but not whether a failing chunk stops the rest.
  retrieval-provider 043's second case asserts that both requests reach the wire.
- **Which named claims pin a recommendation, or can no longer fail?** [candidate-for-new-proposal]: 0127
  leaves named claims to a following proposal, so two kinds ship unchanged. harness 008 asserts that the
  harness did not auto-retry, under `expected:` and as an invariant, though harness §7.1 makes that a SHOULD
  NOT. graph-engine 024 and 031 keep their cross-call isolation checks only as named claims, since the per-call
  scope keeps one call's events out of another call's bucket by construction.

### 0123 — subgraph declaration placement

- **Whether the scoping rule should be stated once for every declaration form
  rather than for subgraphs alone.** [still-relevant] — "a declaration is scoped
  to the graph specification it accompanies" is a general principle and §5.4
  carries other composition forms. 0123 states it for the form whose misplacement
  was measured; whether the others share the shape is unmeasured and should not be
  assumed either way.
- **Whether §4.2 should document the per-case `graph:` container.**
  [resolved-by-acceptance] — 0123's accept added **The `graph:` container** to
  §4.2 rather than deferring it, because conformance-adapter fixture 001's case 2 is the sole
  coverage of the newly normative third declaration site and every pre-existing
  container case is compile-diagnostic only, so an adapter built from the corpus
  alone would have had no code path that runs one. The paragraph is scoped to
  what §5.4 needs and does not attempt the wider table-fixture survey. Original
  question follows. — 0123 sanctions a subgraph declaration inside a
  case's `graph:` block, but §4.2's multi-case form puts `state:`, `entry:`,
  `nodes:` and `edges:` directly on the case and never says a case may nest them
  under `graph:` instead. §5.4 now names the container without defining it, and
  it appears nowhere else in this spec. Seven shipped fixtures use it:
  graph-engine 007, 041 and 042, conformance-adapter 001, and pipeline-utilities
  065, 077 and 078.
  An adapter cannot parse such a case into a shape at all without it, so this is
  a **schema** gap rather than a vocabulary one, answerable on its own without
  waiting on the open-versus-closed vocabulary question 0120 defers.

  The seventh is the hard one. Every container case except conformance-adapter
  001's second is `{name, graph, expected_compile_error}` or its warning variant:
  the container is only ever compiled, never invoked. That case is the first with
  `initial_state:` and `expected:` as case-level siblings of `graph:`, and the
  first that must execute. A §4.2 paragraph therefore has to say more than that
  the container exists; it has to say a case carrying one runs like any other.
- **Undefined composition keys adjacent to this one.** [still-relevant] —
  observability 039 uses `inner_subgraphs:` at case level and
  `fan_out.inner_subgraph:`, neither of which appears anywhere in `spec/` outside
  a handful of observability fixtures. Unlike the container these are vocabulary
  rather than schema, so they belong with the directives 0120 leaves defined in
  neither home.

### 0120 — where a fixture directive's definition may live

- **The invariant-predicate surface is unresolved, and §8.2 and §5.9 still issue
  opposite MUSTs for a fixture-specific predicate.** [candidate-for-new-proposal]
  — 0120 settled the directive surface and deliberately left §5.9 unamended. A
  predicate documented only in the prose of the fixture that uses it is in neither
  definition home, so it sits outside the recognized vocabulary: §8.2 requires an
  adapter to raise `fixture_directive_unknown` on it, while §5.9 requires the same
  adapter to implement it. Of 934 distinct predicate names in shipped fixtures, 803
  appear in exactly one file and only 99 are documented in a using fixture's
  sidecar, so a per-directory anchor matches neither population. Closing this needs
  a proposal that measures the predicate surface on its own evidence, and may need
  the definition-homes rule to admit a fixture's own prose (§3.1's `NNN-name.md`)
  as a third artifact form. **Partly resolved by 0127** (v0.120.0): §5's preamble
  now classes a fixture-specific predicate as a named claim, which an adapter MUST
  implement rather than reject under §8.2, so the two MUSTs no longer conflict.
  Cataloguing the predicate surface is still open.
- **Whether a per-directory README and a fixture-header comment should remain
  interchangeable.** [still-relevant] — 0120 treats both as "a per-directory
  harness note" because §3.2 and §11 already do, and §5's rule now cites §3.2 for
  the comment form and §3.3 for the README form. A note can hold a fixture-scoped
  entry: §3.2's own worked example carries several. So the deferral above is about
  matching what the corpus does rather than what the note form permits.
- **Whether the read-together rule for §5 plus a note needs a worked example** in
  the spec text. [still-relevant] — §5.8's delegation of Langfuse assertion shapes
  to observability fixture headers is the natural candidate, since it is exactly
  the partial-definition case the rule exists to permit.

### 0089 — embedding / rerank failure-mock error-field vocabulary

- **No `raises: {error_type, message}` equivalent for embedding / rerank failure
  mocks.** [resolved-by-0107] — surfaced authoring 0089's
  failure-observation fixtures (137 / 138). The tool failure mock supplies literal
  `error_type` / `error_message` via a `raises: {error_type, message}` directive,
  so the tool failure fixture pins those values literally; the embedding / rerank
  failure path is HTTP-mock-triggered (a status code mapped to a §7
  `error_category`), with no directive to supply a literal `error_type` /
  `error_message`. So fixtures 137 / 138 assert those two fields by format
  (`<any-string>`) rather than literal — the deterministic `error_category` (via the
  observation `statusMessage`) is the literal-pinned contract. A follow-on could
  either add an embedding / rerank failure-mock directive carrying literal
  `error_type` / `error_message`, or state normatively that the provider error
  body's `type` / `message` map deterministically onto the event's `error_type` /
  `error_message` — either enables cross-impl literal assertion of those fields.
  Neither exists today; deferred to a dedicated conformance-adapter follow-on
  after 0089 — part of the same consolidating **directive-documentation pass**
  as the `typed_observers` / `contains_event` and `cause` gaps below. **Resolved by
  0107** (v0.102.0): the `mock_embedding` / `mock_rerank` `raises: {error_type,
  message}` sub-directive (§5.15) supplies literal exception values, and
  observability fixtures 150 (embedding) and 151 (rerank) assert them literally.

### Cross-cutting — `typed_observers` / `contains_event` directives undocumented

- **The two directives that assert typed-event fields are load-bearing across
  the suite yet have no entry in conformance-adapter §5.**
  [resolved-by-0107] — surfaced repeatedly through the observability
  and retrieval fixture work (most recently the 0100 / 0101 malformed-figure
  fixtures, which lean on `contains_event` to assert a counter is *present but
  null* rather than absent). `typed_observers` registers one or more collectors
  on a fixture (`- name: <collector>`, `kind: typed_event_collector`);
  `contains_event` then asserts, under `expected.observers.<collector>`, that a
  typed event was emitted with a given `event_type` and a `fields:` map (matched
  by value, with the §5.10 value-matcher vocabulary — `<any-string>`, null,
  etc.). Together they are the primary way the suite pins the graph-engine §6
  typed-event families (`LlmCompletionEvent`, `LlmFailedEvent`, `EmbeddingEvent`,
  `RerankEvent`, …). Many fixtures across the suite use `contains_event` and
  `typed_observers` (concentrated in observability, with a retrieval
  cluster), yet neither key appears anywhere in `spec/conformance-adapter/spec.md`
  — an adapter author reverse-engineers both from the fixtures.
  This is the same gap `carries` had before proposal 0098 gave it a normative
  §5.12 home, and it wants the same treatment: a conformance-adapter §5.x
  subsection defining the collector-registration directive, the `contains_event`
  assertion shape, and — the point the malformed-figure work made sharp — the
  **present-but-null vs absent** field semantics (a `fields:` entry asserting an
  explicit `null` value MUST distinguish "field present and null" from "field
  omitted", the exact distinction fixture 149's event-mirror assertion turns on).
  Needs a proposal since it adds normative conformance-adapter text; deferred
  until the conformance-adapter directive-documentation debt (this plus the
  0089 failure-mock gap and the undocumented `cause` directive) is worth a
  consolidating pass. The related `carries` naming-convention cleanup is
  handled separately by proposal 0102. **Resolved by 0107** (v0.102.0): §5.5 now
  documents `typed_observers` / `contains_event` (including the present-but-null vs
  absent structural rule); §5.8 documents the `caught_exception` assertion; the
  audit found the mock-input `cause:` directive was already §5.1. 0127 (v0.120.0)
  replaced the present-but-null rule: a written `null` now asserts that a field is
  not set, which on an event matches a field that is null or missing
  (conformance-adapter §8.4).

### 0114 — provider-topology test primitives for Langfuse client isolation

- **No fixture vocabulary for constructing the observers with `disable_provider_payload`
  settings, or for asserting a Langfuse client's tracer-provider binding.** [resolved-by-0115] —
  surfaced accepting 0114 (v0.108.0), whose observability §6 / §8.9 isolation
  obligations are behaviorally observable (whether openarmature's Langfuse observations
  reach a shared/global provider's exporter) but not expressible in the current
  graph-run fixture vocabulary. The suite runs graphs and asserts spans / observations
  / wire / state against a mock Langfuse client; it has no primitive to (a) construct
  the composed OTel + Langfuse observers with specific `disable_provider_payload`
  settings in mode (b) (credentials-in), (b) stand up a global `TracerProvider` with a
  capturing exporter, or (c) assert the implementation built the Langfuse client on an
  isolated provider (equivalently, that its payloads did not reach the global
  exporter). So 0114's mode-(b) MUST-isolate carve-out, its SHOULD-isolate default, and
  the mode-(a) MUST-NOT-mutate are prose-normative only. A follow-on conformance-adapter
  proposal should add the observer-construction-with-config + provider-leak-assertion
  directive(s) to §5, then land the 0114 fixtures against them. Needs a proposal since
  it adds normative conformance-adapter §5 text. (0114 Open question #1.) **Resolved by 0115**
  (v0.109.0): conformance-adapter §5.5 gained the `langfuse_client` construction directive
  (`mode` / `provider`) + the `no_langfuse_observations_on_{global,private}` / `langfuse_observations_on_global` assertions, §6.4 gained the
  provider-faithful Langfuse fake, and observability fixture 157 gates the mode-(b) MUST-isolate
  carve-out and the mode-(a) MUST-NOT-mutate (by effect). The payload flags reuse the existing
  per-observer `langfuse_observer` convention. The mode-(b) SHOULD-default and mode-(a) SHOULD/MAY
  remain unfixtured by design (SHOULD indeterminacy). **Extended by 0116** (v0.110.0): the reframed §6
  payload-leak invariant added the `preexisting_same_key_client` / `accept_shared_provider` directives, the
  `langfuse_bound_provider_detection` adapter capability with a per-case `requires_capability` gate, a
  setup-scope `expected_construction_error` assertion, payload-scoped leak assertions, and a
  `log_records[].level` key; fixture 158 now gates the raise (capability-gated), suppress-floor, and opt-out
  arms, so the mode-(b) obligation is conformance-gated on both floors. Still unmodeled: a *real* runtime
  binding-hiding SDK — the non-capable-adapter declaration is the harness's portable proxy for it.
  **Extended by 0117 / 0118** (v0.111.0, v0.112.0): 0117 broadened the invariant to the Trace state payload
  and a failed observation's error message, adding fixture-158 cases for both; 0118 then brought the harvested
  error message under `disable_provider_payload` and **retired 0117's per-emission error-message rule** as
  unreachable, repointing the two error-message cases to the flag-off suppress arm and adding fixture 159 plus
  the conformance-adapter `metadata_absent` directive (an absence assertion the subset-matching `metadata:`
  form cannot express). 0117's Open question #2 — whether the §8.4.x mapping tables exhaustively define
  openarmature's Langfuse rendering — is **resolved by 0118** (v0.112.0), which made it normative: harvested
  content no table maps is non-conforming over-emission that MUST NOT be written to any Langfuse observation.
  That rule is gated by the mapping tables themselves rather than by a fixture, since it forbids an emission
  the tables never defined, so no positive baseline can exist. Two new OQs from 0118 (both open): whether a
  future proposal should offer a narrower control permitting the exception message while still suppressing
  request and response payload, for callers who triage failures in Langfuse alone; and the standing register
  for any newly harvested Langfuse field, which the harvested-versus-attached test decides.

### 0118 — payload-gating the harvested error message

- **A narrower control for callers who triage failures in Langfuse alone.** `disable_provider_payload` now
  withholds a failed observation's `error_message` along with the request and response payload. A caller who
  wants the exception text but not the transcript has no way to say so, and reads failure detail from the
  typed failure event's `error_message` instead, since 0132 withholds it from the OTel provider span by
  default too. Whether to offer a narrower control is left open rather than pre-empted.
  `[candidate-for-new-proposal]`
- **The standing register for newly harvested Langfuse fields.** §8.4's exhaustive-mapping rule means a
  harvested field is either mapped (and gated) or forbidden. Any future capability wanting to surface a new
  harvested field adds a §8.4.x mapping through its own proposal, decided by the harvested-versus-attached
  test. This is the register for that decision. `[still-relevant]`

---

## How to use this page

**Drafting a proposal in an area touched by an OQ?** Reference the OQ in
the Motivation section. The OQ has prior discussion of constraints,
alternatives considered, and the deferral reason — better starting context
than re-deriving from scratch.

**Resolving an OQ via a new proposal?** When the new proposal is Accepted,
update the OQ here to `resolved-by-NNNN` (or remove the line and leave a
short pointer entry — author's call).

**Spotting an OQ that's actually stale (the spec evolved around it)?**
Update to `inherited` (if subsumed by another proposal's contract) or
`resolved-by-NNNN` (if a specific later proposal made it moot). If neither
applies and the question genuinely no longer matters, remove the entry
with a note in the commit message about why.

**Not seeing your OQ?** This page covers Accepted proposals only. Drafts
have their OQs in the proposal file itself, awaiting acceptance.
