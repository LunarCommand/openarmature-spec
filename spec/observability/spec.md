# Observability

Canonical behavioral specification for the OpenArmature observability capability.

- **Capability:** observability
- **Introduced:** spec version 0.7.0

This specification is language-agnostic. Each implementation (Python, TypeScript, …) maps its own idioms
onto the behavioral contract described here. Conformance is verified by the fixtures under `conformance/`.

Normative keywords follow BCP 14 ([RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119), [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)): MUST, SHOULD, MAY and the rest are normative **only when in all capitals** — a lowercase use is prose, not a requirement.

The observability capability defines two foundational concepts (cross-backend correlation ID,
OpenTelemetry span and log mapping) and two concrete backend mappings — the OTel mapping in §3–§7
and the Langfuse mapping in §8. Future proposals add additional backend mappings as further sibling
sections of this same spec.

---

## 1. Purpose

The observability capability defines normative mappings from OpenArmature's runtime event surface
(graph-engine §6 observer events, specifically the v0.6.0 started/completed event pairs) into
well-known external observability backends. The substrate is provider-neutral; the capability is
where each concrete backend's translation lives.

This spec defines two concrete backend mappings: the **OpenTelemetry** mapping in §3–§7 and the
**Langfuse** mapping in §8. Future proposals add additional backends as further sibling sections
of this same spec; the OTel mapping serves as the reference shape for cross-backend equivalence.

The capability does NOT introduce new graph-engine primitives. It consumes the existing observer
event stream — `started` events open spans, `completed` events close them. An implementation that
emits OTel spans (or Langfuse observations, per §8) is built on top of §6, not into the engine.

## 2. Concepts

**Span.** A unit of work in OTel — a logically distinct interval with a name, start/end timestamps,
status, attributes, and parent-child relationships. The mapping translates each user-meaningful unit
of work in a graph invocation (the invocation itself, each subgraph, each node execution, each fan-
out instance) into a span.

**Span attributes.** Key/value pairs attached to a span. OTel attribute values are restricted to
scalar types (string, int, float, bool) and arrays thereof. The mapping uses dotted-key namespaces
under the prefix `openarmature.`.

**Span status.** OTel spans carry a status of `OK`, `ERROR`, or `UNSET`. The mapping translates
graph-engine §4 error categories into status `ERROR` with a category-bearing description.

**Trace.** OTel's term for a complete tree of spans rooted at a single trace ID. By default, one
outermost graph invocation produces one trace; subgraphs (whether composed as a
subgraph node or instantiated by a fan-out per pipeline-utilities §9) participate in the
parent invocation's trace as nested spans. Implementations MUST also support an opt-in
**detached** mode for specific subgraphs or fan-outs (§4.4), where the subgraph or fan-out gets
its own trace and the parent's dispatch span carries an OTel `Link` to that new trace.

**Correlation ID.** A per-invocation identifier that flows across observability backends.
Distinct from `invocation_id` — the `invocation_id` (caller-supplied or framework-generated, per
§5.1) correlates spans within a single backend, while `correlation_id` is application-supplied
(or auto-generated when absent)
and is intended to be visible in every backend the implementation emits to. A user running an
LLM workflow with both an OTel backend (system traces, logs) and a Langfuse backend
(LLM-specific traces) uses the `correlation_id` as a join key between them: find a slow request
in Langfuse, search for its `correlation_id` in OTel logs, and see the surrounding
infrastructure activity. See §3 (architectural contract), §5.6 (OTel attribute realization),
and §8.5 (Langfuse attribute realization).

## 3. Cross-backend correlation ID

The **correlation ID** is a per-invocation identifier the framework propagates across every
observability backend the implementation emits to. It is the join key for cross-backend pivots:
when a user has both an OTel backend (system traces, logs) and an LLM-specific backend (e.g.,
Langfuse) configured, the correlation ID lets them follow a single request across both.

This section defines the architectural contract for the correlation ID. The OTel-specific
realization — how it appears on spans and log records — is in §5.6 (cross-cutting attributes)
and §7 (log correlation).

### 3.1 Lifecycle and propagation

The correlation ID is per-invocation and lives for the duration of one outermost `invoke()`
call. Implementations MUST:

- **Accept a caller-supplied ID** at invoke time (e.g., a keyword argument `correlation_id` on
  `invoke()`, an opt-in field on the invocation config record, or equivalent per-language
  convention). When the caller supplies an ID, the framework uses it verbatim.
- **Auto-generate an ID when absent.** When the caller does not supply one, the framework MUST
  generate a UUIDv4 (canonical 36-character form) at the start of the invocation. Caller-
  supplied correlation IDs MAY be any non-empty URL-safe string (the caller might already use
  request IDs from an upstream system, e.g., HTTP `X-Request-Id` headers); the format mandate
  applies only to the auto-generated case so that "you don't supply a correlation ID" produces
  consistent UUIDv4 output across implementations.
- **Propagate via the language's idiomatic context primitive** — Python `ContextVar`,
  TypeScript `AsyncLocalStorage`, equivalents in other languages. The correlation ID MUST be
  readable from anywhere within the invocation's async call tree, including inside nodes,
  middleware, and observers, without explicit threading through function arguments.
- **Reset the context after the invocation completes** so subsequent invocations get fresh
  correlation IDs.

The correlation ID is a string type. Format is implementation-defined beyond "non-empty string,
URL-safe characters." Implementations SHOULD avoid characters that require escaping in OTel
attribute serialization, JSON, or HTTP headers.

### 3.2 Distinction from `invocation_id`

`correlation_id` and `invocation_id` (defined in §5.1) serve different purposes:

| Concept | Generated by | Used for |
|---|---|---|
| `correlation_id` | Caller (or auto-generated when absent) | Cross-backend pivots; users follow a request across separate observability systems |
| `invocation_id` | Caller (or framework-generated when absent) | Within-backend correlation; ties spans of one invocation together inside a single backend |

Both MAY be the same value if the user chooses (e.g., a caller-supplied UUID could be used as
both), but the spec treats them as distinct fields. Backends MUST NOT conflate them.

### 3.3 Backend-mapping contract

Each backend mapping in this spec MUST define how the correlation ID surfaces in that backend.
For the OTel mapping:

- §5.6 specifies the `openarmature.correlation_id` span attribute that MUST appear on every
  span emitted during an invocation.
- §7 specifies the log-record correlation rules — `openarmature.correlation_id` on every log
  record emitted during an invocation, alongside OTel-native `trace_id`/`span_id`.

For the Langfuse mapping, §8.5 specifies how the correlation ID surfaces on Langfuse Trace
and Observation metadata.

Future backend mappings follow the same pattern: each spec section MUST include a "correlation
ID realization" subsection naming the field/attribute/metadata key the backend uses.

**Detached trace mode** (§4.4) does not change correlation ID propagation — the correlation
ID is invocation-scoped, not trace-scoped, so it flows through detached subgraphs and fan-outs
unchanged. A detached subgraph's spans carry the same correlation ID as the parent trace's
spans.

### 3.4 Caller-supplied invocation metadata

In addition to the correlation ID surface (§3.1–§3.3), the framework MUST accept an optional
**caller-supplied metadata mapping** at invoke time. Callers attach a mapping from string keys to
OTel-attribute-compatible values (a `dict<string, AttributeValue>`, where
`AttributeValue` matches OTel's scalar / homogeneous-array type contract; equivalent per
language) carrying arbitrary key/value entries that identify the invocation for search and
filtering in observability backends.

**Lifecycle and propagation.** The mapping is per-invocation and lives for the duration of one
outermost `invoke()` call, alongside the correlation ID. Implementations MUST:

- **Accept the mapping at invoke time** via a per-language idiomatic mechanism (e.g., a
  `metadata` keyword argument on `invoke()`, a field on the invocation-config record,
  equivalent).
- **Propagate via the language's idiomatic context primitive** — Python `ContextVar`,
  TypeScript `AsyncLocalStorage`, equivalents — so the mapping is readable from observers
  without explicit threading through function arguments. Same propagation mechanism as the
  correlation ID (§3.1).
- **Reset the context after the invocation completes** so subsequent invocations get fresh
  metadata.

**Key/value constraints.**

- Keys MUST be strings.
- Values MUST be OpenTelemetry-attribute-compatible scalars: string, int, float (double),
  bool, or homogeneous arrays of those types. Nested objects, null values, and mixed-type
  arrays are NOT permitted (matching OTel's `AttributeValue` type contract — narrower than
  the broader OTLP `AnyValue` container, which permits nested objects and is NOT used here).
- Keys MUST NOT collide with reserved namespaces: `openarmature.*`, `openarmature_*` and `gen_ai.*`.
  The underscore form is reserved because the §8.4.5 to §8.4.7 mappings write nine metadata keys in it
  (`openarmature_input_count`, `openarmature_dimensions`, `openarmature_query_length`,
  `openarmature_document_count`, `openarmature_top_k`, `openarmature_result_count`,
  `openarmature_tool_name`, `openarmature_tool_call_id`, `openarmature_response_id`), which clear both
  the dotted-namespace rule and the exact-match set below.
  Implementations MUST reject (raise an error at the `invoke()` API boundary, before any work
  begins) a metadata mapping that contains a colliding key. The error category is
  implementation-defined per the language's API-boundary error idiom (Python `ValueError`,
  TypeScript `RangeError`, Go error return — same shape as §6 of graph-engine's
  drain-timeout-input validation).
- Caller keys also MUST NOT exactly match any OA-emitted metadata key name that a backend
  mapping in §8 writes at the top level of a backend metadata object (alongside caller-supplied
  keys). These names are reserved so a caller key cannot shadow an OA-emitted field in a backend
  (e.g. Langfuse, §8.4) whose data model places both at the same top level. The current reserved
  set, drawn from the §8.4 Langfuse mapping, is: `correlation_id`, `entry_node`, `spec_version`,
  `detached_child_trace_ids`, `namespace`, `step`, `attempt_index`, `fan_out_index`,
  `subgraph_name`, `fan_out_item_count`, `fan_out_concurrency`, `fan_out_error_policy`,
  `fan_out_parent_node_name`, `prompt_group_name`, `request_extras`, `finish_reason`, `system`,
  `response_model`, `response_id`, `prompt`, `invocation_id`, `branch_name`, `detached`,
  `detached_from_invocation_id`, `implementation_name`, `implementation_version`,
  `parallel_branches_branch_count`, `parallel_branches_error_policy`,
  `parallel_branches_parent_node_name`, `error_type`, `error_message`, `token_budget`,
  `token_budget_exceeded`, `cache_breakpoints`, `call_attempts`.
  Implementations MUST reject a caller key that exactly
  matches a reserved name at the `invoke()` API boundary, before any work begins, with the same
  per-language error idiom as the `openarmature.*` / `openarmature_*` / `gen_ai.*` reservation above. The match is
  exact (whole keys, not prefixes), and the reservation applies regardless of which backends are
  wired — these are OA's observability vocabulary, reserved for cross-backend consistency. Any
  future proposal that introduces a new top-level OA-emitted metadata key in a §8 backend mapping
  MUST add the key name to this reserved set, unless the key already falls under one of the
  reserved namespaces above, in which case the namespace reservation covers it and a separate
  exact-match entry is redundant.
- Key length, value length, and entry count are NOT constrained by the spec; backends MAY
  enforce their own limits (Langfuse caps trace-metadata values at a vendor-defined size,
  etc.) and surface rejections via existing error channels.

**Invocation-scoped, not trace-scoped.** Detached subgraphs and detached fan-outs (per §4.4)
inherit the metadata from the parent invocation. The mapping is per-invocation context, the
same as `correlation_id`; detached children of the invocation share it.

**Mid-invocation augmentation.** Code executing within a node body, middleware, or observer
MAY add entries to the in-scope metadata mapping during invocation. Implementations MUST
expose a per-language framework helper for this purpose (e.g., a Python
`openarmature.observability.set_invocation_metadata(**entries)` function;
TypeScript equivalent; the spec mandates the behavioral contract, not the exact API name).
The helper:

- Performs an additive merge into the current async context's metadata. Existing keys with
  the same name are overwritten; other keys are preserved.
- Validates added keys against the reserved-key rules above — both the reserved
  `openarmature.*` / `openarmature_*` / `gen_ai.*` namespaces and the reserved OA-emitted metadata key names —
  and the value-type contract above. Violations MUST raise at the call site, before any
  downstream span emission picks up the partially-applied state. The reservation is enforced
  identically at the `invoke()` boundary and at this mid-invocation helper, so a reserved
  name cannot be introduced through either path.
- **Forward flow.** Spans emitted after the call returns carry the additions via normal
  propagation through the async context.
- **Closed spans.** Spans already closed are NOT retroactively updated.
- **Open spans in the augmenting context (MUST).** Spans that are still open at the time of
  the call AND were opened from the augmenting async context (or from an open descendant
  context that shares the mutated mapping copy) MUST be updated in place, where the backend
  SDK supports in-place attribute / metadata update (OTel `set_attribute`; Langfuse
  observation / trace `update`). The *augmenting async context* is the copy-on-write context
  (per the *Per-async-context scoping* paragraph below) in which `set_invocation_metadata`
  executed: for a call in the outermost serial flow the augmenting context's own open spans
  include the invocation span and the calling node's span; for a call inside a fan-out
  instance or parallel branch they include that instance's / branch's dispatch span and any
  inner node span open beneath it (but NOT the shared parent or invocation span — see the
  boundary below). The augmented metadata is thereby visible end-to-end across the spans that
  represent the augmenting work, not only on spans opened afterward.
- **Augmenter's call-stack ancestor chain (MUST).** Spans opened in async contexts that are
  ANCESTORS of the augmenting async context **on the augmenter's specific call-stack path**
  MUST be updated by the augmentation, where the backend SDK supports in-place attribute /
  metadata update. The augmenter's call-stack ancestor chain is the sequence of dispatch-
  context boundaries the augmenter crossed to reach the augmenting context — each outer
  fan-out instance dispatch, each outer parallel-branches branch dispatch, each outer
  serial-subgraph wrapper. Each such ancestor context's open spans (the corresponding
  dispatch / wrapper span and any open node spans within it that share the same call-stack
  path) MUST be updated. For example, a leaf in inner-fan-out instance #0 inside outer-fan-out
  instance #1 has call-stack ancestors outer-instance #1's dispatch span (NOT the shared
  outer fan-out node span, NOT instances #0 / #2); an augmentation at that leaf updates the
  outer-instance #1 dispatch span in addition to the inner-instance dispatch span and the
  leaf's own span.
- **Sibling boundary (MUST NOT).** Spans opened in a SIBLING async context — another fan-out
  instance at any depth, another parallel-branches branch at any depth — MUST NOT be updated
  by the augmentation. The augmentation is per-call-stack-path, not per-fan-out-node and not
  per-invocation: siblings get their own copies of the metadata mapping at dispatch time
  (see *Per-async-context scoping* below), and the augmenter's mutation does not leak across
  the sibling boundary.
- **Shared-parent boundary (MUST NOT).** Spans for a SHARED parent MUST NOT be updated. A
  shared parent is by definition visible to multiple sibling instances / branches; updating it
  would propagate the augmentation to siblings indirectly. Identify a shared parent
  structurally:

  - **Fan-out node span** — always a shared parent. Identified structurally by dispatch-node
    type; the rule applies even in degenerate cases (a fan-out over a single-element list)
    where no sibling instance exists at runtime — the structural classification governs, not
    the live sibling count.
  - **Parallel-branches node span** — always a shared parent. Same structural-classification
    rule; applies even in degenerate cases (a parallel-branches dispatcher with one branch).
  - **Invocation span** — a shared parent **only when at least one fan-out or
    parallel-branches dispatch is on the augmenter's call-stack path**. Concretely: the
    augmenter's lineage chain (per the *Per-depth lineage tracking* paragraph below) contains
    at least one non-`null` `fan_out_index` or `branch_name` entry. When the chain has only
    `null` entries (pure-serial descent — no fork occurred between the invocation entry and
    the augmenter), the invocation span is on the augmenter's call-stack ancestor path and is
    NOT a shared parent; it gets updated per the *Augmenter's call-stack ancestor chain
    (MUST)* rule above.

  The structural framing applies to the fan-out and parallel-branches node spans (whose
  dispatcher nature is intrinsic to their identity); the invocation span's classification is
  conditional on whether any dispatcher has fired on the augmenter's path. Pure-serial
  augmentations (an augmenter inside a node that runs in the outermost serial context, possibly
  nested through serial-subgraph wrappers, with no fan-out or parallel-branches dispatch on the
  call-stack path) reach the invocation span via rule 2 of the decision tree below; nested
  augmentations (inside any fan-out instance or parallel branch) do not reach the invocation
  span because at least one dispatcher is on the path, making the invocation span a shared
  parent.

The boundary decision tree, applied to each open span at augmentation time:

1. Is the span's opening context the augmenting context itself, or a descendant of it that
   shares the mutated mapping copy? → **Update** (the existing same-context rule above).
2. Is the span's opening context on the augmenter's call-stack ancestor path (a strict
   dispatch ancestor on the augmenter's specific path, not a shared parent above the fork)?
   → **Update.**
3. Is the span's opening context a sibling of any context on the augmenter's call-stack
   path, OR a shared parent at any depth (per the conditional invocation-span classification
   in the *Shared-parent boundary* paragraph above)? → **Do not update.**

**Per-async-context scoping.** The metadata mapping is held in the language's idiomatic
async-context primitive (Python `ContextVar`, TypeScript `AsyncLocalStorage`) with
copy-on-write per async context. Fan-out instances (pipeline-utilities §9), parallel-branches
instances (§11), and detached children each receive their own copy at dispatch time;
augmentation calls within one instance MUST NOT leak to sibling instances. This makes the
common fan-out pattern (each instance adds its own per-item identifier — `productId`,
`documentId`, etc. — to its own subtree's spans) work correctly without leakage between
instances. Augmentation within the parent context (before fan-out dispatch, or in code that
runs serially) flows forward to subsequent spans in that context, per normal context-primitive
semantics.

**Per-depth lineage tracking.** The per-async-context copy-on-write rule above is necessary
but not sufficient on its own — the *Augmenter's call-stack ancestor chain (MUST)* boundary
requires implementations to know which dispatch contexts the augmenter has crossed. This
lineage is the chain of outer fan-out instances, outer parallel-branches branches, and outer
serial-subgraph wrappers on the augmenter's specific call-stack path; it is naturally
available to the engine's dispatch machinery, as each `descend_into_fan_out_instance`,
`descend_into_branch`, and `descend_into_subgraph` step pushes a new dispatch boundary onto
the active path. Implementations MUST preserve this lineage as a *list* (one entry per
dispatch depth); a single scalar identifier (e.g., a lone `fan_out_index` context-primitive value that
gets clobbered on each nested descent) is insufficient. When an augmentation fires at a leaf,
the observer uses the lineage to locate the open spans for each ancestor dispatch context on
the augmenter's path (and only those — sibling and shared-parent contexts are not on the
list and therefore not updated).

**Read access.** The framework MUST expose a symmetric read primitive —
`openarmature.observability.get_invocation_metadata()` (per-language idiomatic equivalents follow
the same naming convention as `set_invocation_metadata`). The read returns an **immutable
mapping snapshot** of the metadata visible in the current async context at the time of the call,
carrying string keys and `AttributeValue`-typed values per the existing §3.4 value-type contract.

The read is scoped to the current async context's view of the metadata mapping — i.e., the
context primitive's current value. This includes:

- All entries set via `set_invocation_metadata` in the current async context.
- All entries set via `set_invocation_metadata` in any ancestor context that propagated to the
  current context through dispatch.
- The original caller-supplied metadata mapping from `invoke()`.

Reads do NOT see entries set in sibling async contexts. Per the *Per-async-context scoping*
paragraph above, fan-out instance #0's writes are isolated to instance #0's copy of the mapping
— instance #1's reads do not see them. A node reading at the outermost serial context (e.g.,
after a fan-out joins) sees only the outermost context's view; fan-out instance writes are not
visible after the join. This scoping is the natural consequence of the context primitive's
copy-on-write semantics; implementations MUST NOT layer a separate global aggregator structure
to make sibling-instance writes visible across the join — the read surface mirrors the write
surface's scoping exactly.

**Per-attempt scoping.** Under retry middleware (pipeline-utilities §6.1), each attempt sees
only the metadata set during that attempt plus the ancestor / pre-attempt baseline. Writes from
a prior attempt that subsequently failed do NOT carry over — consistent with
`set_invocation_metadata`'s per-attempt scoping (a per-attempt copy is taken from the
pre-attempt baseline at each retry, and the prior attempt's writes are discarded along with the
attempt itself).

**Outside invocation.** Calling `get_invocation_metadata()` outside an active invocation returns
an empty immutable mapping (silent no-op, mirroring `set_invocation_metadata`'s
silent-no-op-outside-scope behavior). Implementations MUST NOT raise.

**No observer emission.** Reads do NOT emit a metadata-augmentation event (per §6) or any other
observer notification — the augmentation event signals mutations to backends, not consumer
reads.

**Return type.** The read returns an immutable mapping shape (Python `MappingProxyType` or
equivalent; TypeScript `Readonly<Record<string, AttributeValue>>` or equivalent). Typed wrappers
(e.g., a caller-supplied accessor class with strongly-typed field access) are out of scope for
v1; the immutable-snapshot mapping is the spec-normative shape.

**Backend-mapping contract.** The OTel mapping is the primary cross-vendor propagation: §5.6
specifies the `openarmature.user.*` cross-cutting attribute family, which appears on every
span and every OTel log record (§7) emitted during the invocation. Every observability backend
that consumes OTel spans (Phoenix / Arize, Honeycomb, Datadog APM, HyperDX, Grafana Tempo,
custom OTel collectors, etc.) sees the metadata as standard OTel span attributes with no
per-backend wiring beyond the OTel mapping itself.

Backends whose data model carries trace-level metadata as a typed field separate from OTel
span attributes need an additional propagation rule in their respective §-section. The
Langfuse mapping (§8.4.1 + §8.4.2) is the one such backend currently specified; future
observability backend mappings (when proposed) follow the same pattern — they inherit §5.6
cross-cutting attributes by default and only add their own propagation rules if the backend's
data model needs them.

**Cross-backend key portability.** Backends may impose their own constraints on metadata key
names (e.g., Langfuse's propagated metadata limits keys to alphanumeric characters; some
backends disallow dots). Callers who wire OA to multiple observability backends SHOULD use
alphanumeric or camelCase keys (`tenantId`, `userId`, `featureFlag`) for cross-backend
portability. The OA spec's API-boundary validation MUST at least enforce the
reserved-namespace rule above; implementations MAY expand the rejected-key set to also catch
backend-specific constraints early (e.g., a Langfuse-aware implementation rejecting
non-alphanumeric keys at `invoke()` rather than at observer emission). When implementations
do NOT expand, backend-specific key constraints surface at the backend's emission layer.

## 4. Span hierarchy

Each invocation of the outermost graph produces the following span tree:

- **Invocation span.** Root span for the whole call. Spans the time from `invoke()` entering until
  the post-merge state is returned (or an error propagates).
- **Node spans.** One per node execution. Children of the invocation span (for outermost-graph
  nodes) or of a subgraph span (for nodes inside a subgraph) or of a fan-out instance span (for
  nodes inside a fan-out instance — see §4.3).
- **Subgraph spans.** When a `SubgraphNode` runs, a span representing the entire subgraph execution
  wraps the inner-node spans. Child of the parent's invocation or subgraph span; sibling-equivalent
  to the surrounding parent's other node spans.
- **Fan-out spans.** A fan-out node's overall execution is one span (per pipeline-utilities §9);
  each fan-out instance produces its own subgraph span as a child. Per-instance attribution uses
  the `openarmature.node.fan_out_index` attribute (§5.4).
- **Retry attempt spans.** Each retry attempt of a node (per pipeline-utilities §6.1) produces its
  own node span — the v0.6.0 §6 contract dispatches a started/completed pair per attempt, so each
  attempt naturally maps to one span. Per-attempt attribution uses the
  `openarmature.node.attempt_index` attribute (§5.2).

The hierarchy is illustrated for a typical case:

```mermaid
flowchart TB
    inv["invocation (root)"]
    inv --> outer_in["node: outer_in"]
    inv --> outer_sub["subgraph: outer_sub"]
    outer_sub --> inner_x["node: inner_x"]
    outer_sub --> inner_y["node: inner_y"]
    inv --> outer_out["node: outer_out"]
```

### 4.1 Span timing

A node span's start time is the moment the §6 `started` event fires for that attempt. Its end time
is the moment the §6 `completed` event fires for the same attempt. The pair model gives a clean
direct mapping — span open at started, span close at completed — with no middleware bracketing
required.

A subgraph span's start time is the moment the surrounding `SubgraphNode`'s `started` event fires.
Its end time is the moment the same `SubgraphNode`'s `completed` event fires.

The invocation span's start time is the entry of `invoke()`; its end time is the return. The
invocation span is the OTel parent for all top-level node spans within that invocation.

A detached invocation span (per §4.4) is the exception to the rule above and MUST NOT be read as
sharing the parent invocation span's window. It opens when its detached subgraph or fan-out
instance is entered and closes when that unit completes — the detached-unit window, coterminous
with the detached subgraph span nested directly beneath it, NOT the outer `invoke()` window. (For a detached subgraph, this window coincides with the parent's
subgraph-dispatch span that carries the Link to the detached trace; for a detached fan-out, each
per-instance detached invocation span matches its own instance's window — a sub-window of the
parent's fan-out node span, which spans the whole fan-out and carries one Link per instance.)

Implementations drive span lifecycle by registering an observer with the default phase
subscription (both `started` and `completed`); the OTel observer maintains a stack of open spans
keyed by `(namespace, attempt_index, fan_out_index_chain, branch_name_chain)` and pairs each `completed`
event with its corresponding `started`. Because the §6 delivery queue is strictly serial across an invocation,
the start/close pairing is unambiguous. The chains (per §6) replace the innermost scalar
`fan_out_index` / `branch_name` in the key so the inner spans of two concurrent enclosing fan-out
instances or branches that share a node name do not collide and drop; each chain is empty on events
outside any fan-out / branch, keying identically to the pre-chain scalar case.

Implementations MAY also use pipeline-utilities middleware as the lifecycle driver if they prefer
— middleware can open the span in its pre-phase and close it in its post-phase. Both approaches
produce identical span structure for conformance purposes; the contract is the emitted spans, not
the driver mechanism. Most implementations will pick the observer-driven path for simplicity.

### 4.2 Status mapping

A span's OTel status is set as follows:

| Outcome | Status | Description |
|---|---|---|
| Node returns successfully and merge succeeds | `OK` | (omit description) |
| Node raises (graph-engine §4 `node_exception`) | `ERROR` | the §4 category identifier |
| Edge function raises (`edge_exception`) | `ERROR` | the §4 category identifier; status applied to the *preceding* node span |
| Reducer raises (`reducer_error`) | `ERROR` | the §4 category identifier |
| Routing error (`routing_error`) | `ERROR` | the §4 category identifier; status applied to the preceding node span |
| State validation error (`state_validation_error`) at entry | `ERROR` | the §4 category identifier; status applied to the invocation span (no node has run yet) |
| State validation error (`state_validation_error`) at a node boundary | `ERROR` | the §4 category identifier; status applied to the failing node's span (per the SHOULD-validate-at-node-boundaries rule in graph-engine §2) |
| State validation error (`state_validation_error`) at exit | `ERROR` | the §4 category identifier; status applied to the invocation span (failure is at the framework boundary, not tied to any node) |
| Node calls `suspend()` per suspension §3 | `SUSPENDED` (logical) | logical status distinct from OK and ERROR; suspension is intentional, not a failure. See *Suspended status mapping* below. Applies to both the suspending node's span and the invocation root span (both close at suspend time per §4.1's *Span timing*). |

When a span is set to `ERROR`, an OTel exception event MUST be recorded on the span carrying the
exception's class name and message; the exception's stack trace SHOULD be attached when the
language's OTel SDK supports it. The next paragraph is an exception to this rule: it withholds the
message and the stack trace on a provider span when `disable_provider_payload` is `true`.

On a provider span (the LLM, embedding, rerank and tool spans of §5.5), `disable_provider_payload`
governs the message and the stack trace (§5.5.4). With the flag `true`, the event MUST carry the
exception's class name as `exception.type` and MUST NOT carry `exception.message` or
`exception.stacktrace`. With the flag `false`, the rule above applies, and §5.5.5 caps the message and
the stack trace.

**Failed provider spans.** A failed provider span's status is `ERROR`. Its status description is a
classification under every posture, and MUST NOT be the exception message. A failed LLM, embedding or
rerank span MUST carry the error category its attempt failed with (llm-provider §7, retrieval-provider
§7) as `openarmature.error.category`. Its status description MUST be that category, and MUST be omitted
when the span carries none. On a tool span, which has no category (§5.5.12), the description MUST be the
span's `error.type` value, and MUST be omitted when the span carries no `error.type`.

**Suspended status mapping.** The logical `SUSPENDED` status above is the spec's third-category
outcome alongside `OK` and `ERROR`. OTel's native status code field has only `UNSET`, `OK`, and
`ERROR` — implementations MUST map the logical `SUSPENDED` to OTel `OK` plus an
`openarmature.outcome = "suspended"` span attribute on both the suspending node's span and the
invocation root span. The suspending node's span additionally carries the suspension-attribute
set per §5.8. Other observability backends MAY use a native suspended status if their data model
supports one (e.g., a Trace status enum on Langfuse-side mappings); the spec defines the logical
status, not the per-backend physical representation.

The three `state_validation_error` rows above attribute the failure to exactly one span — the
specific span where the validation occurred. The invocation span inherits `ERROR` via standard
OTel parent-status-from-failed-children propagation when any of these fail, but the spec does
NOT explicitly mark the invocation span ERROR for the node-boundary case (the inheritance is
sufficient — explicit duplicate attribution would create noise without adding diagnostic value).

**Detached invocation span status.** A detached invocation span (per §4.4) carries the **detached
unit's** outcome status per the §4.2 table — `OK` when the detached subgraph / fan-out instance
completes successfully, `ERROR` (with the §4 category and an OTel exception event) when it raises.
This is distinct from the parent invocation span's status, which reflects the whole `invoke()`
outcome. When a detached subgraph raises, the failure surfaces on **two** spans — the parent's
subgraph-dispatch span (per §4.4's "reflects the subgraph's outcome via §4.2" rule) and the
detached invocation span (per this note). This is correct, not double-attribution noise: the two
spans live in different traces and each is the authoritative status carrier for its own trace's
view of the dispatch — the parent trace records "the dispatch failed," the detached trace records
"this invocation errored."

### 4.3 Parent-child rules

Spans are parented as follows, using the §6 `namespace` and the enclosing-lineage chains `fan_out_index_chain` / `branch_name_chain` (the scalar `fan_out_index` / `branch_name` are the innermost values of those chains — sufficient for a single-level or top-level event, where the chain reduces to the scalar or empty; nested concurrency requires the full chains per §4.1 / §6):

- A node event with `namespace = [name]` and `parent_states = []` corresponds to an outermost-graph
  node. Its span's parent is the invocation span.
- A node event with `namespace = [outer_sub, inner_name]` corresponds to a node inside a subgraph.
  Its span's parent is the subgraph span for `outer_sub`.
- A node event with `namespace = [outer_sub, even_inner_sub, inner_inner_name]` corresponds to a
  node inside a doubly-nested subgraph. Its span's parent is the doubly-nested subgraph span.
- A node event with `fan_out_index` populated corresponds to a node inside a fan-out instance.
  Its span's parent is the fan-out instance span (one per `fan_out_index_chain` value — i.e. per
  enclosing-instance lineage, so a fan-out nested in an outer instance has one instance span per
  outer instance, not one shared across them).
- A node event with `branch_name` populated corresponds to a node inside a parallel-branches
  branch. Its span's parent is the per-branch dispatch span (one per `branch_name_chain` value within
  the parallel-branches node's execution) — a span synthesized by the OTel observer between the
  parallel-branches node span and the branch's inner-node spans. See §5.7 for the dispatch span's
  attributes and §6 for the observer synthesis behavior.
- A node event with `attempt_index > 0` corresponds to a retry attempt. Each attempt produces its
  own node span — the spans for attempts 0..N-1 are siblings sharing the same parent (typically
  the invocation span, subgraph span, fan-out instance span, or per-branch dispatch span
  depending on context).

When a node event has BOTH `fan_out_index` AND `branch_name` populated (a node inside a
parallel-branches branch nested in a fan-out instance, or vice versa — graph-engine §6
explicitly allows both), the immediate parent span is the **innermost** containing wrapper
among the per-branch dispatch span and the fan-out instance span — determined by namespace
ancestry depth (each wrapper's namespace position fixes its ancestor depth in the trace tree).
The other span is a higher ancestor in the trace tree, not the immediate parent. The single-
population bullets above describe the common case; this rule handles the mixed-nesting case.

The invariant `len(parent_states) == len(namespace) - 1` from §6 is preserved by this mapping: each
parent-state entry corresponds to exactly one ancestor span. The `attempt_index`, `fan_out_index`,
and `branch_name` fields disambiguate sibling spans at the same hierarchy level; for a node nested
inside concurrent enclosing fan-out instances or branches, the full `fan_out_index_chain` /
`branch_name_chain` (§6) is required, since the innermost scalar can coincide across the enclosing
instances — this is the keying basis in §4.1 / §6.

**Suspended-resume invocation spans.** A suspension-resume invocation (per suspension §7) reuses
the suspended invocation's `invocation_id` from the paused record. The resume opens a new
invocation span carrying the same `invocation_id` value as the suspended invocation span; the
suspend and resume spans are correlated by shared `openarmature.invocation_id` (per §5.1). OTel
observers SHOULD additionally link the resume invocation span to the suspended invocation span
via OTel's span-link mechanism or a parent-of relationship per OTel conventions. Whether the
resume span is a continuation of the suspend span or a sibling under a shared trace is
backend-mapping-dependent; the spec defines the correlation invariant (shared `invocation_id`),
not the per-backend physical representation. This rule applies only to suspension-resume per
suspension §7; checkpoint-resume per pipeline-utilities §10.4 mints a fresh `invocation_id` and
therefore opens an unrelated invocation span (correlated to the original via shared
`correlation_id` per §3.1, not via shared `invocation_id`).

**Detached-dispatch invocation spans.** A detached subgraph or fan-out (per §4.4) renders its
spans into a separate trace rooted in its own `openarmature.invocation` span. That detached
invocation span carries the **same** `openarmature.invocation_id` as the parent invocation —
detached mode is an observer-side trace-rendering choice, not an engine-level invocation boundary,
so the run's identity is unchanged. The parent and detached invocation spans are correlated by
shared `openarmature.invocation_id` (per §5.1), the same correlation mechanism as *Suspended-resume
invocation spans* above; they additionally carry the OTel `Link` from the parent's dispatch span to
the detached trace (per §4.4). The detached trace's **distinct** identity is its `trace_id` (a
per-backend rendering identifier — a fresh OTel `trace_id`, a distinct Langfuse `trace.id`); the
`invocation_id` is the shared engine-level run identity. This distinguishes detached dispatch from
checkpoint-resume (pipeline-utilities §10.4), which mints a fresh `invocation_id` because it is a
genuinely separate `invoke()` call.

### 4.4 Detached trace mode (opt-in)

The default behavior described in §4.1–§4.3 puts every span produced during a single `invoke()`
call into one trace. This is the right default for typical LLM workloads but breaks down in two
cases: very large fan-outs (thousands of items produce thousands of sibling spans, slowing backend
UIs and complicating filtering) and long-running subgraphs (sampling decisions at the trace root
can drop everything; real-time visibility into intermediate progress is hard while the parent
trace is still open).

For these cases, implementations MUST support a **detached** trace mode, opt-in per subgraph or
per fan-out node. The configuration mechanism is implementation-defined (e.g., a parameter on the
OTel observer's constructor naming detached subgraph and fan-out node names; per-language
ergonomic API). The behavioral contract is what follows, regardless of how the user expresses the
opt-in.

When a subgraph or fan-out is configured as **detached**:

- The implementation creates a new OTel `SpanContext` (new `trace_id`) at the subgraph's or
  fan-out's entry — distinct from the parent's invocation `trace_id` — and opens an
  `openarmature.invocation` span as the **root span of that new trace**.
- The detached invocation span carries the §5.1 invocation-span attribute set:
  `openarmature.invocation_id` set to the **same value** as the parent invocation (it is the same
  `invoke()` call — see §4.3 *Detached-dispatch invocation spans*); `openarmature.graph.entry_node`
  set to the detached unit's entry node (the subgraph's entry node, or the fan-out instance
  subgraph's entry node) — §5.1's "entry node name of the outermost graph" resolves **per trace**
  under detached mode, and the outermost graph of a detached trace is the detached subgraph itself;
  `openarmature.graph.spec_version`, `openarmature.implementation.name`, and
  `openarmature.implementation.version` per §5.1, identical to the parent's (they are
  runtime-identity constants for the same run).
- The parent's subgraph-dispatch span (or fan-out node span) is opened in the parent's
  invocation trace as usual, BUT carries an OTel `Link` whose target is the new detached
  `trace_id` (now rooted in the detached invocation span). The link associates the parent's record
  of "this subgraph dispatched" with the detached trace's full record of "this is what happened
  inside" without parent-child semantics.
- The detached unit's spans — the subgraph span, its inner-node spans, nested subgraph spans, retry
  attempt spans, LLM provider spans — nest **under** the detached invocation span, following the
  normal §4.3 parent-child rules within the detached trace. They are NOT children of the parent's
  invocation span.
- The parent's subgraph-dispatch span ends when the subgraph completes (per §4.1 timing rules)
  and reflects the subgraph's outcome via §4.2 status mapping. Status propagation across the
  trace boundary uses OTel's standard link semantics — the parent's status reflects the
  parent's view of the dispatch outcome. (The detached invocation span carries the detached unit's
  own status per §4.2's *Detached invocation span status* note.)
- For detached **fan-out**: each instance gets its OWN trace (one trace per instance), and each
  instance trace roots in its own detached invocation span carrying the same shared `invocation_id`
  and the instance subgraph's entry node. The fan-out instance span (named after the fan-out node,
  carrying `openarmature.node.fan_out_index` per §4.5 / §5.4) nests directly under the per-instance
  detached invocation span; the instance's inner-node spans nest under that. The fan-out node's span
  in the parent trace carries one Link per instance trace. Detaching at the fan-out level
  effectively turns N concurrent instances into N concurrent traces with N links from the fan-out
  node. The per-instance trace shape:

  ```
  <instance trace i>
    openarmature.invocation          ← detached root; shared invocation_id; entry = instance subgraph entry
      per_document_scoring           ← fan-out instance span; openarmature.node.fan_out_index = i
        score
  ```

When a subgraph or fan-out is **NOT** configured as detached (the default), §4.1–§4.3 nested
behavior applies — everything in one trace.

**Composition with `attempt_index`.** Retry attempt spans live in the same trace as their parent
node — `trace_isolation` does NOT apply per-attempt; it applies per-subgraph or per-fan-out. A
retried node inside a detached subgraph produces sibling attempt spans inside the detached trace.

**Composition with nested subgraphs.** Detached mode applies at the subgraph or fan-out where it
is configured. A detached subgraph that itself contains a non-detached inner subgraph keeps the
inner subgraph nested within the (now-detached) outer subgraph's trace. A detached subgraph that
contains a detached inner subgraph produces three separate traces (parent, outer detached, inner
detached) with two Links.

**Configuration example** (informative; the API is per-language): the OTel observer is
constructed with the set of subgraph names to detach (`detached_subgraphs`, e.g.
`["long_running_workflow"]`) and the set of fan-out names to detach (`detached_fan_outs`, e.g.
`["per_document_scoring"]`), then attached to the graph like any other observer.

The implementation looks up the relevant set when entering a subgraph or fan-out by name and
creates the detached trace if matched. Other detachment-configuration shapes (decorator,
graph-builder argument, etc.) are equivalently valid as long as the behavioral contract above
holds.

### 4.5 Span names

Span names are how OTel trace UIs identify each span in lists, search results, and aggregations.
Implementations MUST use these names for spans they emit:

| Span type | Span name |
|---|---|
| Invocation span | `"openarmature.invocation"` (constant) |
| Node span | The node's registered name in its containing graph (e.g., `"summarize_doc"`, `"score_relevance"`) |
| Subgraph span (a regular subgraph node) | The SubgraphNode's name in the parent graph |
| Fan-out node span (the parent dispatch span) | The fan-out node's name in the parent graph |
| Fan-out instance span (each instance's subgraph dispatch) | The fan-out node's name in the parent graph; disambiguated from the fan-out node span and from siblings by the `openarmature.node.fan_out_index` attribute and parent-child hierarchy |
| LLM provider span | `"openarmature.llm.complete"` (constant) |
| Retry attempt spans | Same name as the wrapped node; disambiguated from sibling attempt spans by the `openarmature.node.attempt_index` attribute |

Rationale: trace UIs display span names prominently. User-named spans (node, subgraph, fan-out)
let users find their familiar labels in the UI without indirection — "I see a span called
`summarize_doc`, that's the one I wrote." Framework-emitted spans that are not user-named
(invocation, LLM provider) use a constant `openarmature.*` prefix so they're identifiable as
framework emissions without colliding with user-chosen names. Cardinality concerns are
typically not a problem for LLM workflows (10–50 nodes per pipeline, not thousands); backends
needing low-cardinality aggregations build them from the `openarmature.node.name` attribute
(per §5.2) instead.

The constant span name `openarmature.invocation` applies to **every** invocation span, including
detached-trace roots (§4.4); multiple `openarmature.invocation`-named spans MAY coexist across the
traces of a single invocation, disambiguated by `trace_id`.

### 4.6 Turn-level wrapper span (harness capability)

When an OpenArmature graph runs inside a deployment runtime via a harness (per the harness
capability spec), the harness MAY open a **turn-level wrapper span** around the `invoke()` call.
The invocation root span (per §4.1) becomes a child of the turn span; the trace hierarchy from
root to leaf becomes:

```mermaid
flowchart TB
    turn["turn span (harness)"]
    turn --> inv["invocation span (this spec, §4.1)"]
    inv --> nodes["node spans"]
    nodes --> more["..."]
```

The turn span MUST carry whatever turn-level attributes the harness deems useful for trace
correlation (`openarmature.session_id` per §5.6 in sessioned mode; signal descriptor attributes
per §5.8 on signal-resume turns). The span name and additional attributes are harness-
implementation-defined.

This wrapper span is OPTIONAL — harnesses MAY skip it if the runtime already provides a
transport-level parent span (e.g., an OTel-instrumented FastAPI adds a request span; the
invocation span becomes its child directly). The wrapper exists so trace UIs can scope traces to
turns when a runtime-level parent is absent. See the harness capability spec for the contract.

## 5. Attribute namespace

All openarmature-emitted attributes use the prefix `openarmature.`. The mapping defines the
following normative attribute keys; implementations MUST emit each on the spans listed.

### 5.1 Invocation span attributes

- `openarmature.invocation_id` — string. A unique identifier for this invocation.
  **Caller-supplied or framework-generated.** When the caller supplies an id at invoke time, the
  framework uses it verbatim; a caller-supplied id MAY be any non-empty URL-safe string. When the
  caller does not supply one, the framework MUST generate a UUIDv4 (canonical 36-character form:
  `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`). The UUIDv4 format mandate applies only to the
  framework-generated case, so not supplying an invocation id produces consistent UUIDv4 output
  across implementations (dashboard queries, log searches, and cross-tool correlation assume the
  same shape). Backends that derive a fixed-width identifier from `invocation_id` (e.g., the
  Langfuse `trace.id` per §8.4.1) define their own derivation for non-UUID values.
- `openarmature.graph.entry_node` — string. The entry node name of the outermost graph.
- `openarmature.graph.spec_version` — string. The version of the openarmature-spec the
  implementation targets (e.g., `"0.7.0"`). Sourced from the implementation's package metadata.
- `openarmature.implementation.name` — string. The OA implementation that emitted the
  invocation. Canonical values match each language's package-registry shape:
  `"openarmature-python"` (PyPI), `"openarmature-typescript"` (npm), per-language equivalents
  for future ports under the `openarmature-<language>` convention. Implementation-emitted; never
  caller-supplied (reserved per §3.4). Stable per implementation; never null.
- `openarmature.implementation.version` — string. The OA implementation's release identifier,
  sourced from the implementation library's package metadata in the language-idiomatic way
  (Python: `openarmature.__version__`; TypeScript: `package.json` `version` field; per-language
  idiomatic equivalents otherwise). Implementation-emitted; never caller-supplied (reserved per
  §3.4). Never null. Pre-release tags (e.g., `"0.12.0-rc.1"`) MAY appear; the spec does NOT
  mandate semver vs CalVer vs any specific versioning discipline — the value matches the
  package's release identity in whatever shape the package registers under.

**Always-emit invariant.** `openarmature.implementation.name` and
`openarmature.implementation.version` MUST be emitted on every invocation span regardless of
the `disable_state_payload`, `disable_provider_payload`, or any other observer-level privacy knob.
These attributes describe the OA runtime itself — they are runtime-identity constants, not
runtime data. The privacy-knob framing applies to runtime data (caller state, LLM messages,
etc.), not to runtime identity. The pattern is parallel to `openarmature.graph.spec_version`
(above) and `openarmature.correlation_id` (§3.1 / §5.6) — all four mandated, all four
always-emit, all four implementation-emitted (not caller-supplied). The §8.4.1 Langfuse-mapping
rows derived from these attributes inherit the same always-emit invariant.

Canonical implementation-name values per language follow the package-registry shape so
operators can copy the name directly into the registry's search box without transliteration:

| Implementation | `openarmature.implementation.name` value | `openarmature.implementation.version` source |
|---|---|---|
| openarmature-python | `"openarmature-python"` | `openarmature.__version__` |
| openarmature-typescript | `"openarmature-typescript"` | `package.json` `version` field |
| Future language ports | `"openarmature-<language>"` (matches PyPI / npm / cargo / etc. naming for that ecosystem) | language-idiomatic package-metadata source |

**Multiple invocation spans per run (detached mode).** A single invocation MAY produce more than
one `openarmature.invocation` span when detached trace mode (§4.4) is in use — one in the parent
trace and one at the root of each detached trace — all carrying the same
`openarmature.invocation_id`. The always-emit invariant above applies to **each** invocation span:
every invocation span, in the parent trace or a detached trace, carries the §5.1 attribute set
(`openarmature.implementation.name` / `.version`, `openarmature.graph.spec_version`,
`openarmature.invocation_id`, `openarmature.graph.entry_node`). Of these,
`openarmature.invocation_id`, `openarmature.graph.spec_version`, and
`openarmature.implementation.name` / `.version` are identical across all of an invocation's
invocation spans (they are run-identity constants); `openarmature.graph.entry_node` is the
exception, evaluated **per trace** (§4.4) — the parent invocation span carries the outermost
graph's entry node, while each detached invocation span carries its detached unit's entry node.
`openarmature.correlation_id` also
appears on every detached invocation span, but as a §5.6 cross-cutting attribute (on every span of
the invocation per §3.1 / §5.6), not as a member of the §5.1 set. No per-context caveat is needed
on the §5.1 invariant because a detached trace always has an invocation span at its root.

### 5.2 Node span attributes

Required on every node span:

- `openarmature.node.name` — string. The node's name in its immediate containing graph.
- `openarmature.node.namespace` — string array. The §6 `namespace` field, as an OTel string array.
  Implementations MUST NOT join the namespace into a single string at the OTel boundary.
- `openarmature.node.step` — int. The §6 `step` field.

- `openarmature.node.attempt_index` — int. The §6 `attempt_index` field. `0` for nodes not wrapped
  by retry middleware; `0..N-1` across the N spans produced by an N-attempt retry.

When the node fails:

- `openarmature.error.category` — string. The §4 category identifier (e.g., `node_exception`,
  `reducer_error`). Set on the `completed` span only; `started` spans never carry an error
  attribute.

### 5.3 Subgraph span attributes

Required on every subgraph span:

- `openarmature.node.name` — string. The name of the `SubgraphNode` in the parent graph.
- `openarmature.subgraph.name` — string. The compiled subgraph's name (if the implementation tracks
  one) or the empty string. Optional in practice; populated when available.

### 5.4 Fan-out span attributes

The following attributes MUST appear on fan-out instance spans (per pipeline-utilities §9):

- `openarmature.node.fan_out_index` — int. The §6 `fan_out_index` for this instance.
- `openarmature.fan_out.parent_node_name` — string. The fan-out node's name in the parent graph.

Fan-out node spans (the parent of the per-instance subgraph spans) carry:

- `openarmature.fan_out.item_count` — int. The resolved instance count (matches the `count_field`
  value when configured; matches `len(items_field)` in items_field mode).
- `openarmature.fan_out.concurrency` — int. The resolved concurrency bound (or a sentinel int for
  unbounded; `0` is RECOMMENDED).
- `openarmature.fan_out.error_policy` — string. One of `"fail_fast"` or `"collect"`. Useful for
  filtering traces by policy.

Implementations source these attributes from the corresponding graph-engine §6 `NodeEvent`
fields, preserving the two-span-category distinction above:

- **Fan-out node span attributes.** `openarmature.fan_out.item_count`,
  `openarmature.fan_out.concurrency`, and `openarmature.fan_out.error_policy` go on the
  fan-out node span. Sourced from `event.fan_out_config` on the fan-out node's own
  `started`/`completed` events.
- **Fan-out instance span attributes.** `openarmature.fan_out.parent_node_name` goes on the
  per-instance fan-out instance spans (not on the fan-out node span). It is also surfaced via
  `event.fan_out_config` on the fan-out node's `started` event, but per-instance events don't
  themselves carry `fan_out_config` — the observer caches the value from the fan-out node's
  started event and applies it when synthesizing each per-instance instance span.
  `openarmature.node.fan_out_index` also goes on per-instance instance spans (and on
  inner-node spans nested below); it is sourced directly from `event.fan_out_index` on the event the
  span is built from. For an inner-node span that is the node's own event. For a synthesized instance
  span it is the **triggering event** per the synthesis rule below, which under §6's trigger may be a
  provider event rather than an inner-node one; every event kind that trigger reaches carries
  `fan_out_index`, so the sourcing holds for all of them.
- **Fan-out instance span synthesis.** An observer **MUST** synthesize the instance span on the
  **first event that needs it**, on the same terms §6 states for the per-branch dispatch span: an
  inner node's `started` event, or any event whose span resolves under §5.5's *Lineage-resolved
  parent* to that instance, whichever arrives first. A later event that would also have triggered
  synthesis **MUST** reuse the existing span rather than create a second one. Stated here so the two
  dispatch-span kinds are governed symmetrically rather than one pinned and the other silent.

The per-instance span layout (one per-instance subgraph span as a child of the fan-out node
span, with inner-node spans nested below) is required by §4 for both detached and
non-detached fan-out modes — the only behavioral difference between detached and non-detached
is the trace-id treatment per §4.4, not the per-instance layout.

### 5.5 LLM provider attributes

Implementations of the llm-provider capability (per llm-provider §5 / proposal 0006), when paired
with an OTel observer per this mapping, MUST emit a span per LLM provider attempt: one span per
`complete()` call when call-level retry is not configured (the default — preserving the
existing single-span framing), and one span per attempt when call-level retry per llm-provider
§7.1 produces N attempts. The per-attempt spans are siblings parented
under the calling node's span (resolved per *Lineage-resolved parent* below — including the orphan
fallback when that span is not the call's immediate enclosure), disambiguated by the
`openarmature.llm.attempt_index` attribute
(per §5.5 below). This is a cross-capability coupling: any implementation that ships both
llm-provider and the OTel mapping MUST wire them together so that LLM calls are not invisible
in the OTel trace. Production observability has no gaps by default rather than hoping the user
remembered to instrument LLM calls. The §6 TracerProvider-isolation requirement prevents this from duplicating spans with
external auto-instrumentation libraries (OpenInference, opentelemetry-instrumentation-openai,
etc.), which write to the OTel global provider while openarmature writes to its private one.

**Opt-out for external-instrumentation-only setups.** Implementations MUST support disabling
the openarmature-emitted LLM provider span — a configuration parameter on the OTel observer
(implementation-defined ergonomics; e.g., `disable_llm_spans: true`). This serves the explicit
case where the user prefers their external auto-instrumentation library as the canonical source
of LLM spans and wants openarmature to stay out of that lane. With the flag enabled, the OTel
observer skips the §5.5 span entirely; all other spans (node, subgraph, fan-out, etc.) continue
to emit normally per their respective rules. See §5.5.4 for the additional payload and GenAI
semconv opt-out flags introduced by proposal 0024.

The LLM provider span's parent is the node span of the node that invoked the provider. This
provides direct attribution of LLM calls to the graph nodes they originate from.

**Lineage-resolved parent.** The calling node's span is identified by the event's full lineage
chain — for a node nested inside one or more fan-out instances or parallel branches, the
calling-node span disambiguated by `fan_out_index_chain` / `branch_name_chain` (§6), not the
innermost scalar (which can coincide across concurrent enclosing instances). When the calling
node's span is **not the call's immediate enclosure** — a call issued from middleware (pre- or
post-phase) or a wrapper
rather than the node body — the LLM provider span (and, under call-level retry, its per-attempt
sibling spans) parents under the **nearest enclosing wrapper span per the §4.3 parent-child
rules**, resolved via the chain: the fan-out instance span (the correct *inner* instance identified
by the chain — not the top-level instance, and not a coincidentally-indexed sibling), the
per-branch dispatch span inside a parallel branch, the innermost of the two when both are nested
(§4.3's mixed-nesting rule), the subgraph span inside a subgraph, otherwise the invocation span.
The span MUST NOT parent under a shared fan-out node span, a shared parallel-branches node span, or
the invocation span when a more-specific enclosing wrapper (per §4.3) **encloses the call**. This
rule is shared by the embedding (§5.5.8), tool-execution (§5.5.11), and rerank (§5.5.13) spans.

**Resolution is structural.** The enclosing wrapper is determined by the call's position in the graph, not
by which spans an observer has materialized at the moment it resolves the parent. A call issued from
middleware or a wrapper anywhere inside a parallel branch, whether the branch's own middleware
(pipeline-utilities §11.7) or middleware around a node within it, is inside that branch, and its enclosing
wrapper is that branch's per-branch dispatch span. A call issued from middleware or a wrapper anywhere
inside a fan-out instance, whether the instance's own middleware (pipeline-utilities §9.7) or middleware
around a node within it, is inside that instance, and its enclosing wrapper is that fan-out instance span.

Where a call is inside **both**, the two sentences above do not compete: the enclosing wrapper is the
**innermost** of the two, per §4.3's mixed-nesting rule, exactly as for a call resolved through the chain
above. Each sentence states which wrapper a given nesting places the call inside, not that it outranks
another the call is also inside.

This rule binds **where the event's lineage identifies the enclosing instance or branch**. Where it does
not, because the middleware ran outside the engine's per-instance or per-branch scope and
pipeline-utilities **§6.3** leaves resolving the event's lineage to the wrapped instance or branch a
SHOULD rather than a MUST, the observer **MUST** parent the span under the nearest enclosing wrapper its
lineage does identify, and §5.5's MUST NOT against the shared node span and the invocation span does not
apply to that case. The carve-out is bounded by that SHOULD: it reaches only a call whose lineage does
not resolve to the instance or branch, never a call whose lineage does and whose parent an implementation
would simply prefer to place elsewhere.

An implementation **MUST NOT** select a different parent because a wrapper span has not yet been created,
and **MUST NOT** let the selected parent depend on the ordering between the triggering event and any other
event.

**Baseline attributes (v0.7.0).** The following attributes are emitted on every LLM provider
span unless the span itself is suppressed via `disable_llm_spans`:

- `openarmature.llm.model` — string. The model identifier the provider is bound to.
- `openarmature.llm.finish_reason` — string. The llm-provider §6 `finish_reason` from the response.
- `openarmature.llm.usage.prompt_tokens`, `openarmature.llm.usage.completion_tokens`,
  `openarmature.llm.usage.total_tokens` — int. From the response's usage record. Omit when null.
- `openarmature.llm.attempt_index` — int. The retry-attempt index for the LLM call, where `0`
  is the first attempt and `0..N-1` covers the N spans produced by an N-attempt call-level
  retry per llm-provider §7.1. Emitted on every LLM provider span; defaults to `0` when
  call-level retry is not configured on the `complete()` call (a single attempt produces a
  single span with `attempt_index = 0`). Paralleled with `openarmature.node.attempt_index`
  per §5.2 for node-level retry; the two attributes are independent (a per-call retry attempt
  `0` MAY be nested under a node-level attempt `1`, etc.). The attribute lives in the
  `openarmature.llm.*` namespace per the §5.5.2 framing precedent; if the OpenTelemetry GenAI
  semconv adds a stable `gen_ai.*` equivalent in a future release, a follow-on proposal MAY
  mirror this attribute to both namespaces per the §5.5.3 / §5.5.3.1 mirror pattern.
- `openarmature.llm.retry_reason`: string. Why this attempt was scheduled, from the failure of the attempt
  before it (llm-provider §7.1): `transient`, `reask` or `structured_output_invalid`. It **MUST** be set on
  every LLM provider span whose `openarmature.llm.attempt_index` is 1 or more, and **MUST NOT** be set on
  attempt 0. Not gated by `disable_provider_payload`.
- `openarmature.llm.structured_output.path` (string). The call's `structured_output_path` (graph-engine
  §6). When a `response_schema` was supplied and a request was dispatched (graph-engine §6), it **MUST** be
  set on the LLM provider span; otherwise it **MUST NOT** be set. A classification, not payload: not gated by
  `disable_provider_payload`.
- `openarmature.error.category`: string. On a failed attempt's span, the llm-provider §7 category the attempt
  failed with, as §4.2 *Failed provider spans* requires. Not gated by `disable_provider_payload`.

The remainder of §5.5 extends the attribute set across several sub-subsections: input/output
payload (§5.5.1, default-off), `RuntimeConfig` request parameters under the OpenTelemetry GenAI
semantic conventions (§5.5.2), a minimum set of GenAI semconv response attributes (§5.5.3 — with
OA-namespaced cache attributes in §5.5.3.1 per proposal 0047), the two opt-out flags governing
payload and GenAI semconv emission (§5.5.4), the truncation contract governing payload byte
length (§5.5.5), cross-implementation consistency rules (§5.5.6), and the typed LLM completion
event (§5.5.7, per proposal 0049) framing the same data surface in structured-event form. No
existing attribute is renamed; all additions sit alongside the baseline list.

**GenAI semconv attribute adoption (`gen_ai.*`).** The `gen_ai.*` attributes this section emits (the §5.5.2
request parameters and the §5.5.3 / §5.5.8 response attributes) are adopted under the **GenAI de-facto-standard
carve-out** in `GOVERNANCE.md` *External-dependency adoption*: the recognized **core** names — which every
GenAI-aware backend keys on — are emitted directly even though the upstream GenAI semantic conventions are wholly
at Development status (they now live in the dedicated `semantic-conventions-genai` repository), while **peripheral**
Development attributes are mirrored to the `openarmature.*` namespace (§5.5.3.1) until they are Stable or
demonstrably ubiquitous. The deciding line is recognition by the installed base, not the upstream maturity label.
Per the **post-adoption retention** rule, an adopted name is kept even if upstream later renames or removes it — see
`gen_ai.system` in §5.5.3, retained despite its upstream removal in favor of `gen_ai.provider.name`.

#### 5.5.1 Input/output payload attributes (default-off)

When the LLM payload-emission flag is enabled (per §5.5.4), implementations MUST emit the
following attributes on the LLM provider span:

- `openarmature.llm.input.messages` — string. The messages list sent to the provider,
  JSON-encoded per the llm-provider §3 message shape. Each message is serialized as
  `{role, content, tool_calls?, tool_call_id?}`. Content blocks (per llm-provider §3.1) are
  serialized with the discriminator (`{type, text}` for text blocks,
  `{type, source, media_type?, detail?}` for image blocks) — but inline image bytes are replaced
  with a placeholder per §5.5.5. The serialization MUST be deterministic for identical inputs
  *within an implementation* — i.e., the same implementation with the same input MUST produce
  identical bytes. Cross-implementation bytewise stability (Python and TypeScript producing
  identical bytes for the same input) is NOT required by this specification — JSON encoding rules
  vary across language standard libraries (number formatting, string escaping, key-ordering
  details), and mandating bytewise equality across implementations would require a canonical
  JSON scheme like RFC 8785 JCS, which is out of scope here. Implementations MUST sort object keys
  lexicographically and MUST emit UTF-8-encoded output without insignificant whitespace; the
  conformance fixtures assert that the attribute parses to an equivalent §3 message structure
  rather than bytewise equality.

- `openarmature.llm.output.content` — string. The assistant's response content verbatim, as
  returned by the provider in the §6 `message.content` field. Emitted only when `message.content`
  is non-empty (assistant messages with only `tool_calls` and empty content MUST NOT emit this
  attribute). When `Response.parsed` is populated (per llm-provider §6, structured output), this
  attribute carries the unparsed `message.content` string, NOT a re-serialization of `parsed` —
  matching the llm-provider §6 rule that `message.content` is verbatim.

- `openarmature.llm.output.tool_calls` — string. The assistant message's output `tool_calls`
  (llm-provider §3), JSON-encoded as `[{id, name, arguments}, ...]` — the same encoding the §5.5.5
  *Tool-call serialization* rule defines for `tool_calls` inside `openarmature.llm.input.messages`,
  applied to the output side. Emitted only when the assistant message carries tool calls (the
  output-side analogue of `output.content`'s emit-only-when-non-empty rule). This is the output-side
  home for the model's tool-call request: `output.content` (text) and `output.tool_calls` (tool
  calls) together make the output payload symmetric with the full-message input payload. The
  *which*-tools question is answerable without payload via the ungated identity projections
  `openarmature.llm.output.tool_calls.count` / `.names` / `.ids` (§5.5.10).

- `openarmature.llm.request.extras` — string. The `RuntimeConfig` extras container (the
  undeclared pass-through keys llm-provider §6 permits), JSON-encoded as an object.
  Emitted only when the container is non-empty. This attribute is OA-shape (the extras container is
  the spec's structure, not the GenAI semconv's); it is grouped with payload because it MAY contain
  provider-specific parameters that warrant the same default-off treatment as messages.
  Implementations MAY choose to gate `request.extras` separately from `input.messages` /
  `output.content` / `output.tool_calls`; the default is to gate all four under the same flag.

All four payload attributes are subject to the §5.5.5 truncation contract.

#### 5.5.2 Request parameters

Implementations MUST emit the following attributes on the LLM provider span when the
corresponding `RuntimeConfig` (§6 of llm-provider) field is set on the request, unless the GenAI
semconv opt-out is enabled (per §5.5.4):

- `gen_ai.request.temperature` — double. Mapped from `RuntimeConfig.temperature`.
- `gen_ai.request.max_tokens` — int. Mapped from `RuntimeConfig.max_tokens`.
- `gen_ai.request.top_p` — double. Mapped from `RuntimeConfig.top_p`.
- `gen_ai.request.seed` — int. Mapped from `RuntimeConfig.seed`.
- `gen_ai.request.frequency_penalty` — double. Mapped from `RuntimeConfig.frequency_penalty`.
- `gen_ai.request.presence_penalty` — double. Mapped from `RuntimeConfig.presence_penalty`.
- `gen_ai.request.stop_sequences` — string array. Mapped from `RuntimeConfig.stop_sequences`.
  Both the OA declared field and the GenAI semconv attribute use the same name; the OpenAI
  request-body field is `stop` (translated by §8.1 of llm-provider). Implementations MUST emit
  the list verbatim, preserving order.

When the corresponding `RuntimeConfig` field is not set (or no `RuntimeConfig` applies to the
request this span describes), the implementation MUST NOT emit the attribute. The absence of an
attribute means "the field was not supplied for the request this span describes," distinct from "the
field was supplied with a zero value." Under call-level retry each attempt's span describes its own
request, after any per-attempt override (llm-provider §7.1).

These attributes use the GenAI semconv namespace directly (no `openarmature.llm.request.*`
parallel). Rationale: `temperature`, `max_tokens`, `top_p`, and `seed` are cross-vendor LLM
parameters with no OpenArmature-specific semantics. The GenAI semconv names for these are settled
in the upstream specification and are the names every LLM-aware OTel backend reads. Adding
OA-prefixed parallels would be pure duplication.

This establishes a precedent that future cross-spec touchpoints follow: **the OpenArmature
attribute namespace is normative for attributes encoding OA-specific state (correlation_id,
prompt identity, error category, fan-out index, etc.); the GenAI semconv namespace is used
directly for cross-vendor LLM parameters and response metadata when the semconv name is stable.**

#### 5.5.3 GenAI semconv response attributes

Implementations MUST emit the following attributes on the LLM provider span unless the GenAI
semconv opt-out is enabled (per §5.5.4):

- `gen_ai.system` — string. The LLM system identifier, per the GenAI semconv enum (`"openai"`,
  `"anthropic"`, `"vllm"`, `"lm_studio"`, etc.). Implementations MUST allow this value to be
  configurable per provider instance. The OpenAI-compatible provider (§8.1 of llm-provider) MUST
  default this value to `"openai"`; callers using the OpenAI-compatible provider with a
  non-OpenAI endpoint (vLLM, LM Studio, llama.cpp server, etc.) MUST be able to override this
  default to the appropriate system identifier. Specific override mechanism (constructor
  argument, factory method, environment variable) is implementation-defined; the behavioral
  contract is that an override is available and effective.

  Adopted as a core de-facto-standard name (§5.5 *GenAI semconv attribute adoption*); **retained** per the
  `GOVERNANCE.md` *post-adoption retention* rule even though upstream has removed `gen_ai.system` in favor of
  `gen_ai.provider.name` (the installed base still keys on `gen_ai.system`). Migration to `gen_ai.provider.name` is
  deferred to a future proposal.

- `gen_ai.request.model` — string. The model the request was made against — the model
  identifier bound to the provider. Mirrors `openarmature.llm.model`; both emit. Rationale: the
  GenAI semconv requires this name for backend recognition; the OA-namespaced version is
  preserved for backwards compatibility with v0.7.0 fixtures.

- `gen_ai.response.model` — string. The model identifier the provider returned in the response
  (the `model` field on the response body, when the provider populates it). Distinct from
  `gen_ai.request.model` because providers MAY return a more specific model identifier than the
  one requested (e.g., requested `gpt-4o`, response carries `gpt-4o-2024-08-06`). Emitted only
  when the provider returns a non-null response model.

- `gen_ai.usage.input_tokens` — int. The prompt token count from the response's usage record.
  Mirrors `openarmature.llm.usage.prompt_tokens`; both emit. Omit when the counter is null — the record is
  absent, or its `prompt_tokens` is not reported (a provider that reported no usage, or a malformed counter
  per llm-provider §7). Per-field, matching `output_tokens` and the `openarmature.llm.usage.*` mirror.

- `gen_ai.usage.output_tokens` — int. The completion token count from the response's usage
  record. Mirrors `openarmature.llm.usage.completion_tokens`; both emit. Omit when null.

- `gen_ai.response.finish_reasons` — string array. The `finish_reason` values from the response,
  as a single-element array (the llm-provider §6 `Response.finish_reason` is a single string; the
  GenAI semconv defines this as an array to accommodate providers returning multiple choices,
  which OA's §6 shape collapses to one). Mirrors `openarmature.llm.finish_reason` as
  string-scalar; both emit, with the GenAI version always wrapped in a one-element array.

- `gen_ai.response.id` — string. The response identifier the provider returned (the `id` field
  on the response body), when present. Useful for cross-referencing OA spans with provider-side
  billing or audit logs. Emitted only when the provider returns a non-null id.

##### 5.5.3.1 OA-namespaced cache attributes (stable-only mirror)

When the llm-provider §6 `Response.usage` cache-stat fields are populated, implementations MUST
emit the following attributes on the LLM provider span:

- `openarmature.llm.cache_read.input_tokens` — int. Sourced from
  `Response.usage.cached_tokens`. The count of input tokens that hit a prefix cache for this
  call. Emitted only when the `Response.usage.cached_tokens` field is populated (the provider
  reported a cache-read count, including the "reported miss" case of `0`); absent when the §6
  field is absent (the provider did not report cache statistics, e.g., vLLM without
  `--enable-prompt-tokens-details`, or any provider with no cache reporting).

- `openarmature.llm.cache_creation.input_tokens` — int, optional. Sourced from
  `Response.usage.cache_creation_tokens`. The count of input tokens written to the cache during
  this call. Emitted only when the §6 field is populated; absent otherwise. Populated when the
  provider reports a cache-write count, as llm-provider §8.1 and §8.2 do, and absent when it does
  not, as §8.3 does.

- `openarmature.llm.cache_creation.long_ttl.input_tokens`: int, optional. Sourced from
  `Response.usage.cache_creation_long_ttl_tokens`: the part of the cache-creation count written with
  the `long` lifetime class (llm-provider §6 *Prompt caching*). Emitted only when the §6 field is
  populated; absent otherwise.

All three attributes follow the existing `disable_genai_semconv` opt-out (§5.5.4) — emission is
suppressed when GenAI semconv attributes are suppressed, because the cache attributes are part
of the response-attribute set §5.5.3 governs.

**Stable-only namespace rationale.** The upstream OpenTelemetry GenAI semantic-convention
attributes for these values — `gen_ai.usage.cache_read.input_tokens` and
`gen_ai.usage.cache_creation.input_tokens` — are at **Development** status as of OTel semconv
v1.41.1 (verified 2026-06-01); per the *Stable-only upstream adoption* policy in
`GOVERNANCE.md` (and tracked in `docs/compatibility.md`), OA emits the OA-namespaced parallels
above until the upstream attributes are **Stable or demonstrably ubiquitous** (they are *peripheral* Development
attributes the installed base does not yet broadly key on — distinct from the core de-facto-standard `gen_ai.*`
names §5.5 adopts directly per the carve-out), at which point a follow-on proposal MAY
add the `gen_ai.*` parallels (or migrate to them outright per the policy's cutover guidance).
Until that happens, OA-aware backends read the `openarmature.llm.cache_*.input_tokens`
attributes; cross-vendor OTel backends will gain `gen_ai.*` attribute support only once the
upstream attributes stabilize. No upstream attribute splits cache writes by lifetime, so
`openarmature.llm.cache_creation.long_ttl.input_tokens` has no `gen_ai.*` counterpart to wait for.

#### 5.5.4 Opt-out flags

Implementations MUST support the following observer-level configuration flags (specific
ergonomics — constructor argument, builder method, etc. — are implementation-defined; flag names
below are normative for cross-implementation consistency):

- `disable_provider_payload: bool`, default `true`. When `true`, payload attributes from any
  provider call are NOT emitted — the §5.5.1 LLM payload attributes
  (`openarmature.llm.input.messages`, `openarmature.llm.output.content`,
  `openarmature.llm.output.tool_calls`, `openarmature.llm.request.extras`), the §5.5.8 embedding payload attributes
  (`openarmature.embedding.input.strings`, `openarmature.embedding.request.extras`), the §5.5.11 tool
  payload attributes (`openarmature.tool.call.arguments`, `openarmature.tool.call.result`), and the
  equivalent Langfuse payload fields per §8. When `false`, payload attributes emit per the
  corresponding section, subject to the §5.5.5 truncation contract and per the
  privacy posture documented in §8 for payload-bearing Langfuse observations (embedding §8.4.5, tool §8.4.6). (Renamed from
  `disable_llm_payload` by proposal 0059; the flag's scope broadened to cover payload from any
  provider operation rather than LLM-only. No semantic change beyond the broadened scope;
  default-conservative posture preserved.)

    **Failed-call error message (proposal 0118).** The flag additionally gates a failed provider
    call's harvested exception **text**: the `error_message` field the Langfuse mapping writes to
    `observation.metadata` on a failed Generation / Embedding / Tool / Retriever observation (§8.4.2,
    §8.4.3, §8.4.5, §8.4.6, §8.4.7). When `true`, `error_message` is NOT emitted. Rationale: the
    message is the raised exception's rendered text, harvested runtime content that can embed the very payload the flag
    exists to suppress: it is the failure's human-readable description as the source failure event
    carries it. A `structured_output_invalid` failure's message can quote the model output that
    failed validation, and a provider 4xx can quote the request. A message the flag **permits** to emit is
    payload like any other and is subject to §5.5.5's cap, applied directly by the mapping that writes it
    (§8.7); classifying the message as payload for gating and exempting it from the bound would leave the
    one payload channel with no size limit.

    **`error_type` is NOT gated.** It is a classification token, a vendor error code or an upstream
    exception class name, not harvested runtime text, so suppressing it buys no privacy while removing
    a failure discriminator the caller may have no other source for. A failed observation therefore
    carries `error_type` **wherever the source failure event supplies one**, plus its error **category**
    where one exists (the `observation.statusMessage` enum, §8.4.2), under every posture; `error_message`
    emits only when the flag permits it. `error_type` is an **optional** field whose contract permits
    `null` when no implementation-side type is available (§5.5.12, the permissive contract fixture 073
    asserts), so this governs what the flag may withhold rather than mandating that a type always exist.
    It matters most for a failed **Tool** observation, which has no error category at all (§8.4.6 /
    §5.5.12): gating the type would leave such an observation reaching the default posture with
    `level = "ERROR"` and, even where the provider supplied a type, nothing to tell one failure from
    another.

    **Exception text on the OTel provider spans.** On the OTel observer, the flag also gates the
    exception text on a failed provider span: `exception.message` and `exception.stacktrace` on the
    exception event (§4.2) of an LLM, embedding, rerank or tool span, including each attempt's span
    under call-level retry. When `true`, the event carries `exception.type` and neither of the other
    two. When `false`, the event carries them as §4.2 states, the message as a MUST and the stack trace
    as a SHOULD, both subject to §5.5.5's cap. The stack trace is gated with the message because a
    rendered stack trace commonly repeats the message, and can print a chained cause's message too.
    `exception.type` is a classification, like `error_type`, and is not gated.

    The flag does not reach the exception event on any span other than those four. A graph-mechanism
    span, such as a node, subgraph or invocation span, records the application's own exception under
    §4.2.

    So under the default posture (`true`), neither backend receives a failed provider call's exception
    text when the node body catches the failure. Langfuse carries the error type and category, and the
    OTel provider span carries the exception type and, where the span has one, the category. A failure
    that leaves the node body can also reach the node span's exception record (§6), which this flag does
    not govern, even where middleware around the node then catches it.

    When the call emits a typed failure event, the message of the failure it reports stays there, in the
    `error_message` that graph-engine §6 makes always present. An attempt that call-level retry follows
    with another has no failure event of its own. Its exception goes to the retry configuration's
    `on_retry` callback (llm-provider §7.1).

    A caller who wants the message in a backend sets the flag to `false` on that backend's observer. The
    stack trace is available only on the OTel side, with the OTel observer's flag `false`: §8.4 does not
    allow one on a Langfuse observation.

- `disable_genai_semconv: bool`, default `false`. When `true`, the §5.5.2 request-parameter
  attributes and the §5.5.3 response-attribute set are NOT emitted. When `false` (the default),
  GenAI semconv attributes emit per §5.5.2 and §5.5.3.

The existing `disable_llm_spans` flag (above) MUST continue to behave as specified: when `true`,
the LLM provider span is not emitted at all, and none of the attributes specified in §5.5.1
through §5.5.3 are emitted (they have no span to attach to).

The three flags are independent. Typical configurations:

| Configuration | `disable_llm_spans` | `disable_provider_payload` | `disable_genai_semconv` | Outcome |
|---|---|---|---|---|
| Default (out of the box) | `false` | `true` | `false` | LLM span emits with OA + GenAI semconv attributes; no payload. |
| Maximum visibility | `false` | `false` | `false` | LLM span emits with full payload and all attributes. |
| External auto-instrumentation is canonical | `true` | (irrelevant) | (irrelevant) | OA emits no LLM span; external library handles it. |
| OA span without GenAI semconv | `false` | `true` | `true` | OA-namespaced attributes only; useful when an external library is the canonical GenAI emitter and OA's role is internal-only attribution. |

#### 5.5.5 Truncation contract

This contract governs **every payload-classified value**, not only the values that happen to be span
attributes. The span attributes it reaches **include** the §5.5.1 LLM attributes
(`openarmature.llm.input.messages`, `openarmature.llm.output.content`,
`openarmature.llm.output.tool_calls`, `openarmature.llm.request.extras`), the §5.5.8 embedding payload
(`openarmature.embedding.input.strings`, `openarmature.embedding.request.extras`), the §5.5.11 tool
payload (`openarmature.tool.call.arguments`, `openarmature.tool.call.result`), and the §5.5.13 rerank
payload. This list is illustrative: each section declares its own payload attributes, and a section
declaring one brings it under this contract without an entry here. Any of them MAY be
arbitrarily large in principle (a long conversation, a verbose model response, a multi-image user message,
a large tool result). Emission without bounds would produce spans larger than typical OTLP exporters accept
and inflate observability storage unbounded.

**Values with no span-attribute source.** Most payload-classified values originate as an `openarmature.*`
span attribute and reach a backend mapping already truncated (§8.7). Two values that a backend mapping
writes do not, and for those the mapping enforces the cap itself rather than inheriting it from an attribute:

- the Trace-level **state payload** (`trace.input` / `trace.output`, §8.4.1), whether sourced from the
  serialized state or from a caller-supplied `trace_*_from_state` hook's return value; and
- a failed observation's **`error_message`** (§5.5.4, §8.4.3, §8.4.5 to §8.4.7), because the OTel surface
  carries the message on the exception event (§4.2), not on a span attribute.

Both are subject to this contract on the same terms as the attributes above: the same configured cap, the
same default, the same truncation algorithm, and the same marker. A value **MUST NOT** escape the cap merely
because no span attribute carries it. Both values are strings, so the algorithm applies to them unchanged;
this rule does not by itself reach a structured payload whose truncated rendering a mapping does not
define.

A provider span's exception text is payload-classified (§5.5.4). When the flag permits
`exception.message` and `exception.stacktrace` on a provider span's exception event, the OTel observer
applies this contract to each as it writes the event. Neither is JSON-encoded, so the marker's presence is
the truncation signal. The exception event on any other span is not payload-classified: §4.2 records it in
full, and this contract does not reach it.

**Truncating a value that is not JSON-encoded.** The marker is appended to the value as a plain string.
The unparseable-JSON signal below is a property of truncating a JSON-encoded attribute and does **not**
apply to a value that was never JSON-encoded, such as `error_message`; for those, the marker's presence is
itself the signal.

The following contract applies:

**Per-value byte cap.** Implementations MUST enforce a maximum byte length on each
payload-classified value individually. The default cap is **65,536 bytes (64 KiB)** per
value. Implementations MUST allow the cap to be configured per observer (specific mechanism —
constructor argument, environment variable, etc. — is implementation-defined). The byte length
is measured on the UTF-8 encoding of the final string, after JSON serialization where the value
is JSON-encoded, and after inline-image redaction (below).

**Truncation algorithm.** When a value's serialized form exceeds the configured cap, the
implementation:

1. Computes M, the pre-truncation byte length of the serialized value.
2. Formats the truncation marker with M substituted:

   ```
   …[truncated, M bytes total]
   ```

   and computes `L_marker`, the UTF-8 byte length of the marker string.
3. Computes the target prefix size `N = configured_cap - L_marker`.
4. Finds `N'` = the largest UTF-8 code-point boundary `≤ N` in the serialized value. If `N`
   falls inside a multi-byte sequence, the implementation MUST backtrack to the previous
   code-point boundary; this prevents splitting multi-byte sequences (CJK, emoji, combining
   marks) and emitting invalid UTF-8 that OTLP exporters may reject.
5. Emits the first `N'` bytes of the serialized value followed by the marker.

The resulting value is at most `configured_cap` bytes (may be strictly less if `N' < N` due
to boundary backtracking). The marker is a fixed UTF-8 string (its leading character is U+2026
HORIZONTAL ELLIPSIS, encoded as the 3-byte sequence `0xE2 0x80 0xA6`). It introduces no further
UTF-8 boundary concerns beyond those step 4 already handled, because the implementation appends
the marker as a whole unit — never partially. The marker is appended **outside** any JSON
encoding — the result of truncating a JSON-encoded attribute is not itself parseable JSON, which
is the signal to backend code that the value was truncated. Backends performing custom parsing
get a clean affordance to detect truncation without needing a separate flag attribute.

**Minimum cap.** Implementations MUST reject cap configurations smaller than **256 bytes** at
observer construction time. Rationale: 256 bytes leaves room for the worst-case marker (~36
bytes) plus a diagnostically useful payload preview; caps below this would produce attributes
that are almost entirely marker with little or no preview value. The 256-byte minimum is
normative for cross-implementation consistency.

**Inline-image redaction.** Image content blocks (per llm-provider §3.1.2) carry either a URL
source or inline base64 bytes (per §3.1.3). The URL form is a short string and passes through
unchanged. The inline form is potentially very large (base64-encoded image bytes). When
serializing messages for `openarmature.llm.input.messages`, implementations MUST replace
inline-image source records with a redacted placeholder before JSON encoding:

```json
{"type": "image", "source": {"type": "inline_redacted", "byte_count": <N>}, "media_type": <mt>}
```

where `<mt>` is the original `media_type` (preserved at the image-block level per llm-provider
§3.1.2) and `<N>` is the byte length of the original base64-encoded data. The image block's
`detail` field (if present per §3.1.2) is preserved unchanged; only the `source` is replaced
with the redacted variant. The placeholder preserves enough metadata for a reader to understand
"an inline image of this type and approximate size was present" without inlining the bytes
themselves. Implementations MUST NOT emit inline image bytes on the span under any
configuration; this is a hard rule, not gated by `disable_provider_payload` or by the per-attribute
cap.

URL-form images are NOT redacted — the URL is a short string and is informative for trace
readers (it points to the actual image asset). The redaction rule applies only to
`source.type == "inline"`.

**Tool-call serialization.** Assistant `tool_calls` (per llm-provider §3) in
`openarmature.llm.input.messages` are JSON-encoded as `[{id, name, arguments}, ...]` with
`arguments` serialized verbatim from the parsed mapping. Tool-call argument content is subject
only to the overall §5.5.5 byte cap; this specification does not specify a separate
per-tool-call cap. The **output** side reuses this exact `[{id, name, arguments}]` encoding:
`openarmature.llm.output.tool_calls` (§5.5.1) serializes the model's output tool calls the same way.
(First-class tool-call observability — forecast here — is delivered by that gated
`openarmature.llm.output.tool_calls` plus the ungated identity projections
`openarmature.llm.output.tool_calls.count` / `.names` / `.ids`, §5.5.10.)

#### 5.5.6 Cross-implementation consistency

Implementations of §5.5.1 through §5.5.5 across languages (Python, TypeScript) MUST agree on:

- Attribute names (exactly as specified above; case- and prefix-sensitive).
- Attribute value types (string, int, double, string-array as specified).
- JSON serialization shape for `input.messages` and `request.extras` — sorted object keys
  lexicographically, UTF-8 encoding, no insignificant whitespace, within-implementation
  determinism per §5.5.1. Cross-implementation bytewise stability is NOT required by this
  specification; a follow-on MAY adopt a canonical JSON scheme (e.g., RFC 8785 JCS) to tighten
  this if cross-impl bytewise equality becomes load-bearing.
- The truncation marker string (`…[truncated, M bytes total]`, including the Unicode ellipsis
  character `…` U+2026, the brackets, the comma, the literal word "truncated", and the integer
  M).
- The inline-image placeholder shape (the
  `{type: "image", source: {type: "inline_redacted", byte_count}, media_type, detail?}` record —
  `media_type` at the image-block level per llm-provider §3.1.2, with `detail` preserved
  verbatim when present).
- The default values: `disable_provider_payload = true`, `disable_genai_semconv = false`,
  `disable_llm_spans = false`.

Per-language ergonomics (constructor argument naming, builder patterns, environment-variable
lookup) MAY differ. The above are the cross-impl behavioral surface.

#### 5.5.7 Typed LLM completion event

Implementations MUST emit the `LlmCompletionEvent` typed variant (per graph-engine §6) on every
LLM call completion that produces a structured response. The typed event carries the same
identity / scoping / outcome data the §5.5 span attribute surface exposes — the §5.5.3 GenAI
semconv response attributes (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.response.model`,
`gen_ai.response.id`, `gen_ai.usage.*`, `gen_ai.response.finish_reasons`), the §5.5.1 payload
attributes (`openarmature.llm.input.messages`, `openarmature.llm.output.content`,
`openarmature.llm.output.tool_calls`, `openarmature.llm.request.extras`), the §5.5.2 GenAI request-parameter family
(`gen_ai.request.temperature`, `gen_ai.request.max_tokens`, etc.), the prompt-identity attribute
family per prompt-management §12 / §8.4.4 (`openarmature.prompt.name`,
`openarmature.prompt.version`, `openarmature.prompt.label`, `openarmature.prompt.template_hash`,
`openarmature.prompt.rendered_hash`, `openarmature.prompt.group_name`), the §5.5.16 prompt-cache
settings and breakpoint locators (as the `prompt_cache` and `cache_breakpoints` fields), plus the
OA-namespaced cross-cutting attributes (`openarmature.invocation_id`, `openarmature.node.name`, etc.) — in a
structured form
rather than as separate span attributes. The event's identity / scoping surface includes the §6
`fan_out_index_chain` / `branch_name_chain` lineage; the OTel LLM span renders from this event and
resolves its parent from the chain per §4.3 / §5.5 *Lineage-resolved parent* (not the innermost
scalar), so a provider span inside a nested fan-out instance attributes to the correct inner instance.

The §5.5.4 `disable_provider_payload` opt-out flag continues to gate rendering of payload-bearing data
(`openarmature.llm.input.messages`, `openarmature.llm.output.content`,
`openarmature.llm.output.tool_calls`, `openarmature.llm.request.extras`) at the OTel observer's rendering boundary. The equivalent
typed-event fields (`input_messages`, `output_content`, `output_tool_calls`, `request_extras`) are populated by the
implementation unconditionally; observers respect their own `disable_provider_payload` flag on the
typed-event rendering path identically to the span attribute path.

Observers consuming the typed event for backend-specific rendering (Langfuse generation per §8.7, OTel span
enrichment per §5.5, custom queryable observer accumulators per §9) MAY filter the observer event stream via type
discrimination on `LlmCompletionEvent` rather than via the sentinel-namespace string match the existing convention
uses.

**Backwards compatibility with the sentinel-namespace convention.** Some implementations have
historically emitted a sentinel-namespaced `NodeEvent` to drive LLM-call observability — a
common convention rather than a spec-defined shape (e.g., emitting NodeEvents with
`node_name = "openarmature.llm.complete"` so backends can filter by namespace string; the same
value appears in §5 *Span names* as the OTel **span name** for the LLM provider span, but the
spec does NOT pin a NodeEvent shape with that `node_name`). The convention is
implementation-current, not spec-normative; this proposal does not define the legacy event's
shape.

Implementations that have historically emitted such a sentinel-namespaced NodeEvent for LLM
completions SHOULD continue emitting it alongside the new typed `LlmCompletionEvent` during a
transition period — long enough for backends filtering by the impl-current sentinel namespace
to migrate to type-discrimination filtering. The transition period is implementation-defined;
the spec imposes no fixed window. Implementations that have never emitted a
sentinel-namespaced NodeEvent for LLM completions only need to emit the new typed event.

**Backends SHOULD subscribe to one event variant per LLM completion.** When an implementation
emits both the typed event and a sentinel-namespaced NodeEvent for the same LLM call, a backend
filtering for both will receive two distinct events for the same logical completion —
accumulators counting events will double-count, span emitters will double-emit. Backends opting
into the typed event SHOULD stop subscribing to the sentinel NodeEvent for LLM completions; the
two-variant emission is for impl-level transition consumption, not parallel consumption by the
same backend.

**Typed LLM failure event.** Implementations MUST emit the `LlmFailedEvent` typed variant (per
graph-engine §6) on every LLM call failure that raises one of the llm-provider §7 error
categories. The typed event carries the same identity / scoping / request-side field surface
`LlmCompletionEvent` carries, plus the failure-specific `error_category` / `error_type` /
`error_message` fields sourced from the raised exception. Response-side fields (`response_id`,
`response_model`, `usage`, `output_content`, `finish_reason`) are absent from the failure variant for
the §7 categories where no response was received — **with one exception: a `structured_output_invalid`
failure carries the response-side surface (`output_content` — the verbatim content that failed
validation — plus `finish_reason`, `usage`, `response_id`, `response_model`), because the provider did
return a response (content that failed downstream parse or validation). The OTel error span and the
Langfuse failed Generation surface it on the same attributes / fields the success path uses (§5.5.1 /
§5.5.3 / §8.4.3), so observers see what the model returned, why it stopped (`finish_reason == "length"`
signals truncation), and what it cost — instead of a null, zero-token record.** (`error_message` carries
the §7 failure description for this category, per graph-engine §6.)

Observers consuming the typed event for backend-specific rendering (Langfuse generation error per
§8.4.2, OTel span error status per §5.5, custom queryable observer accumulators per §9) MAY filter
via type discrimination on `LlmFailedEvent`.
The success and failure variants are mutually exclusive on a given LLM call; observers needing
both outcome sides handle them as two separate type-discrimination branches.

With both `LlmCompletionEvent` and `LlmFailedEvent` defined, the impl-current sentinel-namespace
`NodeEvent` convention for LLM observability can retire fully — success and failure paths both
have spec-normative typed equivalents. The SHOULD-emit-both transition window's purpose is met
across both outcome sides; implementations MAY conclude the transition once their backends filter
both typed variants via type discrimination.

**A schema the provider did not honor.** For each wire attempt of a `complete()` call, including an
attempt whose failure call-level retry (llm-provider §7.1) catches, the implementation **MUST** emit
exactly one `WARNING`-level log record (§7), however many observers are attached, when all of the
following hold:

- the attempt failed with `structured_output_invalid`, and either the failure is llm-provider §7's
  parse failure, content that is not well-formed JSON, or the content is well-formed JSON whose top level
  is not an object;
- the attempt's request took the `"native"` path (graph-engine §6 `structured_output_path`);
- the attempt's `finish_reason` is `"stop"`; and
- the attempt's request carried no stop sequence: no declared `stop_sequences`, and none under the stop
  key of the mapping that issued it in its extras (`stop` for llm-provider §8.1, `stop_sequences` for
  §8.2, `stopSequences` for §8.3). An empty list carries none.

The record carries the event name `openarmature.structured_output.schema_not_honored` (§7 *Diagnostic
event names*), the §7 correlation fields, and four attributes:

- `openarmature.llm.provider` (string): the call's provider identifier, graph-engine §6's `provider`.
- `openarmature.llm.model` (string): the call's model, as the §5.5 baseline attribute of that name.
- `openarmature.llm.call_id` (string): the call's graph-engine §6 `call_id`, which joins the record to the
  call's typed event, including when no span records the attempt.
- `openarmature.llm.attempt_index` (int): the attempt's index, the value on the attempt's own span (§5.5).

It reports that an attempt on a native path the provider constrains during decoding, which was not cut
short or refused, returned content that is not well-formed JSON, or not a JSON object, which a constraint
that bound cannot produce, since llm-provider §5 requires an object at the schema's top level. That is
evidence the constraint did not reach or did not bind the model. It does not establish why.

The implementation **MUST NOT** emit the record in any other case. In particular: not for content that
parses to a JSON object, whether or not it validates, since a provider that applied the schema can still
return content that fails validation (llm-provider §8.2.5, §8.3.5); not for a `finish_reason` of
`"length"` or `"content_filter"`, where the output was cut short or refused; not when the request carried
a stop sequence, since a matched sequence also reports `"stop"` while cutting the output short; and not
for a `structured_output_path` of `"native_unenforced"`, `"tool_coercion"` or `"prompt_augmentation"`.

The record is advisory. Its condition **MUST NOT** by itself cause the implementation to retry the call,
change its structured-output path, or alter any request. It is not one of llm-provider §8.1.5.1's
detection arms.

**Token events are not rendered (streaming, proposal 0062).** The bundled OTel observer does NOT
render the graph-engine §6 `LlmTokenEvent` (the within-call streaming sub-event): no per-token spans.
Trace recording stays **atomic** at the terminal `LlmCompletionEvent` — the `openarmature.llm.complete`
span collapses the streamed deltas back into one input / output payload at end-of-call, exactly as for
a non-streamed call (a 500-token response produces one span, not 500 children). `LlmTokenEvent`
(including its `delta_kind` content / reasoning split) is for custom forwarding observers (§9); the
bundled span mapping consumes the terminal events only.

#### 5.5.8 Embedding provider attributes

OTel mapping for `EmbeddingProvider.embed()` calls per the retrieval-provider capability. Parallels
the §5.5 *LLM provider attributes* block but covers the embedding operation. A new span emits per
embedding call, parented under the calling node's span (resolved lineage-aware per the §5.5 *Lineage-resolved parent* clause, including the orphan fallback when that span is not the call's immediate enclosure).

**Span name.** `openarmature.embedding.complete` discriminates the operation type from the LLM
completion span (`openarmature.llm.complete`) without requiring an explicit operation-name
attribute.

**Core GenAI semconv attribute subset** (mapped where they apply directly to embedding; adopted directly per the §5.5 GenAI de-facto-standard carve-out):

| Attribute | Source |
|---|---|
| `gen_ai.system` | The `EmbeddingProvider`'s configured provider identifier (e.g., `"openai"`, `"voyageai"`, `"cohere"`). |
| `gen_ai.request.model` | The bound embedding model identifier. |
| `gen_ai.response.model` | `EmbeddingResponse.model` (provider-echoed). |
| `gen_ai.response.id` | `EmbeddingResponse.response_id` when present. |
| `gen_ai.usage.input_tokens` | `EmbeddingResponse.usage.input_tokens`. **Conditionally emitted** — present only when a usage record is reported; a provider that returns no usage (e.g. TEI `/embed`) omits the attribute entirely (per the §5.5.3.1 / 0047 conditional-emission convention). |

**OA-namespace attributes**:

| Attribute | Type | Description |
|---|---|---|
| `openarmature.embedding.input_count` | int | The number of input strings the call was made with. |
| `openarmature.embedding.dimensions` | int | The output vector dimensionality (equals the inner-vector length on `EmbeddingResponse.vectors`). |
| `openarmature.embedding.input_type` | string | The `input_type` request parameter (`"query"` / `"document"`, an extensible string) when the caller supplied one (retrieval-provider §2). Absent when `input_type` was not set (the symmetric default). |
| `openarmature.embedding.input.strings` | string (JSON-encoded) | The input strings list. Subject to `disable_provider_payload` (§5.5.4) and the §5.5.5 truncation contract — parallel to `openarmature.llm.input.messages`. |
| `openarmature.embedding.request.extras` | string (JSON-encoded) | The embedding runtime config's extras pass-through bag. Subject to `disable_provider_payload`. |
| `openarmature.error.category` | string | On a failed call's span, the retrieval-provider §7 category the call failed with, as §4.2 *Failed provider spans* requires. Not gated by `disable_provider_payload`. |

**Stable-only upstream adoption — operation-name attribute deferred.** The upstream OTel GenAI
semconv `gen_ai.operation.name` attribute (with `"embeddings"` as a documented well-known value)
is at **Development** status as of v0.54.0 (verified at proposal draft time against the OTel GenAI
spans semantic conventions). Per the `Stable-only upstream adoption` policy in `GOVERNANCE.md`
(and tracked in `docs/compatibility.md`), OA does NOT normatively adopt this attribute. Operation
discrimination is via the span name + provider; a follow-on proposal MAY add
`gen_ai.operation.name = "embeddings"` to the attribute surface when the upstream attribute
reaches **Stable or becomes demonstrably ubiquitous**, per the §5.5.3.1 / 0047 mirror pattern — it is a
*peripheral* attribute under the §5.5 GenAI de-facto-standard carve-out, not a recognized core name.

**Opt-out flags.** The `disable_provider_payload` and `disable_genai_semconv` flags from §5.5.4
apply analogously to embedding spans — `disable_provider_payload` gates the payload attributes
(`openarmature.embedding.input.strings`, `openarmature.embedding.request.extras`);
`disable_genai_semconv` gates the GenAI semconv attribute subset above.

The §5.5.4 `disable_llm_spans` flag is **scoped to LLM completion spans only** despite the
`_llm_` infix's continued accuracy on the LLM-completion path; the embedding span is NOT gated
by `disable_llm_spans`. The asymmetry parallels the original LLM-only design and lacks a
sibling-spans flag for the embedding path in v0.54.0. A future proposal MAY introduce a
`disable_provider_spans` umbrella (or a per-operation flag family) covering embedding +
forthcoming rerank; out of scope here per the privacy-flag-proliferation rejection in proposal
0059 alternative 7.

**Truncation.** The §5.5.5 truncation contract applies identically to the embedding payload
attributes — 64 KiB default cap, UTF-8-boundary-safe algorithm, 256-byte minimum.

#### 5.5.9 Typed embedding events

The structured form of the embedding-span attribute surface as a typed observer event variant
on the graph-engine §6 observer event union. Paralleling §5.5.7 *Typed LLM completion event*,
two variants `EmbeddingEvent` (success) and `EmbeddingFailedEvent` (failure) are dispatched
per `embed()` call — mutually exclusive on a given call, per the 0049 → 0058 success+failure
pairing precedent.

The typed events carry the structured field set defined in graph-engine §6.
Observers consuming the typed events for backend-specific rendering (OTel embedding span
enrichment per §5.5.8, Langfuse embedding observation rendering per §8, custom queryable
observer accumulators per §9) filter via type discrimination
on `EmbeddingEvent` and `EmbeddingFailedEvent`.

The privacy posture mirrors §5.5.7's LLM-side typed events — `input_strings`, `output_vectors`
(on the success `EmbeddingEvent`), and `request_extras` are populated by the implementation
unconditionally on every typed event; observer-side gating at the rendering boundary honors
`disable_provider_payload` per §5.5.4.

#### 5.5.10 Tool-call request attributes

The model's output tool calls — serialized in full in the gated `openarmature.llm.output.tool_calls`
(§5.5.1) — are additionally projected onto the `openarmature.llm.complete` span as **ungated
identity** attributes, so *which* tools the model requested stays visible under the default
payload-off posture and is queryable without parsing the serialized calls:

- `openarmature.llm.output.tool_calls.count` — int. The number of tool calls the model requested in
  this completion. A convenience scalar for aggregation (equal to the length of `.names`). Emitted
  only on a tool-calling completion (count ≥ 1); absent when the completion requested no tools.
- `openarmature.llm.output.tool_calls.names` — string array. The requested tool names, in request
  order (each the `Tool.name`, llm-provider §4, of a requested `ToolCall`). Absent when no tools
  were requested.
- `openarmature.llm.output.tool_calls.ids` — string array. The requested `ToolCall.id`s
  (llm-provider §3), in the same order as `.names`: `names[i]` and `ids[i]` describe the same
  requested call. Absent when no tools were requested.

`.names` and `.ids` are equal-length and index-aligned in the order the model emitted the calls, and
`.count` equals their length — mirroring the ordered `tool_calls` list (llm-provider §3), subject to
the §5.5.6 determinism guarantee (same completion ⇒ same attribute values).

**Identity vs. payload.** These projections are NOT gated by `disable_provider_payload` (§5.5.4): a
tool name (from the caller's own tool schema) and a call id (a correlation token) are identifiers,
not provider payload. The full **arguments** are payload and live in the gated
`openarmature.llm.output.tool_calls` (§5.5.1), not here — so with payload off you see *which* tools
were requested, and with payload on you additionally get the arguments. Neither is in
`openarmature.llm.output.content`, which is the assistant's text content only (omitted for a
tool-call-only completion, §5.5.1). (A malformed-request flag — for unparseable arguments under an
error finish reason — is out of scope; these attributes reflect the `tool_calls` the provider
returned.)

**Cross-span linkage.** `.ids` are the `ToolCall.id`s a downstream tool-execution observation links
back to via its `tool_call_id`, joining "the model requested call X" (this span) to "call X was
executed" (the execution surface, §5.5.11).

**OA-namespace, no GenAI mirror.** `openarmature.llm.output.tool_calls*` (the gated full and these
identity projections) is OA-namespace with no `gen_ai.*` counterpart, for the same reason
`openarmature.llm.attempt_index` (proposal 0050) is: the upstream OTel GenAI semantic conventions
carry the model's output tool calls as `tool_call` parts *inside* the structured
`gen_ai.output.messages` attribute, not as a flat per-call serialization or a flat count / names /
ids surface (verified against the GenAI semantic-conventions registry; the `gen_ai.tool.*` family is
scoped to the separate `execute_tool` span — the execution side — not the chat-completion span).
There is no flat upstream attribute to adopt or mirror.

#### 5.5.11 Tool-execution span

Distinct from §5.5.10 (the model *requesting* tools, projected onto the LLM completion span), this
section covers the *execution* of a tool — the caller running a requested (or standalone) tool through
the graph-engine §6 tool-call instrumentation scope. A **tool span** emits per instrumented tool
execution, parented under the calling node's span (resolved lineage-aware per the §5.5 *Lineage-resolved parent* clause, including the orphan fallback when that span is not the call's immediate enclosure).

**Span name** — `openarmature.tool.call`. The `.call` suffix (rather than the sibling spans'
`.complete` — `openarmature.llm.complete` / `openarmature.embedding.complete`) matches the terminology
used everywhere for this concept: the `ToolCallEvent` name, llm-provider §3's "tool call," and
Langfuse's `Tool`. It is deliberately distinct from the upstream GenAI `execute_tool {gen_ai.tool.name}`
span-name convention, which OA does not adopt in v1 (see *adoption* below).

**OA-namespace attributes**:

| Attribute | Type | Description |
|---|---|---|
| `openarmature.tool.name` | string | The tool name. Mirrors `gen_ai.tool.name`. |
| `openarmature.tool.call.id` | string | The `tool_call_id` (the §5.5.10 model-request linkage) when present; omitted otherwise. Mirrors `gen_ai.tool.call.id`. |
| `openarmature.tool.call.arguments` | string (JSON-encoded) | The tool arguments. Mirrors `gen_ai.tool.call.arguments`. Subject to `disable_provider_payload` (§5.5.4) and the §5.5.5 truncation contract. |
| `openarmature.tool.call.result` | string (JSON-encoded) | The tool result. Mirrors `gen_ai.tool.call.result`. Subject to `disable_provider_payload` (§5.5.4) and the §5.5.5 truncation contract. |
| `error.type` | string | On failure only — the exception type. Uses the **standard OTel `error.type`** attribute (Stable core semconv, not a `gen_ai.tool.*` name), since OTel models span errors with `error.type` generally. Span status is ERROR, with this value as the status description and an OTel exception event under §4.2's provider-span rule. |

**GenAI semconv adoption — peripheral, mirrored (per the §5.5 carve-out).** The upstream OTel GenAI
semconv defines an `execute_tool` span (span name `execute_tool {gen_ai.tool.name}`,
`gen_ai.operation.name = "execute_tool"`) and tool attributes (`gen_ai.tool.name`,
`gen_ai.tool.call.{id,arguments,result}`, `gen_ai.tool.type`, `gen_ai.tool.description`) — all at
**Development** status (verified against the `semantic-conventions-genai` registry, 2026-06-19; tracked
in `docs/compatibility.md`). Under the §5.5 *GenAI semconv attribute adoption* carve-out, `gen_ai.tool.*`
is assessed **peripheral**, not recognized-core: the tool-*execution* surface is an emerging convention
(upstream itself directs application developers to *manually* instrument tool calls) and lacks the
installed-base recognition of the core completion attributes (`gen_ai.system` / `gen_ai.request.model` /
`gen_ai.usage.*`). So OA **mirrors** it to the `openarmature.tool.*` namespace — deliberately structured
so adoption when the surface reaches recognized-core (or Stable) is a clean prefix swap
(`openarmature.tool.*` → `gen_ai.tool.*`), the same mirror-then-adopt pattern §5.5.3.1 / proposal 0047
used for the cache-token attributes. A follow-on performs the adoption then. The failure attribute uses
the standard OTel `error.type` (already Stable core), which needs no migration.

**Opt-out flags.** `disable_provider_payload` (§5.5.4) gates the payload attributes
(`openarmature.tool.call.arguments` / `.result`). `disable_genai_semconv` is not applicable in v1 (no
GenAI semconv tool attributes are emitted — only the OA-namespace mirror and the Stable `error.type`).
`disable_llm_spans` is scoped to LLM completion spans and does not gate tool spans.

#### 5.5.12 Typed tool events

The structured form of the §5.5.11 tool-span attribute surface as typed observer event variants on the
graph-engine §6 observer event union. Paralleling §5.5.7 *Typed LLM completion event* and §5.5.9
*Typed embedding events*, two variants `ToolCallEvent` (success) and `ToolCallFailedEvent` (failure)
are dispatched per instrumented tool execution — mutually exclusive per execution, per the 0049 → 0058
→ 0059 success+failure pairing precedent. Observers consuming them for backend-specific rendering (OTel
tool-span enrichment per §5.5.11, Langfuse `Tool` observation per §8.4.6, custom queryable observer
accumulators per §9) filter via type discrimination on `ToolCallEvent` and `ToolCallFailedEvent`.

The privacy posture mirrors §5.5.7's LLM-side typed events — `arguments` and `result` are populated by
the implementation unconditionally on every typed event; observer-side gating at the rendering boundary
honors `disable_provider_payload` per §5.5.4. `ToolCallFailedEvent` carries `error_type` +
`error_message` and — unlike the LLM / embedding failure events — **no `error_category`** (arbitrary
tool code has no closed llm-provider §7 failure taxonomy; see graph-engine §6).

#### 5.5.13 Rerank provider attributes

OTel mapping for `RerankProvider.rerank()` calls per the retrieval-provider capability. Parallels
§5.5.8 *Embedding provider attributes* but covers the rerank operation. A new span emits per rerank
call, parented under the calling node's span (resolved lineage-aware per the §5.5 *Lineage-resolved parent* clause, including the orphan fallback when that span is not the call's immediate enclosure).

**Span name.** `openarmature.rerank.complete` discriminates the operation type from the LLM
completion span (`openarmature.llm.complete`) and the embedding span
(`openarmature.embedding.complete`) without requiring an explicit operation-name attribute.

**Core GenAI semconv attribute subset** (mapped where they apply directly to rerank; adopted directly per the §5.5 GenAI de-facto-standard carve-out):

| Attribute | Source |
|---|---|
| `gen_ai.system` | The `RerankProvider`'s configured provider identifier. For hosted SaaS backends, the vendor name (`"cohere"`, `"voyageai"`, `"jina"`); for self-hosted serving runtimes, the runtime identifier (`"tei"` for HuggingFace Text Embeddings Inference, etc.) — identify the wire-protocol surface the adapter speaks to, not the underlying model's developer (parallel to the OpenAI-compatible LLM adapter using `"vllm"` against a vLLM backend). |
| `gen_ai.request.model` | The bound rerank model identifier. |
| `gen_ai.response.model` | `RerankResponse.model` (provider-echoed). |
| `gen_ai.response.id` | `RerankResponse.response_id` when present. |
| `gen_ai.usage.input_tokens` | `RerankResponse.usage.input_tokens`. **Conditionally emitted** — present only when a usage record is reported and its `input_tokens` is non-null, omitted entirely otherwise. Both the embedding (§5.5.8) and rerank spans emit `input_tokens` conditionally (a provider may report no usage record at all); rerank additionally varies on whether a *present* record carries a token count (Voyage AI does; Cohere reports search-units instead), so the attribute genuinely exercises the conditional branch (per the §5.5.3.1 / 0047 conditional-emission convention). |

**OA-namespace attributes**:

| Attribute | Type | Description |
|---|---|---|
| `openarmature.rerank.query_length` | int | The byte length of the query string (UTF-8 encoded). Not a token count — `gen_ai.usage.input_tokens` carries that when the provider reports it. |
| `openarmature.rerank.document_count` | int | The number of input documents. |
| `openarmature.rerank.top_k` | int | The caller-supplied `top_k` value; omitted from the attribute set when the caller passed `null`. |
| `openarmature.rerank.result_count` | int | The number of `ScoredDocument` entries the provider returned. |
| `openarmature.rerank.search_units` | int | The provider-reported search-units billed for this call (sourced from `RerankResponse.usage.search_units`). Conditionally emitted: present only when a usage record is reported and its `search_units` is non-null (omitted when `usage = null`). Flat namespace matches §5.5.8's `openarmature.embedding.*` convention (no `.usage.` infix). |
| `openarmature.rerank.query` | string | The query string. Subject to `disable_provider_payload` (§5.5.4) and the §5.5.5 truncation contract. |
| `openarmature.rerank.documents` | string (JSON-encoded list of strings) | The input documents list. Subject to `disable_provider_payload` and the §5.5.5 truncation contract. |
| `openarmature.rerank.results` | string (JSON-encoded list of records) | The scored results (each record carrying `index` + `relevance_score` + optional `document` echo), sourced from `RerankEvent.output_results` (graph-engine §6). Subject to `disable_provider_payload` and the §5.5.5 truncation contract. |
| `openarmature.error.category` | string | On a failed call's span, the retrieval-provider §7 category the call failed with, as §4.2 *Failed provider spans* requires. Not gated by `disable_provider_payload`. |

**Operation-name attribute — deferred (no upstream coverage).** The upstream OTel GenAI semconv has
no rerank operation or attribute coverage — `gen_ai.operation.name` has no rerank-applicable
well-known value (the GenAI semconv is wholly Development and covers chat / embeddings / execute_tool,
not rerank; verified against the `semantic-conventions-genai` registry, tracked in
`docs/compatibility.md`). Operation discrimination is via the span name + provider. A follow-on
proposal MAY add `gen_ai.operation.name = "rerank"` (or whatever discriminator upstream lands) when
the upstream attribute reaches **Stable or becomes demonstrably ubiquitous** with a rerank-applicable
value, per the §5.5.3.1 / 0047 mirror pattern — it would be a *peripheral* attribute under the §5.5
GenAI de-facto-standard carve-out, not a recognized core name.

**Opt-out flags.** The `disable_provider_payload` and `disable_genai_semconv` flags from §5.5.4 apply
analogously to rerank spans — `disable_provider_payload` gates the payload attributes
(`openarmature.rerank.query`, `openarmature.rerank.documents`, `openarmature.rerank.results`);
`disable_genai_semconv` gates the GenAI semconv attribute subset above. The `disable_llm_spans` flag
is **scoped to LLM completion spans only** and does NOT gate rerank spans (same posture as the §5.5.8
embedding span).

**Truncation.** The §5.5.5 truncation contract applies identically to the rerank payload attributes —
64 KiB default cap, UTF-8-boundary-safe algorithm, 256-byte minimum.

#### 5.5.14 Typed rerank events

The structured form of the rerank-span attribute surface as a typed observer event variant on the
graph-engine §6 observer event union. Paralleling §5.5.9 *Typed embedding events*, two variants
`RerankEvent` (success) and `RerankFailedEvent` (failure) are dispatched per `rerank()` call —
mutually exclusive on a given call, per the 0049 → 0058 success+failure pairing precedent.

The typed events carry the structured field set defined in graph-engine §6. Observers consuming the
typed events for backend-specific rendering (OTel rerank span enrichment per §5.5.13, Langfuse
`Retriever` observation rendering per §8.4.7, custom queryable observer accumulators per §9) filter
via type discrimination on `RerankEvent` and `RerankFailedEvent`.

The privacy posture mirrors §5.5.9's embedding-side typed events — `query`, `documents`,
`output_results` (on the success `RerankEvent`), and `request_extras` are populated by the
implementation unconditionally on every typed event; observer-side gating at the rendering boundary
honors `disable_provider_payload` per §5.5.4. The `ScoredDocument.document` echoes carried in
`output_results` are payload-bearing on the same footing.

#### 5.5.15 Token-budget signal

When the active prompt declares a `token_budget` (prompt-management §3, carried on the graph-engine §6
`LlmCompletionEvent` / `LlmFailedEvent` `token_budget` field), the LLM provider span carries — beside the
`openarmature.prompt.*` identity family (§5.5.7 / §8.4.4) — the declared budget and a reactive over-budget
signal:

- **`openarmature.prompt.token_budget.input_max_tokens`** / **`openarmature.prompt.token_budget.total_max_tokens`** — int. The active prompt's declared budget. Each emitted only when the prompt declared that bound; absent when no active prompt or no budget.
- **`openarmature.llm.token_budget.exceeded`** — boolean. `true` when the call's actual usage crossed any declared bound — `usage.prompt_tokens > input_max_tokens` (input) or `usage.total_tokens > total_max_tokens` (total; `prompt_tokens + completion_tokens` when the provider omits `total_tokens`). Emitted only when a budget was declared. The per-bound detail (which of input / total was exceeded) lives on the §11.3 metric `kind` dimension, keeping the span surface minimal.

When a budget is declared and exceeded, the implementation MUST set
`openarmature.llm.token_budget.exceeded = true` (when LLM spans are enabled per §5.5.4) and record the
§11.2 token-budget instruments (when `enable_metrics`). A bound whose **actual counter is not reported** —
malformed per llm-provider §7 *Malformed usage counter*, or a derived-total bound with an unreported
addend — is **not evaluated**: it is not treated as exceeded (a comparison against a `null` is undefined,
not `false`) and contributes no §11.2 observation; the other declared bounds are evaluated independently. The signal is **reactive** — evaluated from the actual usage on the terminal typed event
after the call returns: every §5.5.7 `LlmCompletionEvent`, and a `structured_output_invalid`
`LlmFailedEvent` (the failure category that carries `usage` per proposal 0082 / §5.5.7); other failure
categories carry no usage, so no evaluation occurs. It is **advisory observability only** — `token_budget`
never affects the request (prompt-management §3). On an exceedance the implementation SHOULD also emit a
`WARNING`-level log record (§7) carrying the event name `openarmature.token_budget.exceeded` (§7
*Diagnostic event names*) and set the Langfuse generation's `observation.level = "WARNING"` (§8.4.3);
those WARNING surfaces are SHOULD, while the span attribute + the §11 metrics are MUST. This is proposal
0083.

**Under call-level retry,** the span attribute is evaluated per attempt and the other surfaces once per call.

- **Each attempt's span** carries `openarmature.llm.token_budget.exceeded` evaluated from that attempt's own
  usage, as it carries that attempt's request and usage (§5.5.2). The attempt whose outcome the terminal
  typed event reports evaluates from that event. Every other dispatched attempt evaluates from the
  implementation's record of that attempt, the record §11 samples its token usage from. That includes the
  last dispatched attempt of a call that failed after it, before another request went out, since the
  terminal event then reports that failure. An attempt with no usage, such as one that failed transiently,
  is not evaluated. The declared-budget attributes (`openarmature.prompt.token_budget.*`) go on every
  attempt's span, since the budget belongs to the call.
- **The WARNING record (§7), the Langfuse WARNING level and `token_budget_exceeded` flag (§8.4.3), and the
  §11.2 token-budget instruments** come once per call, from the terminal typed event's usage. When that event
  carries no usage, as for a failure raised after the last dispatched attempt (graph-engine §6), nothing is
  evaluated once per call, and only the attempt spans carry an evaluation. A call whose terminal event is
  within budget emits no WARNING record and increments no counter, even when an earlier attempt went over.
  The utilization histogram records one observation per declared bound, from the terminal event's usage.

So the spans say which attempt went over, and the log record and the metrics count calls.

#### 5.5.16 Prompt-cache settings

The usage counts (§5.5.3.1) show what a call's caching did. They do not show what the caller asked for,
which is what explains a miss, such as a breakpoint placed after a message that changes on every call. The
LLM provider span carries the call's prompt-cache settings (llm-provider §6 `prompt_cache`) and where its
cache breakpoint markers (llm-provider §3) sit:

| Attribute | Type | Source |
|---|---|---|
| `openarmature.llm.request.prompt_cache.automatic` | bool | `prompt_cache.automatic`, when set |
| `openarmature.llm.request.prompt_cache.ttl` | string, `"short"` or `"long"` | `prompt_cache.ttl`, when set |
| `openarmature.llm.request.cache_breakpoints` | string array | one locator per cache breakpoint marker on the request; absent when the request carries none |

A locator names a marked element of the request, with zero-based indices:

- `tools[i]`: the `i`-th `Tool` in the tool list the caller passed to `complete()`.
- `messages[i]`: the `i`-th message, marked as a whole.
- `messages[i].content[j]`: the `j`-th content block of the `i`-th message.

Message indices count in the message list as sent, the list the typed event's `input_messages` carries
(graph-engine §6), so a locator names the same message there. Under call-level retry that is the attempt's
list, and on the prompt-augmentation path it includes the message the mapping added, so a marked message
after it counts it. Locators appear in the order their elements end in the request: tools in list order,
then messages in order, and within a message its marked blocks in order, then the message itself when it
is marked.

The attributes describe the request in OA's own terms, not any mapping's wire form. A marker that lands
nowhere on the wire (llm-provider §3 *A marker that lands nowhere*), such as one on a `Tool` under §8.1,
still has a locator, and a Gemini call still carries all three attributes. A marker's own `ttl` is not
recorded. A `prompt_cache` subfield that is malformed (llm-provider §6 *Prompt caching*) is not recorded
either: the call is rejected before sending, its typed event's `prompt_cache` leaves the subfield out, and
a span emitted for the call carries no attribute for it. Whether a call rejected before sending gets a
span is not settled here.

The attributes are settings and positions, not content, so `disable_provider_payload` does not gate them,
as it does not gate the tool-call identity attributes (§5.5.10). `disable_genai_semconv` gates the §5.5.2
request-parameter attributes and the §5.5.3 response set, and these are in neither, so it does not gate
them either. As with §5.5.2's attributes, absence means the setting was not supplied, or was malformed on
a call rejected before sending, and under call-level retry each attempt's span records its own request
after any per-attempt override. The attributes render from the typed event's `prompt_cache` and
`cache_breakpoints` fields (graph-engine §6, §5.5.7).

### 5.6 Cross-cutting attributes

These attributes appear on EVERY span emitted during an invocation, regardless of span type
(invocation, node, subgraph, fan-out instance, LLM provider call, retry attempt):

- `openarmature.correlation_id` — string. The correlation ID for this invocation, per §3. Set
  on every span when a correlation ID is in scope (which, per §3.1, is the entire duration of
  an invocation — so every span emitted during the invocation MUST carry it). The same
  correlation ID appears on spans within detached subgraphs and detached fan-out instances
  (per §4.4 detached mode).
- `openarmature.session_id` — string. The session id for this invocation, per the sessions
  capability spec. Set on every span emitted during a session-bound invocation — i.e., when
  the caller supplied a `session_id` at `invoke()`. Like `correlation_id`, it propagates
  through the ambient invocation context (sessions §3) and appears uniformly on spans within
  detached subgraphs and detached fan-out instances (per §4.4 detached mode). Absent when the
  invocation is not session-bound.
- `openarmature.user.<key>` — for each entry `(key, value)` in the caller-supplied invocation
  metadata IN SCOPE at the time the span is emitted (per §3.4, where "in scope" reflects
  both the initial mapping supplied at `invoke()` AND any subsequent mid-invocation
  augmentations applied in the current async context), the implementation MUST emit a span
  attribute named `openarmature.user.<key>` with the supplied `value`. The cross-cutting
  scope matches `openarmature.correlation_id`: every span emitted during the invocation
  carries the in-scope set — the invocation span, every node span, every subgraph span,
  every fan-out instance span, every LLM provider span, and every retry attempt span.
  Detached subgraphs and detached fan-out instances (§4.4) also carry the in-scope set, since
  the metadata is invocation-scoped, not trace-scoped. Value types match §3.4 (OTel-attribute
  scalars or homogeneous arrays). Implementations SHOULD update already-open spans (the
  invocation span, ancestor node spans) with later-added entries where the OTel SDK supports
  it, so the augmented metadata is visible on those spans at trace export time.

The `openarmature.user.` namespace is reserved for caller-supplied metadata per §3.4; the OA
spec does NOT define any normative attribute names under this prefix. Future OA-normative
attributes go under `openarmature.*` (the existing namespace) or `gen_ai.*` (when the GenAI
semconv has settled a cross-vendor name). Reserving the `openarmature.user.` prefix gives
callers a stable, collision-free namespace they can rely on across spec versions.

The cross-cutting nature of `openarmature.correlation_id`, `openarmature.session_id`, and
`openarmature.user.*` means observability backends can filter for "all spans related to
request X", "all spans for session Y", or "all spans for tenant Z" with a single attribute
query, regardless of which node, subgraph, or fan-out instance emitted the span.

### 5.7 Parallel-branches span attributes

The following attributes MUST appear on per-branch dispatch spans (synthesized by the OTel
observer per §4.3 and §6):

- `openarmature.node.branch_name` — string. The branch's identifier, sourced from the
  `branch_name` field of the §6 event the attribute is taken from. On an inner-node span that is
  the node's own event; on a synthesized dispatch span it is the triggering event, which under
  §6's synthesis trigger need not be a node event. Also appears on every inner-node span beneath the per-branch
  dispatch span — consistent with how `openarmature.node.fan_out_index` propagates onto inner
  nodes from §5.4. (Newly introduced by proposal 0044; prior spec versions did not define an
  OTel span attribute carrying `branch_name`.)
- `openarmature.parallel_branches.parent_node_name` — string. The parallel-branches NODE's name
  in the parent graph, cached by the observer from the parallel-branches NODE's `started`
  event.

Parallel-branches node spans (the parent of the per-branch dispatch spans) carry:

- `openarmature.parallel_branches.branch_count` — int. The number of branches dispatched (under a
  `when`-skip per proposal 0075, the dispatched subset — fewer than the declared branch set; see
  graph-engine §6).
- `openarmature.parallel_branches.error_policy` — string. One of `"fail_fast"` or `"collect"`
  (per pipeline-utilities §11.5). Useful for filtering traces by policy.

**Inline-callable + conditional branches (proposal 0075).** An inline-callable branch
(pipeline-utilities §11.1.1) renders a per-branch dispatch span under its
`openarmature.node.branch_name` (the branch's name) like any branch — the branch is the single
unit, with no inner-node spans beneath it. A `when`-skipped branch (§11.10) produces no span.

Implementations source these attributes from the corresponding graph-engine §6 event fields,
preserving the two-span-category distinction above. For an inner-node span that event is the node's
own `NodeEvent`; for a synthesized dispatch span it is whichever event triggered synthesis, which
under §6's trigger may be a provider event carrying the same fields:

- **Parallel-branches node span attributes.** `openarmature.parallel_branches.branch_count` and
  `openarmature.parallel_branches.error_policy` go on the parallel-branches node span. Sourced
  from `event.parallel_branches_config` on the parallel-branches node's own `started` /
  `completed` events.
- **Per-branch dispatch span attributes.** `openarmature.node.branch_name` and
  `openarmature.parallel_branches.parent_node_name` go on the synthesized per-branch dispatch
  span. The observer caches the `parent_node_name` from the parallel-branches node's `started`
  event (via `parallel_branches_config.parent_node_name`) and applies it on each synthesized
  dispatch span. The branch's `branch_name` is sourced from the **triggering event** for that
  branch (`event.branch_name`). That is whichever event §6's synthesis trigger fires on; §6 defines that
  population and this section does not restate it, so the two cannot fall out of step. Every event that
  can trigger synthesis carries `branch_name`, so the sourcing is defined for all of them, including the
  inline-callable branch below, which has no inner-node events at all.

**Per-branch dispatch span name.** The OTel observer MUST set the per-branch dispatch span's
`name` attribute to the branch's `branch_name` value (e.g., `"fraud_check"`, `"policy_audit"`).
This matches the Langfuse mapping's per-branch Span observation naming (§8.4.8) and gives operators a
directly meaningful span name in the trace tree.

### 5.8 Suspension span attributes

When a node calls `suspend()` per the suspension capability §3, the suspending node's span
carries the signal descriptor as the following span attributes:

- `openarmature.suspension.signal_id` — string. The descriptor's `signal_id` (per suspension §4),
  the caller-supplied correlation token for the awaited signal. Always present on a `suspended`
  node span.
- `openarmature.suspension.metadata.*` — flattened descriptor metadata fields. Applications using
  a typed metadata schema (Pydantic / zod / equivalent) MUST have the implementation's
  serializer surface each model field as an individual span attribute under this prefix (e.g., a
  metadata model with fields `kind`, `approver_pool`, `expected_at` produces
  `openarmature.suspension.metadata.kind`, `openarmature.suspension.metadata.approver_pool`,
  `openarmature.suspension.metadata.expected_at`). Each flattened value MUST be an OTel-
  attribute-compatible scalar per §3.4's value-type contract (string, int, float, bool, or
  homogeneous array of those types). Implementations MAY drop or stringify nested objects that
  do not flatten cleanly; the exact policy is implementation-defined and SHOULD be documented.

These attributes apply to the **suspending node's span** specifically. The invocation root span
does NOT carry them (the invocation as a whole is suspended; the descriptor identifies what the
specific suspending node is waiting for, which is node-level attribution). The invocation root
span carries the logical `SUSPENDED` status per §4.2 *Suspended status mapping*; that status
plus the suspending node's `openarmature.suspension.*` attributes together describe the
suspension.

Composition with the §4.4 *Detached trace mode* — a node inside a detached subgraph or detached
fan-out instance that calls `suspend()` records the suspension attributes on its own (detached-
trace) node span per the rules above; the parent trace's invocation span carries the logical
`SUSPENDED` status independently. Cross-trace correlation falls out of the existing detached-mode
attribute set (`detached_from_invocation_id` per §3.4 / §8.4.x).

## 6. Driving span lifecycle

The v0.6.0 §6 pair model gives OTel a natural lifecycle driver: register an observer with the
default phase subscription (both `started` and `completed`), and let the `started` event open the
span and the `completed` event close it.

**Observer-driven (RECOMMENDED).** An OTel observer maintains a stack of in-flight spans keyed by
the §6 event-source identity tuple `(namespace, attempt_index, fan_out_index_chain, branch_name_chain)`. On a
`started` event, it opens a new span with the attributes from §4 and pushes it onto the stack. On
the `completed` event with the matching key, it pops the span, sets the status (per §4.2) and any
error attributes, then closes the span. (The chains — `fan_out_index_chain` / `branch_name_chain` —
are in the key in place of the innermost scalars, so it disambiguates the same node nested in
concurrent enclosing fan-out instances or parallel branches (which the innermost scalar cannot), as
well as sibling branches that share a node name. Each chain is empty on events from nodes outside any
fan-out / branch, keying identically to the pre-chain scalar case.)

```text
on event:
    key = (event.namespace, event.attempt_index, event.fan_out_index_chain, event.branch_name_chain)
    if event.phase == "started":
        spans[key] = tracer.start_span(span_name(event), attributes: base_attrs(event))
    else:  // completed
        span = remove spans[key]
        if event.error is set:
            span.set_status(ERROR, description: event.error.category)
            span.record_exception(event.error.exception)
        else:
            span.set_status(OK)
        span.end()
```

**Parallel-branches dispatch span synthesis.** On a parallel-branches node's `started` event, the
OTel observer:

1. Opens the parallel-branches NODE span (per the observer-driven model above) and attaches the
   §5.7 node-level attributes from `parallel_branches_config`.
2. Caches the resolved `parallel_branches_config` (carrying `parent_node_name` for the
   dispatch-span attribute and `branch_names` for step 5's close ordering) under the
   parallel-branches NODE's full §6 event-source identity
   `(namespace, attempt_index, fan_out_index_chain, branch_name_chain)`. The NODE's `branch_name` is null
   when the NODE itself runs outside any parallel-branches branch (the common case — the NODE
   is the dispatcher, not a node inside a branch); it is non-null when the NODE executes inside
   an outer parallel-branches branch (nested parallel-branches), where per §6 the NODE's event
   carries the outer branch's `branch_name`. Including the NODE's `branch_name_chain` in the cache key
   disambiguates such nested executions; `attempt_index` and `fan_out_index_chain` similarly
   disambiguate retried attempts and (nested) fan-out-instance contexts.

On the **first event that needs the span** whose containing parallel-branches NODE matches
a cached entry (matched by the triggering event's `attempt_index`, a namespace prefix that matches
the cached NODE's namespace, and the cached NODE's `fan_out_index_chain` / `branch_name_chain`
matching the corresponding prefix of the triggering event's chains — all of which propagate from the
parallel-branches NODE per §6's nested-retry / nested-fan-out / nested-branch rules), and whose
`branch_name` value hasn't yet been seen for that cached entry, the observer:

3. Synthesizes a per-branch dispatch span as a child of the parallel-branches NODE span,
   attaches the §5.7 dispatch-span attributes (`branch_name`, `parent_node_name` from the
   cache), and pushes it onto the span-stack keyed by the parallel-branches NODE's full
   event-source identity plus the branch:
   `(parallel_branches_node_namespace, parallel_branches_node_attempt_index,
   parallel_branches_node_fan_out_index_chain, parallel_branches_node_branch_name_chain, branch_name)`
   — the NODE's full lineage chains plus the dispatched branch, so a parallel-branches node nested in
   concurrent outer branches does not collide on a shared inner branch name. The dispatch span's start
   time **MUST** be the moment of the **triggering event**, which under this rule may be a provider
   event rather than an inner node's `started`.
4. Where the triggering event's own span is **distinct from** the synthesized wrapper, that span opens
   as a child of the per-branch dispatch span (not a direct child of the parallel-branches NODE span),
   whatever kind of event it is. Where the dispatch span **is** the event's span, as for an
   inline-callable branch (§5.7), there is no child to open and the dispatch span carries the branch on
   its own.

On the parallel-branches NODE's `completed` event, the observer:

5. Looks up the cache entry by the completing parallel-branches NODE's full §6 event-source
   identity `(namespace, attempt_index, fan_out_index_chain, branch_name_chain)`, then closes the
   per-branch dispatch spans associated with that cache entry in declaration order per the
   cached `parallel_branches_config.branch_names`. Dispatch spans associated with other NODE
   executions (other fan-out instances, other retry attempts, other outer-branch contexts)
   remain open until their respective NODEs' `completed` events fire. Each dispatch span's
   end-time is the moment the parallel-branches NODE's `completed` event fires.
6. Closes the parallel-branches NODE span itself (children-before-parents — this is the
   standard close order for nested-span emission).

An observer **MUST** synthesize a per-branch dispatch span, or a fan-out instance span, on the **first
event that needs it**, whichever arrives first. An event needs the span when the span it opens, or the
span it causes to be synthesized, parents under that branch or instance, **or when the synthesized span
is itself the span that event is represented by**. The third case is the inline-callable branch (§5.7):
it has no inner nodes, so its event opens no child and causes no other span; the dispatch span is what
represents it, and without this clause nothing would trigger that span's synthesis. That test is the definition;
what follows are examples of it, **not** the membership. An inner node's `started` event qualifies, and
so does any event whose span resolves under §5.5's *Lineage-resolved parent* to that branch or instance.
Naming those two does not close the set, because a branch with no inner
nodes at all still renders a dispatch span (§5.7's inline-callable case), and closing the list would
leave that shape without a trigger. A later event that would also have triggered synthesis **MUST** reuse
the existing span rather than create a second one.

The §5.5 arm is stated over any event whose span resolves under that rule rather than over provider
events specifically, because §5.5's rule is already shared by the LLM (§5.5), embedding (§5.5.8),
tool-execution (§5.5.11) and rerank (§5.5.13) spans.

The numbered algorithm above states the mechanics for the **per-branch dispatch span**. The fan-out
instance span has no separate algorithm: it follows the same shape with the fan-out node's cached
`fan_out_config` in place of the parallel-branches node's `parallel_branches_config`, and the current
scalar `fan_out_index` in place of the scalar `branch_name` as the per-instance discriminator appended
to the cached node identity. It is the **scalar**, not `fan_out_index_chain`: the chain carries
enclosing lineage and is already part of that cached identity, so substituting it would leave the key
with no per-instance component and collapse sibling instances onto one span. The rule stated here governs both; §5.4 carries the
instance span's attribute sourcing.

The synthesis remains **lazy** in the sense §6 intends: it is driven by events the engine already emits,
not eagerly at the parallel-branches NODE's `started`, and requires no per-branch or per-instance
lifecycle event.

Because the §6 delivery queue is strictly serial across an invocation, the start/close pairing is
unambiguous — `started` and `completed` events for the same attempt are delivered in order, with
no interleaving. The observer's `spans` dictionary never has a key collision during normal
execution.

**Middleware-driven (alternative).** Implementations MAY use a pipeline-utilities middleware as the
lifecycle driver instead (`on error exc:` handles an ordinary error, as in pipeline-utilities §6, and
cancellation passes through it):

```text
middleware otel_middleware(state, next):
    span = tracer.start_span(span_name_for_node())
    make span the current span
    try:
        partial_update = await next(state)
        span.set_status(OK)
        return partial_update
    on error exc:
        span.set_status(ERROR, description: <category of exc, or "unknown">)
        span.record_exception(exc)
        raise exc
    finally:
        span.end()
        restore the previous current span
```

Both approaches produce identical span structure for conformance purposes; the contract is the
emitted spans, not the driver mechanism. Most implementations should pick observer-driven for
simplicity (one registration, no per-node opt-in required).

**OpenTelemetry context propagation.** Implementations using the observer-driven path MUST
manually maintain the OTel current-span context — observers run on the §6 delivery queue, not in
the node's call stack, so the OTel SDK's automatic context propagation may not see the right
parent. Implementations using the middleware-driven path get OTel context propagation for free
(the middleware runs in the node's call stack).

**TracerProvider isolation (MUST).** Implementations MUST use a **private** `TracerProvider` for
openarmature-emitted spans. They MUST NOT register this provider as the OTel global
(`trace.set_tracer_provider()` in Python; equivalent global-registration calls in other
languages). Rationale: many other libraries (vendor-neutral OTel auto-instrumentation packages
such as `opentelemetry-instrumentation-openai`, OpenInference, LiteLLM-with-OTel, Langfuse v4, etc.)
emit OTel spans through the global provider when one is set. If openarmature also registered
itself globally, those libraries would emit duplicate spans alongside openarmature's, producing
two spans per LLM call (or per HTTP call, etc.) with different attribute namespaces. The user
sees inflated traces and gets billed/charged for the duplication.

Private-provider isolation lets openarmature emit its spans cleanly without interfering with
whatever other instrumentation the user has configured. The user's separate auto-instrumentation
continues to write to the global provider; openarmature writes to its private provider; both
sets of spans flow to the configured exporter (typically the same OTLP endpoint), and the user
filters or correlates them by attribute namespace.

This pattern is non-obvious but production-validated — naive implementations register globally
and discover the duplication only after deploying. Mandating it in the spec saves every
implementation from rediscovering the issue.

**Isolation for openarmature's Langfuse observations.** The private-provider isolation above governs
the spans openarmature emits **directly** through its own OTel observer. openarmature's **Langfuse
observations** are emitted instead through the Langfuse client's `TracerProvider` (§8), which a Langfuse v4
client binds to the **global** provider by default. When that provider is shared with the application or
other instrumentation, openarmature's Langfuse observations are exported to every span processor on it, not
only to Langfuse. Those exports carry openarmature's **harvested payload** — full prompt and completion text
(`disable_provider_payload: false`, §5.5.4), the Trace-level application-state payload (§8.4.1), and a failed
observation's exception message (§8.4.3 / §8.4.5–§8.4.7) — into whatever backend the shared provider feeds. The
obligations **track which party controls the provider** (the ownership mode of §8.9):

- **Mode (b) — the implementation constructs the client (the payload-leak invariant).** When openarmature
  constructs the client and would emit a **payload it harvested from the runtime**, openarmature **MUST**
  ensure that payload does not reach a provider shared with the application or other instrumentation, **unless
  the caller has explicitly accepted a shared provider** (below). openarmature's harvested-payload channels
  are:

    - the **provider payload** — Generation / Embedding / Tool / Retriever `input` / `output` (prompts,
      completions, embedding inputs, tool arguments / results, rerank query / documents), live when
      `disable_provider_payload: false` (§5.5.4);
    - the **state payload** — Trace-level `input` / `output` carrying application state (§8.4.1), live when
      `disable_state_payload: false`, **or** when a `trace_input_from_state` / `trace_output_from_state` hook is
      supplied (a supplied hook may emit regardless of the knob per §8.4.1's decision tree, so a supplied hook
      is treated as potentially payload-bearing); and
    - the **error message** — `error_message` (and `error_type`) on a failed LLM Generation / Embedding /
      Tool / Retriever observation (§8.4.3 / §8.4.5 / §8.4.6 / §8.4.7), live when
      `disable_provider_payload: false` (§5.5.4, which gates the harvested exception text alongside the
      provider payload). Because both ride the same flag, the error message needs no separate liveness
      test: wherever the provider payload is live, so is the error message, and the arms below cover both.

  These are the harvested-content fields the §8.4.x mapping tables emit to a Langfuse observation, and the
  set is **closed by those tables** (§8.4 *Exhaustive mapping*). Harvested content the tables do **not** map —
  a stacktrace, or the exception detail on a framework-emitted observer event those tables do not render (e.g.
  the failure-isolation event's `caught_exception`, §8.4.2 / pipeline-utilities §6.3) — is **not** a further
  gated channel but **non-conforming over-emission** that **MUST NOT** be written to any Langfuse observation;
  it reaches consumers through the surface that owns it (openarmature's OTel span via `record_exception` where
  the error propagates, else the typed observer event itself). So a new emission site is either a mapped
  channel (gated here) or forbidden outright — it cannot silently become an ungated leak. A failed provider
  span's exception text follows the OTel observer's own `disable_provider_payload` (§5.5.4). Where that flag
  withholds it, the message reaches consumers through the typed failure event's `error_message`
  (graph-engine §6) when that event reports the same failure, and through `on_retry` (llm-provider §7.1)
  when call-level retry follows the failed attempt with another.

  **Out of scope — caller-attached dimensions.** The caller-supplied identity/correlation dimensions and tags
  openarmature carries — `correlation_id`, `session_id`, the promoted `userId`, the trace name, and arbitrary
  caller-supplied invocation metadata (§3.4, §8.4.1 / §8.4.2) — are **not** harvested payload and are **not**
  subject to this invariant. The caller deliberately attaches them as observability dimensions, they are
  opaque join keys **cross-backend by design** (§2), and the caller owns their content; openarmature **MUST
  NOT** suppress or refuse on account of them.

  The default mechanism is isolation: openarmature **SHOULD** construct the client on an **isolated**
  `TracerProvider` — a dedicated provider carrying only the Langfuse span processor, not the global provider
  and not the provider openarmature uses for its own OTel observer.

  Because the Langfuse v4 SDK maintains a process-wide client keyed by credential, constructing on a fresh
  isolated provider takes effect only when openarmature is the **first** party to construct a client for that
  credential; a later same-credential construction returns the cached client on its original provider and
  discards the supplied provider. Where §8.9 has the same Langfuse configuration shared across an
  implementation's Langfuse-consuming surfaces, openarmature **SHOULD** reuse one isolated provider per
  credential, so a second surface resolves to that same isolated provider rather than a fresh one.

  _The shared-provider opt-out (one switch)._ The caller **MAY** explicitly configure openarmature to accept
  a shared provider for the Langfuse client — a single affirmative acknowledgment that openarmature may let
  its payload-bearing Langfuse observations reach a shared provider (whether because the caller prefers a
  single provider for trace-tree coherence, or because it accepts the leak when isolation cannot take).
  openarmature **MUST** default to the protective behavior and **MUST NOT** treat a shared provider as
  accepted implicitly.

  _When the caller has accepted a shared provider (opted in):_ openarmature is **not** required to isolate the
  client's provider (it **MAY** honor the caller's preference for a single shared provider); it **MUST NOT**
  raise and **MUST NOT** suppress its payload on account of the provider; if its observations would (or might)
  reach a shared provider it **MUST** emit a `WARNING`-level log record (§7) carrying the event name
  `openarmature.langfuse.shared_provider_accepted` (§7 *Diagnostic event names*) and proceed.

  _Otherwise (not opted in):_ openarmature **SHOULD** determine whether the constructed client's observations
  would reach a **shared / non-isolated provider** — any provider other than one openarmature itself
  established as isolated for this credential (in particular the global provider). Establishing the binding
  rests on **non-portable SDK internals with no cross-language guarantee** (the same fact that makes mode
  (a)'s warn, below, a MAY), so *whether* an implementation can determine it is a property of the SDK surface
  available to it. The check is decidable from openarmature's own record of the providers it established; it
  is **not** an identity test against the provider supplied on this call (a client the singleton bound to
  another isolated provider openarmature established for the same credential satisfies the invariant and
  **MUST NOT** trigger a failure), and it does **not** require enumerating a foreign provider's exporters.
  Every harvested channel is construction-determinable, because the error message rides
  `disable_provider_payload` together with the provider payload (§5.5.4). So the arms below decide the whole
  invariant:

    - **A payload channel is live and openarmature establishes the observations would reach a shared
      provider** → it **MUST raise** a categorized error of category `langfuse_provider_isolation_unavailable`
      (below), **before** emitting any payload-bearing observation to that provider, rather than proceed and
      silently leak.
    - **A payload channel is live and openarmature cannot establish the binding** (the SDK surface exposes no
      way) → it **MUST NOT** raise; it **MUST** suppress **all** its harvested-payload channels (below) so no
      payload-bearing observation can reach a shared provider, and **MUST** emit a `WARNING`-level log record
      (§7) carrying the event name `openarmature.langfuse.payload_suppressed` (§7 *Diagnostic event names*).
    - **openarmature establishes the observations reach an openarmature-established isolated provider, or no
      payload channel is live** → it proceeds (the *no-payload clause* below governs the latter case).

  _Error message: gated with the provider payload._ A failed observation's `error_message` is harvested
  exception text gated by `disable_provider_payload` (§5.5.4), so it needs no separate per-emission rule. At
  the flag's default (`true`) it is never emitted at all; with the flag `false` it rides the provider-payload
  channel through the arms above, which raise where a leak is detectable, suppress where the binding cannot be
  established, and emit where the provider is isolated or the caller has accepted a shared provider. Wherever
  the message is omitted, the observation retains its `error_type` and its error **category** where one exists
  (the `observation.statusMessage` enum, §8.4.2), both of which are classifications rather than harvested text,
  and openarmature **MUST NOT** surface the exception message through `observation.statusMessage` as a
  substitute for the omitted `error_message`. A failed **Tool** observation has **no** error category (§8.4.6 /
  §5.5.12), so under omission it is discriminated by its `error_type` alone and carries no message-derived
  status text.

  _Suppressing all harvested channels._ Where openarmature suppresses (the cannot-establish arm above) it
  **MUST** suppress **every** harvested-payload channel so no payload-bearing observation reaches a shared
  provider: the provider payload **and** a failed observation's `error_message` (both as if
  `disable_provider_payload: true`, leaving that observation's `error_type` and error category, which are
  classifications rather than harvested text), and the Trace-level state payload
  (forcing the §8.4.1 minimal stub — raw state not serialized **and** a supplied `trace_*_from_state` hook not
  applied).

  The **portable guarantee** is that no payload-bearing observation reaches a shared provider: openarmature
  **raises** where a live payload channel would leak and it can detect the binding, and **suppresses** where it
  cannot establish the binding.
  Implementations MAY differ on the *surface* — a raised error versus a suppressed payload — according to what
  their SDK exposes; both satisfy the invariant and neither leaks. An implementation **MUST NOT** silently
  proceed-and-leak by declining a detection its SDK surface supports; the fallback is suppress, never leak.
  The point at which the error surfaces (client construction or first use) is implementation-defined, but it
  **MUST** precede any payload-bearing emission to the shared provider. Implementations **MUST** make the
  categorized error distinguishable by its `langfuse_provider_isolation_unavailable` category so callers can
  catch it specifically.

  _When no payload channel is live_, `disable_provider_payload: true` **and** `disable_state_payload: true`
  **and** no `trace_*_from_state` hook is supplied, a **successful** run's observations carry only metadata
  and span structure; a shared provider then duplicates only that (the same duplication the private-provider
  rule above prevents for openarmature's own OTel spans). openarmature **SHOULD** isolate and **MAY** warn,
  carrying the event name `openarmature.langfuse.shared_provider_no_payload` (§7 *Diagnostic event names*),
  but **MUST NOT** raise. A *failed* observation adds nothing harvested in this configuration either, because
  `disable_provider_payload: true` also suppresses its `error_message` (§5.5.4), leaving its `error_type` and
  error category. So the locked-down posture carries no harvested content on either the success or the failure
  path.
- **Mode (a) — the caller supplies the client.** The implementation does **not** control the provider and
  **MUST NOT** mutate the supplied client. It **MUST NOT** represent openarmature's private-provider
  isolation as covering the supplied client — the isolation guarantee of this subsection is bounded to
  openarmature's own emitted spans. It **SHOULD** state, in its user-facing guidance, that a caller-supplied
  client bound to a shared/global provider exports openarmature's observations to every exporter on that
  provider and that the caller isolates it via the client's own isolated `TracerProvider`. It **MAY**
  additionally emit a `WARNING`-level diagnostic, carrying the event name
  `openarmature.langfuse.supplied_client_shared_provider` (§7 *Diagnostic event names*), *if* it can
  determine that the supplied client is bound to
  the global (or another shared) provider — MAY, not SHOULD, because reading a supplied client's bound
  provider may rest on non-portable SDK internals with no cross-language guarantee. A client the caller has
  already isolated **MUST NOT** be warned about.

**No hard failure, except to prevent an unacknowledged payload leak.** A shared-provider client is a valid,
if leaky, configuration; the implementation **MUST NOT** refuse the call or raise on the isolation decision —
**except** the one case above: a harvested-payload channel is live, the caller has not accepted a shared
provider, and openarmature establishes its observations would reach a shared provider. There, and only there,
it **MUST** raise `langfuse_provider_isolation_unavailable`.
In every other case — mode (a), a run with no live payload channel, an opted-in caller, or a binding
openarmature cannot establish (which suppresses instead) — it **MUST NOT** raise. Note that the locked-down
posture (`disable_provider_payload: true`) is a no-live-channel case on the failure path too, since that flag
also suppresses a failed observation's error message (§5.5.4), so a run that merely fails never triggers a
raise on that account. A live **state** channel still does, independently of the provider flag.

**The isolation trade-off.** Isolation is SHOULD-by-default in mode (b), not an unconditional MUST, because
a separate `TracerProvider` still shares OTel *context*: a parent span on one provider can leave children on
another orphaned (Langfuse documents this for a client bound to a separate `TracerProvider`). Whether to
accept that trade-off is a caller decision (mode a) or a single explicit opt-in (mode b). This section
requires that openarmature never silently present a shared-provider client as isolated; that, where it owns
the client, none of its **harvested-payload channels** (provider payload, state payload, or a failed
observation's error message) reaches a shared provider unless the caller has explicitly accepted one, raising
where a live payload channel would leak and suppressing where it cannot establish the binding; and that the
portable guarantee across implementations is "no payload-bearing observation reaches a shared provider."

**Reflecting mid-invocation metadata augmentation on open spans.** §3.4 requires (MUST) that open
spans in the augmenting async context pick up entries added mid-invocation by
`set_invocation_metadata`. For the observer-driven lifecycle (the RECOMMENDED driver above) this needs
a notification path: observers run on the §6 serial delivery queue, not in the node body's call stack,
so they do not observe the `set_invocation_metadata` call directly and cannot read the node context's
mapping copy.

The RECOMMENDED mechanism is a framework-emitted **metadata-augmentation event** enqueued onto the same
strictly-serial observer delivery queue that carries node-boundary `started` / `completed` events
(graph-engine §6). The event carries the added `(key, value)` entries (post-validation) plus the
originating lineage identity — `namespace`, `attempt_index`, `fan_out_index`, `branch_name`, and the
`fan_out_index_chain` / `branch_name_chain` lineage (§6) — sufficient for an observer to scope the
update to the augmenting async context's own open spans. The chains are required to scope correctly
under nested concurrency: the innermost scalar can coincide across concurrent enclosing instances, so
a scalar-only scope would leak the augmentation into a coincidentally-indexed sibling subtree.
Routing the augmentation through the serial queue (rather than mutating observer state directly from
the node-body task) preserves the strict-serial invariant the lifecycle driver relies on; ordering
follows naturally — augmentation happens inside a node body, so the event is delivered after that
node's `started` event (the inner span is open) and before its `completed` event (the inner span has
not yet closed), so the target spans are open when the event arrives.

On a metadata-augmentation event, an observer maintaining the in-flight span stack updates, in place,
every open span whose lineage (per the chain-keyed identity of §6 above) is within the augmenting
context's subtree (its dispatch span and any open inner-node spans beneath it), applying the added
entries as span attributes (OTel) / observation
and trace metadata (Langfuse). It MUST NOT touch open spans in ancestor or sibling lineages (§3.4).
Observers that do not maintain metadata-sensitive spans ignore the event.

As with the `started` / `completed` lifecycle, implementations MAY use a different mechanism (e.g., a
middleware-driven driver that reads the live context when it closes each span, or a backend SDK's own
context-update hook) provided the resulting spans satisfy §3.4's open-span-update contract. The
contract is the emitted spans, not the driver mechanism.

## 7. Log correlation

OpenTelemetry has a first-class **Logs** signal alongside Traces and Metrics. Log records carry
their own attributes plus the active OTel `TraceContext` (`trace_id`, `span_id`, `trace_flags`).
Implementations of this OTel mapping MUST integrate the framework's logging output into the
OTel Logs SDK so that:

1. Log records emitted from anywhere within an invocation (framework code, node functions,
   middleware, observers) carry the active span's `trace_id` and `span_id`. This is OTel's
   native trace-log correlation; it falls out of using the OTel Logs SDK when the active
   span context is propagated correctly.
2. Log records carry `openarmature.correlation_id` matching the invocation's correlation ID
   (per §3). This enables cross-backend correlation: a user reading OTel logs in HyperDX,
   Datadog, or another OTel-aware backend can find logs matching a `correlation_id` returned
   from a Langfuse trace or any other backend.

**Token-budget WARNING (proposal 0083).** When an active prompt's `token_budget` is exceeded (§5.5.15),
the implementation SHOULD emit a `WARNING`-level log record naming the prompt (`openarmature.prompt.*`),
the exceeded bound, the budget, and the actual usage — carrying the event name
`openarmature.token_budget.exceeded` (*Diagnostic event names* below) and the correlation fields below.
The record also carries `openarmature.llm.attempt_index` and, when that index is 1 or more,
`openarmature.llm.retry_reason`, taken from the last record of the terminal event's `attempts`
(graph-engine §6). A breach on a re-ask then reads as a breach on a re-ask.

**Diagnostic event names.** A log record openarmature emits to signal one of the conditions **enumerated in
the table below** **MUST** carry that condition's event name on the OTel `LogRecord` **`EventName`** field,
which the OTel Logs Data Model defines as identifying "the class / type of the Event". An event name **MUST**
be in the `openarmature.` namespace and **MUST NOT** be reworded once shipped; the record's human-readable
message is free to change independently.

The table is the **complete** set of event names openarmature defines, and the rule reaches exactly the
conditions it lists. Other records openarmature emits, including diagnostics this or another capability spec
mandates but the table does not name, carry no event-name obligation. An implementation **MUST NOT** invent a
name for one: naming a diagnostic is a proposal, because a name invented independently by two implementations
diverges permanently under the no-rewording rule above. A proposal that adds such a diagnostic to any
capability spec adds its row here in the same change.

The names openarmature currently defines:

| Event name | Emitted when | Obligation |
|---|---|---|
| `openarmature.langfuse.shared_provider_accepted` | §6, the caller has opted in to a shared provider and openarmature's observations would (or might) reach one, so it proceeds | MUST |
| `openarmature.langfuse.payload_suppressed` | §6, openarmature cannot establish the client's bound provider and suppresses every harvested-payload channel | MUST |
| `openarmature.structured_output.schema_not_honored` | §5.5.7, an attempt of a structured-output call on a native path that constrains decoding, not cut short or refused, returned content that is not well-formed JSON or not a JSON object | MUST |
| `openarmature.token_budget.exceeded` | §5.5.15, an active prompt's `token_budget` is exceeded | SHOULD |
| `openarmature.langfuse.supplied_client_shared_provider` | §6 mode (a), a caller-supplied client is determined to be bound to a shared provider | MAY |
| `openarmature.langfuse.shared_provider_no_payload` | §6, no harvested-payload channel is live and openarmature isolates rather than raising | MAY |

The obligation column restates the obligation on the **record**, which this rule does not change. Where a
record is emitted, it carries its event name.

Adopting the `EventName` field is distinct from adopting an upstream event **name**: the Event semantic
conventions that prescribe particular names remain in Development, so openarmature names its own diagnostics
in its own namespace rather than taking any name from them.

`event_name` also appears in pipeline-utilities §6.3 as a caller-supplied field on the failure-isolation
middleware. The two are unrelated: that one is chosen by the caller to label a catch site and is a
caller-attached dimension (§8.4), while these are openarmature-emitted identifiers for conditions this spec
mandates.

**Required log-record fields:**

- `openarmature.correlation_id` — string. The invocation's correlation ID. Set on every log
  record emitted during the invocation.
- `openarmature.session_id` — string. The session id for this invocation, per the sessions
  capability spec. Set on every log record emitted during a session-bound invocation (i.e.,
  when the caller supplied a `session_id` at `invoke()`). Read from the ambient invocation
  context via the same OTel Logs Bridge mechanism used for `correlation_id`. Absent when the
  invocation is not session-bound.
- `openarmature.user.<key>` — for each entry in the caller-supplied invocation metadata (per
  §3.4), the implementation MUST emit a log-record attribute named `openarmature.user.<key>`
  with the supplied value, on every log record emitted during the invocation. Same OTel Logs
  Bridge mechanism as the `correlation_id` propagation below. Same value-type contract as the
  §5.6 cross-cutting span-attribute family.
- `trace_id`, `span_id` — string. The active span's identifiers, populated automatically by
  the OTel Logs SDK when the user's logger is bridged to OTel Logs (see implementation guidance
  below).

**Implementation guidance** (informative; per-language ergonomics):

- **Python.** Use `opentelemetry-sdk._logs.LoggingHandler` attached to the stdlib `logging`
  root logger. The handler reads the active span context and attaches `trace_id`/`span_id`
  automatically. Inject `correlation_id` via a logging filter that reads the `ContextVar`
  carrying the correlation ID, or via `structlog.contextvars.bind_contextvars` if the user is
  using structlog.
- **TypeScript.** Use the equivalent OTel Logs Bridge for the user's logger (winston, pino,
  bunyan all have OTel bridges). Inject `correlation_id` via the bridge's context-attribute
  mechanism reading from `AsyncLocalStorage`.

**Detached trace mode (§4.4) and log correlation.** Log records emitted inside a detached
subgraph or fan-out instance carry the *detached* trace's `trace_id` and `span_id`, NOT the
parent invocation's. The `correlation_id` is unchanged (invocation-scoped, not trace-scoped).
This means filtering logs by `correlation_id` finds all logs across all detached and parent
traces; filtering by `trace_id` finds only the logs from one specific trace. When the
invocation is session-bound, `openarmature.session_id` is also invocation-scoped and is
unchanged across detached and parent traces, behaving identically to `correlation_id` for
cross-trace correlation.

**User-emitted logs from within nodes.** Logs emitted by user code inside a node function
participate in the same correlation rules: if the user uses the language's stdlib logger
(Python `logging`, TypeScript console/winston/pino), the OTel Logs Bridge handles attribution
transparently. If the user uses a custom logger that isn't bridged to OTel, framework
correlation is best-effort — the spec contract applies to logs that flow through the OTel
Logs SDK.

## 8. Langfuse mapping

This section specifies the **Langfuse** backend mapping, sibling to the OpenTelemetry mapping in
§3–§7. Implementations that emit Langfuse data directly (a "Langfuse observer") follow the rules
below. The mapping consumes the same §6 observer event stream as the OTel mapping — a graph MAY
have both observers attached, and each one is a self-contained consumer of the event stream.

The OTel mapping remains the reference shape for cross-backend equivalence (§1). When a graph is
wired to BOTH observers, the same OA-state appears in both backends; users join by
`correlation_id` (§3) to follow a single invocation across them.

### 8.1 Purpose

The Langfuse mapping defines how OA's runtime event surface maps to Langfuse's native data
model — Traces, Observations (Generation, Span, Event), and the Prompt entity — without going
through Langfuse's OTLP ingest. Direct emission via the Langfuse client preserves the full
fidelity of Langfuse's native shape (first-class Generation rendering, true Prompt-entity links,
Langfuse-shaped metadata) where OTLP-then-ingest produces lossy translation through string-valued
OTel attributes.

This mapping covers the Trace + Observation surface, including Langfuse Sessions / Users grouping
via `trace.sessionId` / `trace.userId` (§8.4.1). Langfuse Scoring and Cost surfaces are deferred
(§8.10).

### 8.2 Langfuse data model

Langfuse exposes a small set of entity types relevant to this mapping:

- **Trace.** Top-level container for one logical interaction. Carries identity (`id`), metadata
  (`name`, `userId`, `sessionId`, `tags`, `version`, arbitrary `metadata` map), JSON-typed
  `input` / `output` payload fields surfaced as headline columns in the Langfuse Traces list
  view, and contains a tree of Observations.
- **Observation.** A unit of work nested under a Trace. Three concrete types:
  - **Span.** Generic timed work — node executions, subgraph dispatch, fan-out dispatch.
  - **Generation.** LLM call. Adds `input`, `output`, `model`, `modelParameters`, `usageDetails`,
    `prompt` (link to a Prompt entity) on top of the base Span fields.
  - **Event.** Point-in-time signal with no duration. Not used by this mapping; reserved for
    future proposals.
- **Prompt entity.** A Langfuse-managed prompt record with `name`, `version`, `label`, and
  content. Generation observations carry a native link to a Prompt entity when the prompt's
  source provides one (see §8.4.4 for the linkage trigger).

Implementations consume Langfuse's client SDK in their host language (Python, TypeScript). The
SDK calls themselves are implementation detail; this mapping constrains the **shape that lands
in Langfuse**, not the SDK method names.

### 8.3 Observation-type mapping

Each OA span type (per §4 of the OTel mapping) translates to a Langfuse entity per the table
below.

| OA span type | Langfuse entity |
|---|---|
| Invocation span (§4) | Trace (the container itself; no top-level Span observation wraps it) |
| Node span (§4) | Span observation, child of the Trace or the surrounding parent Span |
| Subgraph span (§4.3) | Span observation, child of the surrounding parent Span; contains the subgraph's nested node Span observations |
| Fan-out node span (§4) | Span observation (the dispatch span; contains the per-instance Span observations) |
| Fan-out instance span (§4.3) | Span observation, child of the fan-out node Span |
| Parallel-branches node span (§4) | Span observation (contains the per-branch dispatch Span observations) |
| Per-branch dispatch span (§4.3 / §5.7; synthesized per §8.4.8) | Span observation, child of the parallel-branches node Span (one per `branch_name`); `observation.name` = the `branch_name` |
| LLM provider span (§5.5) | Generation observation — **one per `complete()` call**; under call-level retry (§5.5 / llm-provider §7.1) the N per-attempt spans collapse to this single terminal Generation (§8.4.3) |
| Node-level retry attempt spans (§4 / pipeline-utilities §6.1) | Sibling Span / Generation observations (one per attempt) under the same parent; per-attempt attribution uses the metadata.attempt_index key (§8.4). Distinct from call-level LLM retry (row above), which renders one terminal Generation. |

The invocation maps to the Trace (the container) rather than to a top-level Span observation.
Rationale: Langfuse's Trace IS the root container; introducing an additional Span observation
under the Trace duplicates the root and creates an extra layer the UI must render. The
trace-level metadata fields (§8.4) carry the OA invocation attributes that would otherwise live
on a root span.

### 8.4 Attribute mapping table

The §5 OA attribute keys translate to Langfuse fields per the tables below. Implementations MUST
set the corresponding Langfuse fields when the source OA attribute is set on the source span
(per §5), with one carve-out: a failed **LLM Generation** / Tool / Embedding / Retriever observation's
`error_message` (§8.4.3 / §8.4.5–§8.4.7) is harvested exception text **gated by
`disable_provider_payload`** (§5.5.4, default `true`), and when the flag permits it, still subject to
§6's payload-leak invariant like the rest of the provider payload. Where it is omitted the observation
carries its `error_type` and its error **category**, which are classifications rather than harvested text and
are not gated.

**Exhaustive mapping (no harvested over-emission).** These tables are the **complete** definition of the
**harvested content** openarmature renders to Langfuse: openarmature writes a harvested error message or
content field onto a Langfuse observation **only** where a table below maps it, and there subject to the
payload flags (§5.5.4, §8.4.1) and §6's payload-leak invariant. A harvested field that **no** §8.4.x table maps — a stacktrace, or the exception detail
carried on a framework-emitted observer event these tables do not render (for example the failure-isolation
event's `caught_exception` record, pipeline-utilities §6.3) — is **non-conforming over-emission** and **MUST
NOT** be written to any Langfuse observation. Such detail reaches consumers through the surface that owns it:
openarmature's OTel span via `record_exception` where the error propagates (§6, on the private provider
isolated by construction), and otherwise the typed observer event itself — the failure-isolation event's
`caught_exception` record and its `on_caught` callback (pipeline-utilities §6.3), which a caller consumes
directly. A failed provider span's exception text follows the OTel observer's own
`disable_provider_payload` (§5.5.4). Where that flag withholds it, the message reaches consumers through
the typed failure event's `error_message` (graph-engine §6) when that event reports the same failure, and
through `on_retry` (llm-provider §7.1) when call-level retry follows the failed attempt with another. The rule
governs **harvested** content only: the §6-exempt caller-**attached** dimensions (`correlation_id` /
`session_id` / `userId` / caller metadata) stay governed by the harvest-vs-attach exemption (§3.4, §6), not by
this rule. No §8.4.x table defines a Langfuse rendering for the
failure-isolation event at all, so its caller-supplied `event_name` is not so much exempted here as
unspecified: an implementation rendering that event to Langfuse is emitting something these tables never
defined. The §6 payload-leak
invariant's set of harvested channels is therefore closed **by these mapping tables**, not by a per-capability
enumeration: a newly harvested field is in the invariant's scope only once a table maps it, and harvested
content the tables do not map is forbidden outright rather than gated — so a new emission site cannot silently
become an ungated leak channel. The rule is gated by these tables rather than by a fixture: the
conformance-adapter's `metadata_absent` directive can assert the absence of a **named** key, but this rule
forbids emitting fields the tables never enumerate, so there is no closed key set for a fixture to assert
against.

**Shared top-level namespace with caller metadata.** The Langfuse mapping writes OA-emitted
observability fields as top-level keys of `trace.metadata` / `observation.metadata` /
`generation.metadata` — the same top level where §3.4 caller-supplied metadata keys land. Both are
placed at the top level deliberately: Langfuse filters reliably only on top-level metadata keys. To
keep both sets filterable without collision, §3.4 reserves the OA-emitted key names (listed there)
so a caller key cannot occupy the same metadata key as an OA-emitted field. OA-emitted keys are NOT
nested under a sub-object — that would place them where Langfuse filtering does not reach.

Per §3.4, the Langfuse mapping is one specific instance of the per-backend propagation pattern
for caller-supplied invocation metadata. Langfuse's data model treats `trace.metadata` and
`observation.metadata` as typed top-level fields separate from OTel span attributes; the
Langfuse observer must populate them explicitly. OTel-attribute-based backends (Phoenix /
Arize, Honeycomb, Datadog APM, HyperDX) do NOT need this per-backend propagation; they inherit
the §5.6 `openarmature.user.*` cross-cutting attributes from the OTel observer's span
emission.

**Distinction from Langfuse Sessions / Users.** Langfuse's `trace.metadata` field (the target of
§3.4's caller-supplied metadata propagation) is distinct from Langfuse's dedicated cross-trace
grouping fields `trace.sessionId` and `trace.userId`. Arbitrary caller metadata is per-invocation
key/value enrichment used for filtering and search; it lands as top-level `trace.metadata.<key>`
and is NOT, in general, promoted to the dedicated grouping fields. Two specific exceptions are
defined in §8.4.1: `openarmature.session_id` sources `trace.sessionId` (grouping traces sharing a
session id into one Langfuse Session), and the recognized `userId` caller-metadata key is
additionally promoted to `trace.userId` (the Users dimension) while also remaining at
`trace.metadata.userId`. Outside those two, metadata and the grouping fields are complementary and
orthogonal surfaces.

**Langfuse-specific constraints on caller-supplied metadata.** Langfuse's documentation
states that propagated metadata keys are limited to alphanumeric characters, and that
string-valued entries are limited to 200 characters. Non-string scalar values (int, float,
bool) and homogeneous arrays — all permitted by §3.4 — propagate per the Langfuse SDK's
native handling (typically preserved as their native type in the metadata payload; the
200-character limit does not apply to non-string scalars). Callers wiring OA to a Langfuse
backend SHOULD use alphanumeric keys (e.g., camelCase like `tenantId`) and keep
string-valued entries within Langfuse's 200-character bound. The OA API-boundary
validation does NOT enforce these constraints by default (they are Langfuse-specific, not
spec-wide per §3.4 cross-backend portability); a key or value that violates Langfuse's
constraints reaches the Langfuse observer and is handled per the Langfuse SDK's error /
truncation semantics. Implementations MAY expand their `invoke()`-boundary rejected-key set
to also catch Langfuse-specific constraints early, per §3.4's MAY-expand allowance.

#### 8.4.1 Trace-level mapping (sourced from invocation span attributes)

| OA source | Langfuse Trace field |
|---|---|
| `openarmature.invocation_id` | `trace.id` — a 128-bit id as 32 lowercase hex. A UUID `invocation_id` maps to its hex form (dashes stripped); a non-UUID value maps to a deterministic `SHA-256`-based derivation, with the raw id also written to `trace.metadata.invocation_id`. See the *`trace.id` derivation* note below the table. |
| `openarmature.correlation_id` | `trace.metadata.correlation_id` AND propagated to every observation's `metadata.correlation_id` per §8.5 |
| `openarmature.graph.entry_node` | `trace.metadata.entry_node` |
| `openarmature.graph.spec_version` | `trace.metadata.spec_version` |
| `openarmature.implementation.name` | `trace.metadata.implementation_name` |
| `openarmature.implementation.version` | `trace.metadata.implementation_version` |
| (caller-supplied invocation label OR entry node name, per §8.6) | `trace.name` |
| §4.4 detached-mode dispatch context: the parent invocation's `invocation_id` | `trace.metadata.detached_from_invocation_id` — emitted on the detached child trace only (a trace produced by detached-mode dispatch per §4.4). Points back to the parent invocation for inverse lookup. Sibling to `trace.metadata.correlation_id` (preserved across detached / parent traces per §3.1, providing the forward direction). Absent on non-detached traces. |
| Each entry `(key, value)` in the in-scope caller-supplied invocation metadata at trace emission time (per §3.4, including any mid-invocation augmentations applied before trace closure) | `trace.metadata.<key>` (top level, sibling to `correlation_id` / `entry_node` / `spec_version`; NOT nested under a `user` sub-object so Langfuse UI filtering on `metadata.<key>` matches what callers supplied; implementations SHOULD use Langfuse SDK's `trace.update(metadata: ...)` to apply mid-invocation augmentations to the open Trace) |
| `initial_state` at invocation entry — sourced via the *Trace input/output sourcing* paragraph below | `trace.input` |
| Final state at invocation exit — sourced via the *Trace input/output sourcing* paragraph below | `trace.output` |
| `openarmature.session_id` (per §5.6; present when the invocation is session-bound per the sessions capability / proposal 0020) | `trace.sessionId` — groups every trace sharing the session id under one Langfuse Session. Absent when the invocation is not session-bound. See *Session / user trace-field sourcing* below. |
| The recognized `userId` key in the in-scope caller-supplied invocation metadata (per §3.4), promoted by the Langfuse observer | `trace.userId` — populates Langfuse's first-class user dimension (Users dashboard, per-user filtering); additive (the value also remains at `trace.metadata.userId`). Absent when no `userId` key is in scope. See *Session / user trace-field sourcing* below. |

**Session / user trace-field sourcing.** Langfuse exposes two dedicated cross-trace grouping
fields on the Trace object — `sessionId` and `userId` — distinct from `trace.metadata`. They are
sourced as follows.

*`trace.sessionId`.* When the invocation is session-bound (the caller supplied a `session_id` at
`invoke()`, surfaced as `openarmature.session_id` per §5.6), the Langfuse observer MUST set
`trace.sessionId` to that value; when the invocation is not session-bound, `trace.sessionId` is
unset. Because `session_id` spans many invocations by design (sessions capability §3) and is
unchanged across detached / parent traces (§5.6), every trace produced under one session id —
whether from a separate per-turn `invoke()` or a detached child — carries the same
`trace.sessionId`, and Langfuse groups them into one Session. A session-bound invocation that
suspends and resumes remains the same session-bound invocation; its trace(s) carry the session id
unchanged, so grouping follows the session id the sessions capability holds across the session's
invocations, not the resume mechanics.

*`trace.userId`.* OA has no first-class user concept; the user identity is an observability
dimension carried in caller-supplied invocation metadata (§3.4). The Langfuse observer recognizes
the `userId` key in the in-scope caller metadata (per §3.4, including any mid-invocation
augmentation applied before trace closure) and MUST promote it: when a `userId` key is in scope
the observer sets `trace.userId` to its value **automatically** (promotion is not gated behind an
opt-in); when absent, `trace.userId` is unset. Promotion is **additive** — the `userId` entry also
remains a top-level `trace.metadata.userId` key per the caller-metadata row above; the observer
does not remove it. The recognized key is `userId`, not `user_id`: it is a caller-supplied *read*
key, matching both its target field (`trace.userId`) and §3.4's caller-metadata examples (`userId`,
`tenantId`) with zero translation — snake_case is OA's convention for keys it *emits* (the §3.4 /
§8.4 reserved set), not for a key it recognizes. `userId` is **not** a reserved key (§3.4): unlike
the OA-emitted keys reserved against collision, it is a caller key OA reads and promotes, so it is
recognized, not rejected. A caller using `userId` to mean something other than an end-user identity
will see it surface in the Users dimension; this is rare, and a configurable promotion-key name is
a future tightening.

*OTel data-model asymmetry.* `sessionId` and `userId` are Langfuse Trace-level fields with no
OpenTelemetry trace-level equivalent (an OTel trace is a set of spans sharing a `trace_id`, with no
trace-level session or user field). The OTel side already carries the same data as span attributes
— `openarmature.session_id` (§5.6) in sessioned mode and the `openarmature.user.*` caller-metadata
family (§3.4) — so this mapping adds no OTel attribute and is Langfuse-specific by data-model
construction.

**Detached-trace attribution sourcing (per §4.4).** A detached child trace's
`trace.metadata.implementation_name` / `implementation_version` rows source from the detached
invocation span's §5.1 attributes — now normatively present at every detached trace root per §4.4
— so the OTel and Langfuse sides share one canonical attribution source. The
`trace.metadata.detached_from_invocation_id` row (above) points to the **shared** `invocation_id`
(the engine-level run identity carried identically on both the parent and detached invocation
spans); it is a back-pointer recording which invocation the separately-rendered trace belongs to,
not a pointer from a fresh child id to a distinct parent id. Langfuse has no per-trace "invocation
span" concept (the Trace entity is the invocation-level container), so the OTel
invocation-span-at-root change has no direct Langfuse analog — the Trace already plays that role.

**`trace.id` derivation (caller-supplied `invocation_id`).** Langfuse (OTel-based) requires
`trace.id` to be a 128-bit value rendered as 32 lowercase hex characters. Per §5.1 the
`invocation_id` MAY be caller-supplied and need not be a UUID, so the Langfuse mapping derives
`trace.id` as follows:

- **`invocation_id` is a valid UUID:** `trace.id` = the UUID's 32-character lowercase hex form
  (dashes stripped). Direct lookup by `invocation_id` works (strip dashes to search).
- **`invocation_id` is not a UUID:** `trace.id` = the first 16 bytes of `SHA-256(invocation_id)`
  (UTF-8 bytes), rendered as 32 lowercase hex. The raw `invocation_id` is ALSO written to
  `trace.metadata.invocation_id` so lookup by the caller's original value works via Langfuse
  metadata filtering (a top-level metadata key). The derivation MUST be deterministic and stable
  across implementations.

This non-UUID derivation is exactly Langfuse's own `create_trace_id(seed)` helper
(`sha256(seed.encode("utf-8")).digest()[:16].hex()`), so the derived `trace.id` equals
`create_trace_id(seed: invocation_id)`: a consumer can reproduce or look up the trace id from its
raw id via the helper. (`trace.metadata.invocation_id` is reserved against caller-metadata
collision per §3.4.)

**Trace input/output sourcing.** Trace-level input/output emission is governed by a
Langfuse-observer-level privacy knob and a three-lever decision tree.

**`disable_state_payload: bool`** — Langfuse-observer-level opt-out for Trace-level `input` /
`output` payload emission. Default ON, mirroring §5.5.4's `disable_provider_payload` privacy-safe
posture. When ON, the observer does NOT serialize `initial_state` / final state directly onto
`trace.input` / `trace.output`; the default-off minimal stub (below) applies unless a caller
hook overrides. When OFF, the observer serializes `initial_state` → `trace.input` and final
state → `trace.output`, subject to the existing payload-byte-cap truncation (§5.5.5). The two
payload-privacy knobs (`disable_provider_payload` from §5.5.4 and the new `disable_state_payload`
here) are independent: the former controls Generation-level input/output; the latter controls
Trace-level input/output. Implementations MAY expose them as a single combined flag for
convenience, but the spec defines them as two separate concerns so callers can opt one in
without the other — they're independent concerns with different threat models (LLM payload =
model interaction transcript; Trace-level state payload = application state shape).

The Trace-level input/output sources resolve via the following decision tree, applied
independently to each of `trace.input` and `trace.output`:

1. **Caller hook supplied AND returns a non-null value** → the hook's return value is
   serialized to the Trace field.
2. **`disable_state_payload` is OFF** → the raw state object (`initial_state` for input, final
   state for output) is serialized to the Trace field, subject to the existing
   payload-byte-cap truncation.
3. **Otherwise (default)** → the minimal stub:
   - `trace.input` = `{"entry_node": <entry node name>, "correlation_id": <correlation ID>}`.
   - `trace.output` = `{"final_node": <name of the node whose execution preceded the
     END-reached transition, or that raised>, "status": <status enum below>}`.

The minimal stub carries no application payload — `entry_node` is the graph's declared entry
node name (already emitted as `trace.metadata.entry_node` above) and `correlation_id` is the
invocation's correlation ID (already emitted as `trace.metadata.correlation_id` per §8.5);
`final_node` is the graph-level identifier of the last node executed, not the node's payload.
The stub is therefore privacy-safe by construction.

**`status` enum.** The stub `trace.output.status` MUST be one of:

- `"completed"` — invocation reached END normally.
- `"failed"` — invocation raised at any node, edge, reducer, or boundary validator before
  reaching END.

The enum is closed at this spec version. Future proposals may extend it (e.g., suspension
states once that capability lands) via the same maintenance discipline §8.4's emitted-key set
uses.

**Caller-hook contract.** Implementations MAY expose two optional hook callables on the §8
LangfuseObserver construction surface (per-language idiomatic naming and shape — keyword
constructor arguments, configuration record fields, builder methods, etc.; the spec defines the
contract, not the surface syntax):

- `trace_input_from_state(state) → InputValue`: called once per invocation, at
  invocation entry, after the engine has constructed `initial_state` and before any node runs.
  Takes the raw state object (the typed-state instance in language-idiomatic form). Returns
  the value to use as `trace.input`. Returning the language's null sentinel falls through to
  the next lever in the decision tree.
- `trace_output_from_state(state) → OutputValue`: called once per invocation, at
  invocation exit, after the engine has produced the final state (whether the invocation
  reached END or failed). Same signature shape; falls through to the next lever on null.

Hook return types: any JSON-serializable value (object, array, primitive, or string).
Implementations MUST apply the existing payload-byte-cap truncation if a hook's return value
exceeds the cap.

Hook signature takes the raw state, not a typed wrapper or `NodeEvent` — minimum added surface
area, consistent with the framework's "transparency over abstraction" framing.

**Resume semantics.** On a resumed invocation (`invoke(resume_invocation: ...)` per
pipeline-utilities §10.4), the framework mints a fresh `invocation_id` and therefore a fresh
Langfuse trace per the *`trace.id` derivation* note above. The hooks fire on the resumed
invocation as if it were a new invocation, writing to the resumed trace's `input` / `output`.
They do NOT overwrite the original (now-completed) trace's fields — Langfuse trace identity is
per-`invocation_id`, and the resumed trace is a separate Langfuse object. The `correlation_id`
is preserved across the original and resumed traces (per §3.1), so the operator can correlate
the resume to its original via metadata filtering.

**Implementation surface caveat.** Implementations bind the §8.4.1 contract to whichever vendor
SDK method projects trace-level input / output values into the Langfuse UI's headline Input /
Output columns. As of Langfuse SDK v4 (empirically verified 2026-05-31), this is the
`set_current_trace_io` / `Span.set_trace_io` family, which the SDK marks as deprecated with
stated removal in a future major version. The non-deprecated `propagate_attributes` method does
not currently project trace-level input / output values to the headline columns. The §8.4.1
contract (three-lever decision tree, hook contract, status enum, resume semantics) is
independent of which SDK method populates the values and remains stable across SDK migrations;
implementations track vendor SDK releases for migration-path updates. The operational tracking
record — verified-against SDK version, per-row re-verification cadence — lives at
`docs/compatibility.md` per the *External-dependency adoption* policy (`GOVERNANCE.md`); the
caveat above and the compatibility-page row are kept in sync when re-verification updates
either.

**Isolation on a shared provider (§6).** When openarmature constructs the Langfuse client (§8.9
mode b) and the client is on a provider shared with the application, the Trace-level state payload
above is subject to §6's payload-leak invariant, exactly as the Generation-level provider payload
is: openarmature isolates by default, **raises** where it establishes the state payload would reach
a shared provider (the state channel is a construction-determinable payload channel), and
**suppresses** — forcing the minimal stub (raw state not serialized, a supplied
`trace_input_from_state` / `trace_output_from_state` hook not applied) — where it cannot establish
the binding, unless the caller has accepted a shared provider.

#### 8.4.2 Observation-level mapping (sourced from node / subgraph / fan-out span attributes)

| OA source | Langfuse Observation field |
|---|---|
| `openarmature.node.name` | `observation.name` |
| `openarmature.node.namespace` | `observation.metadata.namespace` (string array preserved as-is) |
| `openarmature.node.step` | `observation.metadata.step` |
| `openarmature.node.attempt_index` | `observation.metadata.attempt_index` |
| `openarmature.node.fan_out_index` | `observation.metadata.fan_out_index` (when present) |
| graph-engine §6 NodeEvent `branch_name` (per parallel branches, proposal 0011) | `observation.metadata.branch_name` (when present, per-branch Span observation; sibling to `fan_out_index` for parallel-branches disambiguation, the same role `fan_out_index` plays for fan-out). Absent on observations from nodes outside any parallel-branches subgraph. |
| `openarmature.subgraph.name` | `observation.metadata.subgraph_name` (when present) |
| `openarmature.fan_out.item_count` | `observation.metadata.fan_out_item_count` (fan-out node Span observation only) |
| `openarmature.fan_out.concurrency` | `observation.metadata.fan_out_concurrency` (fan-out node Span observation only) |
| `openarmature.fan_out.error_policy` | `observation.metadata.fan_out_error_policy` (fan-out node Span observation only) |
| `openarmature.fan_out.parent_node_name` | `observation.metadata.fan_out_parent_node_name` (fan-out instance Span observation only) |
| `openarmature.parallel_branches.branch_count` | `observation.metadata.parallel_branches_branch_count` (parallel-branches node Span observation only) |
| `openarmature.parallel_branches.error_policy` | `observation.metadata.parallel_branches_error_policy` (parallel-branches node Span observation only) |
| `openarmature.parallel_branches.parent_node_name` | `observation.metadata.parallel_branches_parent_node_name` (per-branch dispatch Span observation only) |
| §4.4 detached-mode: dispatching observation marks itself when it fires a detached child | `observation.metadata.detached` — boolean `true` on the parent-side dispatching observation that dispatches a detached subgraph or fan-out instance. Absent (or `false`) on non-dispatch observations and on observations that dispatch non-detached children. |
| `openarmature.correlation_id` | `observation.metadata.correlation_id` (cross-cutting per §8.5) |
| Each entry `(key, value)` in the in-scope caller-supplied invocation metadata at the observation's emission time (per §3.4) | `observation.metadata.<key>` on EVERY Observation (top level, same propagation rationale as `correlation_id`; lets users filter across observations from detached subgraphs / fan-outs in one Langfuse UI query). For the fan-out per-instance use case, each instance's observations carry that instance's augmented metadata (per §3.4 per-async-context scoping), so adopters can filter Langfuse by the per-instance identifier (e.g., `productId`) to find that specific instance's subtree. |
| `openarmature.error.category` | `observation.level = "ERROR"`, `observation.statusMessage = <category>` |
| `error_type` / `error_message`: failed **Generation / Embedding / Tool / Retriever** observations (§8.4.3 / §8.4.5 / §8.4.6 / §8.4.7; from `LlmFailedEvent` §5.5.7 / `EmbeddingFailedEvent` §5.5.9 / `ToolCallFailedEvent` §5.5.12 / `RerankFailedEvent` §5.5.14) | `observation.metadata.error_type` / `observation.metadata.error_message`. `error_type` is a classification token and is **not** gated. `error_message` is harvested exception text, **gated by `disable_provider_payload`** (§5.5.4, default `true`, so it is absent under the default posture) and, when the flag permits it, subject to §6's payload-leak invariant like the rest of the provider payload. Where the message is omitted the observation still carries `error_type` and its error **category**, and the message **MUST NOT** be surfaced through `statusMessage` instead (§6). In-cell-scoped to those four provider observation types. A node `Span` carries only `error.category` here (its category is the §4.2 graph-engine mapping: a node Span harvests no provider exception). Framework-emitted observer events these tables do not render, notably the failure-isolation event (pipeline-utilities §6.3), which is a distinct event kind that does not reuse `NodeEvent.error`, have **no** mapping here at all: a harvested exception message from such an event (its `caught_exception` detail) is mapped by no §8.4.x table and is **over-emission** (§8.4 *Exhaustive mapping*), so it **MUST NOT** be written to any Langfuse observation; the caller consumes that detail from the event itself (§6.3 `caught_exception` / `on_caught`). On a failed **Generation** the `error_message` is the exception string, **distinct** from any payload-gated `generation.output` (§8.4.3): `structured_output_invalid` carries both, while `provider_invalid_request` / timeout / `provider_unavailable` carries no output, so the error message is its only harvested error content. A Generation retains its error **category** like Embedding / Retriever (§5.5.7); only a Tool failure has none (§8.4.6). |

#### 8.4.3 Generation-specific mapping (sourced from LLM provider span attributes)

Generation observations inherit the §8.4.2 observation-level mapping above (name, metadata.*,
level/statusMessage). The fields below are additional, specific to Generations.

The Generation's parent observation follows the same resolution as the OTel LLM span (§5.5
*Lineage-resolved parent*): the calling node's `Span` observation identified by the event's lineage
chain, and — when that observation is not the call's immediate enclosure — the nearest enclosing
ancestor observation per the §4.3 rule, resolved **structurally** per §5.5 rather than by which
observations the observer has materialized. Because both trees resolve the same way, the Langfuse
observation tree and the OTel span tree produce the same parent for the nested and orphan cases; that
parity is what would break if either side kept walking to the nearest *open* ancestor.

| OA attribute (per §5.5) | Langfuse Generation field |
|---|---|
| `openarmature.llm.model` (and `gen_ai.request.model`) | `generation.model` |
| Each `gen_ai.request.*` request-parameter attribute defined in §5.5.2 | `generation.modelParameters.<suffix>` — the §5.5.2 attribute's suffix after `gen_ai.request.` becomes the key under `modelParameters` (e.g., `gen_ai.request.temperature` → `modelParameters.temperature`). Emitted only when the source attribute is set. As §5.5.2 evolves to add further request-parameter attributes, the Langfuse `modelParameters` set expands by inclusion without further §8.4.3 edits. |
| `openarmature.llm.request.prompt_cache.automatic` (§5.5.16) | `generation.modelParameters.prompt_cache_automatic` |
| `openarmature.llm.request.prompt_cache.ttl` (§5.5.16) | `generation.modelParameters.prompt_cache_ttl` |
| `openarmature.llm.input.messages` (when payload enabled per §5.5.4) | `generation.input` (parsed back from the JSON-encoded OA attribute string to the native message-list structure) |
| `openarmature.llm.output.content` (when payload enabled per §5.5.4) | `generation.output` |
| `openarmature.llm.request.extras` (when payload enabled per §5.5.4) | `generation.metadata.request_extras` (the JSON-encoded OA attribute parsed back to a native object) |
| `openarmature.llm.usage.prompt_tokens` (and `gen_ai.usage.input_tokens`), less `openarmature.llm.cache_read.input_tokens` and `openarmature.llm.cache_creation.input_tokens` | `generation.usageDetails.input` |
| `openarmature.llm.cache_read.input_tokens` | `generation.usageDetails.input_cache_read` |
| `openarmature.llm.cache_creation.input_tokens`, less `openarmature.llm.cache_creation.long_ttl.input_tokens` | `generation.usageDetails.input_cache_creation` |
| `openarmature.llm.cache_creation.long_ttl.input_tokens` | `generation.usageDetails.input_cache_creation_1h` |
| `openarmature.llm.usage.completion_tokens` (and `gen_ai.usage.output_tokens`) | `generation.usageDetails.output` |
| `openarmature.llm.usage.total_tokens` | `generation.usageDetails.total` |
| `openarmature.llm.finish_reason` (and `gen_ai.response.finish_reasons[0]`) | `generation.metadata.finish_reason` |
| `gen_ai.system` | `generation.metadata.system` |
| `gen_ai.response.model` (when set) | `generation.metadata.response_model` |
| `gen_ai.response.id` (when set) | `generation.metadata.response_id` |
| `openarmature.llm.request.cache_breakpoints` (§5.5.16) | `generation.metadata.cache_breakpoints` |

Each `generation.usageDetails` key is **omitted** when its source counter is not reported (absent, or
malformed per llm-provider §7 *Malformed usage counter*), so the Langfuse usage map carries only the
counters the provider reported, as the `Embedding` / `Retriever` observations' `usageDetails` already omit a
not-reported figure. A counter that is not reported subtracts nothing: when the counter a key starts from is
not reported, that key is omitted and the others are still sent. A key whose subtraction comes out negative,
because the provider reported more cached tokens than input tokens or more long-lifetime writes than
writes, is omitted too.

**Usage keys.** Langfuse treats each key of a generation's usage as a separate bucket and counts each token
in exactly one. It stores a usage map as sent, without subtracting anything, and prices each bucket at the
model's price for that key. So `input` MUST leave out the tokens read from or written to a cache, which
have buckets of their own. The Generation's usage MUST be sent as `usageDetails`, Langfuse's open usage
map, and MUST NOT be sent as `usage`, the older field the Langfuse API marks deprecated, whose token counts
are `input`, `output` and `total` with no cache key; §8.4.5 and §8.4.7 send theirs as `usageDetails` too.
`total` is always the provider's `total_tokens`, never a sum of the buckets: a provider's total can count
tokens no bucket holds, as Gemini's can, and a bucket can be omitted (above).

`input_cache_read` and `input_cache_creation` are the key names Langfuse's built-in price definitions
carry for every OpenAI chat, Anthropic and Gemini model that prices a cache read or write, so one pair
serves every mapping. `input_cache_creation` carries the short-lifetime write price.
`input_cache_creation_1h` carries the long-lifetime price, and only Anthropic definitions have it; only
llm-provider §8.2 reports the long part, so the key reaches Langfuse only for Anthropic calls. An OpenAI
call that asks for the `long` class writes at OpenAI's 30-minute lifetime (llm-provider §8.1.1), so the
short rate is its price. Chat Completions reports its writes without a lifetime split, and the mapping does
not infer one from the request: llm-provider §6's usage fields carry what the provider reports.

**Cache settings.** The three §5.5.16 rows are each emitted only when their source attribute is set. The
two settings sit in `modelParameters` beside the §5.5.2 request settings. The locators describe the
request's layout rather than a model setting, so they go to `metadata`, under a key §3.4 reserves. None of
the three is gated by `disable_provider_payload`, and a failed Generation carries them as a successful one
does, from the `LlmFailedEvent` (graph-engine §6).

When a generation's finish_reason is an error condition (e.g., `"content_filter"`, `"length"` —
vendor-specific), the implementation MAY also set `observation.level = "WARNING"` to surface the
condition in the Langfuse UI; this is RECOMMENDED but not MUST (different vendors carry
different "soft error" semantics, and the OA error category mechanism in §4.2 covers hard
failures via the `openarmature.error.category` mapping above).

**Token-budget WARNING (proposal 0083); failure-path exceeded flag (proposal 0109).** Similarly, when an active
prompt's `token_budget` is exceeded (observability §5.5.15), the implementation SHOULD set
`observation.level = "WARNING"` with a `statusMessage` naming the exceeded bound (e.g.
`"token budget exceeded: input 1500 > 1000"`); the budget values map to `generation.metadata.token_budget.*`. A
hard `ERROR`-level failure (§4.2 / §8.4.2) takes precedence over the WARNING **level / statusMessage** when both
apply — but the exceedance itself stays discoverable: the observer **MUST** additionally set a single any-bound
boolean **`generation.metadata.token_budget_exceeded`** (a flat sibling of `generation.metadata.token_budget.*`,
not a nested field under it) **regardless of `observation.level`**, `true` when the call's usage crossed any
declared bound — the same §5.5.15 evaluation the OTel `openarmature.llm.token_budget.exceeded` attribute uses. So
an over-budget **failure**, where the `ERROR` level / statusMessage win, is still discoverable at parity with the
OTel attribute (the ERROR status is unchanged; the flag is additive metadata). The flag is emitted (`true` or
`false`) whenever a budget was declared and at least one bound is evaluable, and is **absent** — not `false` —
when no bound is evaluable (all relevant counters not-reported, per 0101). Under call-level retry the level,
the `statusMessage` and the flag come once per call from the terminal typed event (§5.5.15), so on a retried
call the `statusMessage`'s actual count can be smaller than `usageDetails.input`, which counts every attempt.

**Failed Generation for `structured_output_invalid`.** On a `structured_output_invalid` failure (the
graph-engine §6 `LlmFailedEvent` response-side surface, per §5.5.7), the **failed** Generation populates
the same Generation fields the table above maps for a success — `generation.output` from `output_content`
(payload-gated per §5.5.4), `generation.usageDetails` from the usage record, and
`generation.metadata.finish_reason` / `response_model` / `response_id` — **in addition to** its
`level = "ERROR"` + `openarmature.error.category` mapping (§8.4.2), not in place of it. The failed
generation thus shows the raw output, real token usage, and the stop reason (`finish_reason == "length"`
= truncation) rather than null / zero. Every other failure category carries no response, and nor does a
failure raised after the call's last dispatched attempt, whatever its category (graph-engine §6). Such a
failed Generation has `output` absent, and `usageDetails` absent unless an attempt of the call reported usage
(*Call-level retry* below).

**Failed Generation error message (payload-gated).** Independently of the response-side output above, a failed
Generation of any category, sourced from the graph-engine §6 `LlmFailedEvent` (§5.5.7), carries `error_type` in
`observation.metadata` under every posture wherever the failure event supplies one (it is optional and may be
`null`, §5.5.12), and `error_message` **only when `disable_provider_payload` is
`false`** (§5.5.4). The flag defaults to `true`, so under the default posture a failed Generation carries its
`error_type` and its error **category** without the exception text. Where the flag permits the message, it is
additionally subject to §6's payload-leak invariant like the rest of the provider payload.

The `error_message` is the raised exception's string, a harvested surface **distinct** from
`generation.output`: a `structured_output_invalid` failure carries both, while every other failure category
(for example `provider_invalid_request`, a timeout, `provider_unavailable`) carries no output, so the error
message is the Generation's only harvested error content. That is why the payload flag governs both. Unlike a
Tool failure (no category, §8.4.6), a failed Generation always has an error category (§5.5.7), so it retains
its `statusMessage` when the message is omitted, and the message **MUST NOT** be surfaced through
`statusMessage` as a substitute (§6).

**Call-level retry — one terminal Generation per call.** §5.5 emits N per-attempt OTel spans under call-level
retry (llm-provider §7.1, disambiguated by `openarmature.llm.attempt_index`), but the Langfuse mapping renders
**exactly one Generation per `complete()` call**, not one per attempt: it maps to the logical call's terminal
outcome, so the per-attempt detail stays the OTel span surface only. On a successful call (after any retries)
the single Generation is the terminal completion the typed `LlmCompletionEvent` reports (§5.5.7, fired per
completion); on retry exhaustion it is the terminal failed Generation (`observation.level = "ERROR"` + the §4
category, per the §8.4.2 mapping, and, when that terminal failure is `structured_output_invalid`, also
`generation.output` and `metadata.finish_reason` from the `LlmFailedEvent` response-side surface, per the
*Failed Generation* note above). The Generation's `output` and `metadata.finish_reason` come from the
terminal typed event, its `usageDetails` from every attempt, and its `metadata.call_attempts` from the attempt
summary.
This differs from **node-level** retry (pipeline-utilities §6.1), where each node attempt is its own logical
run and §8.3 renders one observation per attempt, keyed by `observation.metadata.attempt_index`.

**Usage under call-level retry.** The Generation's `usageDetails` counts every attempt the call dispatched.
Each `usageDetails` key is the sum, over the records of the terminal event's `attempts` (graph-engine §6),
of the value the rows above give for that record's `usage`, so the omission and subtraction rules apply to
each attempt on its own. A key that no attempt yields is omitted. `total` is the sum of the attempts'
reported `total_tokens`. An attempt with a null `usage` contributes nothing. A call with one attempt sends
that attempt's values.

The sum applies to a failed Generation too. A failed Generation whose own category carries no response still
carries the usage of earlier attempts that had one. Langfuse prices each usage bucket, so the Generation's
cost is the cost of every request the call made. The event's own `usage` still reports only the call's
outcome (graph-engine §6).

**The attempt summary.** When the terminal event's `attempts` holds more than one record, the Generation
carries it as `generation.metadata.call_attempts`: the list of attempt records, each with all five keys,
`attempt_index`, `retry_reason`, `finish_reason`, `error_category` and `usage`, and a null value written as
JSON null rather than left out. It is not gated by `disable_provider_payload`, since none of its fields is
model text. A single-attempt call omits it. Its Generation then carries that attempt's facts, except when
the call failed after the attempt, before a second request went out: the attempt's own `finish_reason` and
`error_category` then show on its span (§5.5) and in the event's `attempts`, not on the Generation. §3.4
reserves the key.

**Token events are not rendered (streaming, proposal 0062).** The bundled Langfuse observer does NOT
render the graph-engine §6 `LlmTokenEvent`: no per-token observations. The Generation observation
collapses the streamed deltas back into one input / output payload at the terminal
`LlmCompletionEvent`, exactly as for a non-streamed call. `LlmTokenEvent` is for custom forwarding
observers (§9), not the bundled Generation mapping.

#### 8.4.4 Prompt linkage mapping (sourced from prompt-management §11 attributes)

When the LLM provider span carries `openarmature.prompt.*` attributes (per prompt-management
§11), the Generation observation MUST surface the prompt identity. The mechanism depends on what
the prompt's source backend provides — not on which specific backend it is. Two cases:

1. **The prompt's source exposes a Langfuse Prompt reference.** Any prompt backend that attaches
   an accessible Langfuse Prompt entity to the rendered prompt qualifies. A Langfuse-native
   PromptBackend is the obvious case, but the contract is open to other backends that may expose
   the same — e.g., a federated proxy backend that resolves through Langfuse, a custom backend
   that mirrors prompts to Langfuse, or any future backend that interoperates with the Langfuse
   Prompt entity. In all such cases the Generation observation MUST be linked to that Langfuse
   Prompt entity via Langfuse's native link mechanism (the Generation API accepts a prompt
   reference; the SDK call shape is implementation detail). The metadata fields below MUST also
   be set redundantly so consumers can query without traversing the link.
2. **The prompt's source does NOT expose a Langfuse Prompt reference.** This covers all backends
   that have no native Langfuse Prompt counterpart — filesystem, in-memory, and any other
   non-Langfuse-aware backend (current or future). No Prompt-entity link is established;
   identity surfaces via metadata only.

The trigger for case 1 versus case 2 is whether a Langfuse Prompt reference is available on the
prompt record at emission time. As of v0.26.0 (prompt-management proposal 0033), the reference
lives at a spec-defined location: `Prompt.observability_entities['langfuse_prompt']`. When the
key is present (value is the opaque Langfuse SDK Prompt reference), case 1 applies; when the
key is absent or `observability_entities` is `null`, case 2 applies. The Langfuse observer
MUST establish the link when the reference is present and MUST NOT fabricate one when absent.

In both cases the following metadata is set:

| OA attribute (per prompt-management §11) | Langfuse Generation field |
|---|---|
| `openarmature.prompt.name` | `generation.metadata.prompt.name` |
| `openarmature.prompt.version` | `generation.metadata.prompt.version` |
| `openarmature.prompt.label` | `generation.metadata.prompt.label` |
| `openarmature.prompt.template_hash` | `generation.metadata.prompt.template_hash` |
| `openarmature.prompt.rendered_hash` | `generation.metadata.prompt.rendered_hash` |

The `generation.metadata.prompt` map's shape is normative for cross-implementation parity.
Implementations MUST NOT collapse it into flat metadata keys (e.g., `metadata.prompt_name` flat
strings) when the structured shape above is available — the structured form lets Langfuse UI
extensions render prompt identity uniformly.

**Prompt-group propagation.** When `openarmature.prompt.group_name` is set on spans participating
in a `PromptGroup` (per prompt-management §9 / §11), the value propagates to
`observation.metadata.prompt_group_name` on every participating observation — including each
Generation observation for the group's LLM calls and any wrapping node/subgraph Span observations
carrying the group_name. Unlike the per-Generation prompt-identity fields above, this is an
observation-level attribute and follows the §8.4.2 observation-level mapping pattern.

#### 8.4.5 Embedding-specific mapping (sourced from embedding provider span attributes)

`EmbeddingProvider.embed()` calls (per the retrieval-provider capability) map onto Langfuse's
dedicated `Embedding` observation type — NOT `Generation` with an operation discriminator. The
dedicated observation type carries embedding-specific semantics (`model`, `usageDetails.input`,
`input` strings, `output` vectors) directly; Langfuse's cost-tracking machinery understands the
`Embedding` type's `usageDetails` field natively. Implementations create the observation via the
Langfuse SDK's `asType: "embedding"` parameter (or per-language idiomatic equivalent). The
observation's parent follows the §5.5 *Lineage-resolved parent* resolution (the calling node's
observation identified by the event's lineage chain, or the nearest enclosing ancestor when that
observation is not the call's immediate enclosure, resolved structurally per §5.5),
as for the Generation (§8.4.3) and Tool (§8.4.6) observations.

The observation type is `Embedding` per Langfuse's data model (10 observation types currently:
`Event`, `Span`, `Generation`, `Agent`, `Tool`, `Chain`, `Retriever`, `Evaluator`, `Embedding`,
`Guardrail`).

Field mappings:

| Embedding observation field | Source |
|---|---|
| `embedding.model` | `EmbeddingEvent.response_model` (the provider's returned model; falls back to `EmbeddingEvent.model`, the requested model, when the provider returns none). |
| `embedding.input` | The `EmbeddingEvent.input_strings`. Privacy-gated per `disable_provider_payload` (§5.5.4). When the flag is `true` (default), this field is NOT populated. |
| `embedding.output` | The `EmbeddingEvent.output_vectors` (the embedding vectors, themselves sourced from `EmbeddingResponse.vectors` at dispatch). Privacy-gated per `disable_provider_payload`. |
| `embedding.usageDetails.input` | `EmbeddingEvent.usage.input_tokens` when populated. Omitted when the embedding call reports no usage record (`usage = null`, e.g. TEI `/embed`); Langfuse's `usageDetails` is an open-shape map carrying only the usage figures the provider reported, so it is an empty map when none are (no `input` key). |
| `embedding.metadata.openarmature_input_count` | The length of `input_strings`. |
| `embedding.metadata.openarmature_dimensions` | The output vector dimensionality. |
| `embedding.metadata.openarmature_response_id` | `EmbeddingEvent.response_id` when present. |

**Privacy posture for embedding observations.** Both `input` strings and `output` vectors are
payload-bearing data on the same footing — both gated by `disable_provider_payload` (default
`true` per §5.5.4). When the flag is `true`, the `Embedding` observation populates `model` +
`usageDetails` + identity metadata only; both `input` and `output` are NOT populated. When
`false`, both fields populate fully. On a **failed** Embedding observation the same flag additionally
withholds `metadata.error_message` (proposal 0118); `metadata.error_type`, where the failure event
supplies one, and the error category / `statusMessage` emit regardless, being classifications rather
than harvested text (§5.5.4).

Vectors are classified as payload-bearing because embedding-inversion research (e.g., the
vec2text line of work, Morris et al., 2023) demonstrates that vectors MAY leak source-text
information given the embedding model. The threat model for vectors is equivalent to the threat
model for raw text from the spec's perspective; gating applies uniformly. RAG applications in
particular have a corpus-leakage concern — the (text, vector) pairs accumulated in traces would
let an attacker reconstruct the embedding index and query it offline. Default-suppression is the
conservative posture.

A future observability proposal MAY introduce a tiered preview mode (e.g., truncated `input`
strings + first-N-dimensions vectors) for users wanting partial visibility without full payload
exposure. Out of scope for the v0.54.0 mapping.

**Trace-level cost rollup.** Langfuse's trace-level cost aggregation handles `Generation` +
`Embedding` observations uniformly via the per-observation `usageDetails` field. No metadata
discriminator is needed; the observation type itself discriminates. Costs from embedding calls
roll into the same `trace.totalCost` aggregation as LLM completion costs.

**Failure observations.** An `EmbeddingFailedEvent` (graph-engine §6) renders an `Embedding`
observation at `ERROR` level — the §7 `error_category` as the observation's status message and
`error_type` / `error_message` in `metadata` (the §8.4.2 error row). `error_type` is not gated; `error_message`
is **gated by `disable_provider_payload`** (§5.5.4, default `true`, so the default posture carries the type and
category without the message) and, when the flag permits it, subject to §6's payload-leak invariant. The
failure observation carries no `output` (no response was received).

#### 8.4.6 Tool-execution mapping (sourced from tool span attributes)

Tool executions (per the graph-engine §6 tool-call instrumentation scope; §5.5.11) map onto Langfuse's
dedicated `Tool` observation type — NOT a `Generation` with a metadata discriminator. Langfuse defines
`Tool` as "a tool call, for example to a weather API" (verified against current Langfuse docs); the
dedicated type carries the tool semantics (`input` / `output` / metadata) directly and integrates with
trace rollup. Implementations create the observation via the Langfuse SDK's `asType: "tool"` parameter
(or per-language idiomatic equivalent) — the `Tool` type in §8.4.5's observation-type enumeration.

Field mappings:

| Tool observation field | Source |
|---|---|
| `tool.input` | The tool `arguments`. Privacy-gated per `disable_provider_payload` (§5.5.4). When the flag is `true` (default), NOT populated. |
| `tool.output` | The tool `result`. Privacy-gated per `disable_provider_payload`. When the flag is `true` (default), NOT populated. |
| `tool.metadata.openarmature_tool_name` | The tool name (`tool_name`). |
| `tool.metadata.openarmature_tool_call_id` | The `tool_call_id` (the §5.5.10 model-request linkage) when present. |
| `tool.level` / status | `DEFAULT` on `ToolCallEvent`; `ERROR` on `ToolCallFailedEvent`, with `error_type` / `error_message` in metadata. `error_type` is not gated; `error_message` is **gated by `disable_provider_payload`** (§5.5.4, default `true`) and, when the flag permits it, subject to §6's payload-leak invariant. A `Tool` failure has **no** error category (§5.5.12), so wherever the message is omitted the observation is discriminated by its `error_type` alone and carries no message-derived status text (§6 forbids substituting the message into `statusMessage`). |

**Privacy posture.** `input` (arguments) and `output` (result) are payload-bearing, gated by
`disable_provider_payload` (default `true` per §5.5.4) identically to the other provider observations.
When the flag is `true`, the `Tool` observation populates the tool name + identity metadata (+ status)
only; `input` / `output` are NOT populated. On a **failed** Tool observation the same flag additionally
withholds `metadata.error_message` (proposal 0118), while `metadata.error_type` emits wherever the
failure event supplies one; a Tool failure carries no error category (§5.5.12), so the omitted message
**MUST NOT** be substituted into `statusMessage` (§6), and `error_type` is what distinguishes one
failure from another. Fixture 098's default-posture case gates this.

**Nesting and rollup.** Tool observations nest under the calling node's `Span` observation —
resolved lineage-aware per §5.5 *Lineage-resolved parent* (the calling node's observation identified
by the event's lineage chain, or the nearest enclosing ancestor when that observation is not the call's
immediate enclosure, resolved structurally per §5.5) — and trace-level cost /
latency aggregation includes them alongside `Generation` / `Embedding` / `Retriever` observations.

#### 8.4.7 Rerank-specific mapping (sourced from rerank provider span attributes)

`RerankProvider.rerank()` calls (per the retrieval-provider capability) map onto Langfuse's dedicated
`Retriever` observation type — NOT `Generation` with an operation discriminator. Langfuse positions
`Retriever` for "data retrieval steps, such as a call to a vector store or a database," explicitly
broader than vector-store-fetch and inclusive of reranking when it is part of the retrieval pipeline
(verified against current Langfuse docs); its field surface matches rerank's payload directly.
Implementations create the observation via the Langfuse SDK's `asType: "retriever"` parameter (or
per-language idiomatic equivalent) — the `Retriever` type in §8.4.5's observation-type enumeration. The
observation's parent follows the §5.5 *Lineage-resolved parent* resolution (the calling node's
observation identified by the event's lineage chain, or the nearest enclosing ancestor when that
observation is not the call's immediate enclosure, resolved structurally per §5.5),
as for the Generation (§8.4.3) and Tool (§8.4.6) observations.

Field mappings:

| Retriever observation field | Source |
|---|---|
| `retriever.model` | `RerankEvent.response_model` (the provider's returned model; falls back to `RerankEvent.model`, the requested model, when the provider returns none). |
| `retriever.input` | The `RerankEvent.query` + `documents`, serialized as `{query, documents}`. Privacy-gated per `disable_provider_payload` (§5.5.4). When the flag is `true` (default), NOT populated. |
| `retriever.output` | The `RerankEvent.output_results` (the scored results, each `{index, relevance_score, document?}`; themselves sourced from `RerankResponse.results` at dispatch). Privacy-gated per `disable_provider_payload`. When the flag is `true` (default), NOT populated. |
| `retriever.usageDetails.input` | `RerankEvent.usage.input_tokens` when populated. Omitted when the rerank call reports no usage record (`usage = null`, e.g. TEI `/rerank`) or the record's `input_tokens` is null. |
| `retriever.usageDetails.searchUnits` | `RerankEvent.usage.search_units` when populated. Omitted when the rerank call reports no usage record (`usage = null`, e.g. TEI `/rerank`) or the record's `search_units` is null. Langfuse's `usageDetails` is an open-shape mapping carrying only the usage figures the provider reported (an empty map when none); the spec defines the OA convention for the rerank-specific `searchUnits` key here. |
| `retriever.metadata.openarmature_query_length` | The byte length of the query (UTF-8). |
| `retriever.metadata.openarmature_document_count` | The input documents count. |
| `retriever.metadata.openarmature_top_k` | The caller-supplied `top_k` when supplied; omitted otherwise. |
| `retriever.metadata.openarmature_result_count` | The returned results count. |
| `retriever.metadata.openarmature_response_id` | `RerankEvent.response_id` when present. |

**Privacy posture for rerank observations.** Query, input documents, and result document echoes are
all payload-bearing data, gated by `disable_provider_payload` (default `true` per §5.5.4). When the
flag is `true`, the `Retriever` observation populates `model` + `usageDetails` + identity metadata
only; `input` and `output` are NOT populated. When `false`, both fields populate fully. On a **failed**
Retriever observation the same flag additionally withholds `metadata.error_message` (proposal 0118);
`metadata.error_type`, where the failure event supplies one, and the error category / `statusMessage`
emit regardless (§5.5.4).

**Trace-level cost rollup.** Langfuse's trace-level cost aggregation handles `Generation` +
`Embedding` + `Retriever` observations uniformly via the per-observation `usageDetails` field. The OA
convention adds `searchUnits` to the `usageDetails` shape for rerank; Langfuse's open `usageDetails`
mapping permits the extension. Costs from rerank calls roll into the same `trace.totalCost`
aggregation as LLM completion and embedding costs.

**Failure observations.** A `RerankFailedEvent` (graph-engine §6) renders a `Retriever` observation
at `ERROR` level — the §7 `error_category` as the observation's status message and `error_type` /
`error_message` in `metadata` (the §8.4.2 error row). `error_type` is not gated; `error_message` is **gated by
`disable_provider_payload`** (§5.5.4, default `true`, so the default posture carries the type and category
without the message) and, when the flag permits it, subject to §6's payload-leak invariant. The failure
observation carries no `output`.

#### 8.4.8 Parallel-branches dispatch-span mapping

A parallel-branches node renders a three-level Observation subtree, mirroring the OTel synthesis
(§4.3 / §6): the parallel-branches NODE's Span observation, a synthesized **per-branch dispatch Span
observation** for each branch (one per `branch_name`), and the branch's inner-node observations
beneath the dispatch Span. The Langfuse observer synthesizes the per-branch dispatch Span as the OTel
observer synthesizes its OTel counterpart — lazily, on the **first event that needs it** per §6's
synthesis trigger, whose membership §6 defines and this section does not restate,
closed children-before-parents on the parallel-branches NODE's completion; the contract is the
emitted Observation tree, not the driver mechanism (per §6's framing). The synthesized Span's
`observation.name` is the `branch_name` (resolving §5.7's forward-reference to "the Langfuse mapping's
per-branch Span observation naming"). Its parent is the parallel-branches node Span observation,
resolved lineage-aware per §4.3 / §6 (so concurrent parallel-branches nested in an outer fan-out
instance do not collide). The §5.7 attributes map per §8.4.2: `parallel_branches_branch_count` /
`parallel_branches_error_policy` on the parallel-branches node Span observation;
`parallel_branches_parent_node_name` and `branch_name` on each per-branch dispatch Span observation.
On the dispatch Span, `branch_name` therefore surfaces both as `observation.name` (§8.3) and as
`observation.metadata.branch_name` (§8.4.2) — the Langfuse mirror of its OTel dual role (the span
name and `openarmature.node.branch_name`); it also propagates onto every observation inside the
branch (the inner-node Span observations and their Generations) per §5.7, so a
`metadata.branch_name` query returns the whole branch subtree.

Two §5.7 branch forms carry over to the Langfuse synthesis: an inline-callable (`call`) branch
(pipeline-utilities §11.1.1) renders a per-branch dispatch Span observation with no inner-node
observations beneath it — the branch is the single emitting unit, so the Span is synthesized on the
branch's own observation rather than a distinct inner one — and a `when`-skipped branch (§11.10)
produces no observation.

### 8.5 Correlation ID realization

The cross-backend correlation ID (§3) surfaces in Langfuse at two levels:

- **Trace-level metadata.** Each Trace's `metadata.correlation_id` MUST carry the invocation's
  correlation ID. Users querying Langfuse for traces matching a correlation ID found in their
  OTel logs filter here.
- **Observation-level metadata.** Each Observation (Span, Generation) MUST also carry
  `metadata.correlation_id`. Observations from detached subgraphs and detached fan-outs (per
  §4.4) live in separate Traces but share the same correlation ID with the parent invocation;
  observation-level metadata lets users filter across all of them in one query without first
  finding the related Traces.

Detached trace mode (§4.4) applies to the Langfuse mapping the same as to the OTel mapping. A
detached subgraph or fan-out produces a separate Langfuse Trace (new `trace.id`); the parent's
dispatch observation carries a Langfuse-native cross-trace reference in its metadata
(`metadata.detached_child_trace_ids` — string array, one entry per detached child). The
correlation_id is invocation-scoped per §3, so all detached Traces and the parent Trace share
the same `metadata.correlation_id`.

### 8.6 Trace name

The Langfuse Trace MUST carry a `trace.name` field. This is the human-readable identifier the
Langfuse UI surfaces in trace lists and search results; meaningful trace names are how users find
their work in the UI.

The trace-name source is one of:

1. **Caller-supplied invocation label.** Implementations MUST support a per-invocation
   caller-supplied label that maps to `trace.name`. The mechanism (keyword argument to
   `invoke()`, field on the invocation config record, equivalent per-language convention) is
   implementation-defined; the behavioral contract is that the caller has a way to set it.
2. **Entry-node name fallback (RECOMMENDED default).** When the caller supplies no invocation
   label, implementations SHOULD default `trace.name` to the graph's entry-node name (already
   exposed via `openarmature.graph.entry_node`). Falling back to entry-node name gives Langfuse
   traces a meaningful default label without requiring callers to thread an extra argument
   through every `invoke()` call.

Implementations MAY support additional sources (e.g., a registered trace-name resolver function
on the observer) at their discretion; the behavioral contract above is the minimum.

### 8.7 Generation rendering

Generation observations render the LLM call's input/output content when the Langfuse observer's
`disable_provider_payload` flag is `false`. The flag governs Langfuse-side emission only; it is
independent of the OTel observer's flag per §8.9. Both observers consume the same source data
(per §5.5's definition of LLM-payload content) from the §6 LLM provider event, and each makes
its own emission decision.

The Langfuse observer MUST support its own `disable_provider_payload` flag independent of the OTel
observer's setting (per §8.9). When the flag is `false`, the observer:

- Parses the §5.5.1 `openarmature.llm.input.messages` JSON string back to the native message-list
  structure (per llm-provider §3 message shape) and sets `generation.input` to the parsed
  structure.
- Sets `generation.output` from `openarmature.llm.output.content` verbatim.
- Sets `generation.metadata.request_extras` from `openarmature.llm.request.extras` (parsed back
  from JSON).
- On a **failed** Generation, sets `generation.metadata.error_message` from the `LlmFailedEvent`'s
  exception text (§5.5.7, §8.4.3). Proposal 0118 brought this harvested text under the same flag.

When the flag is `true` (default), `generation.input`, `generation.output`,
`generation.metadata.request_extras`, and a failed Generation's `generation.metadata.error_message`
MUST NOT be set on the Generation observation. Other fields (model, modelParameters, usageDetails,
metadata.system, metadata.response_model, metadata.response_id, metadata.cache_breakpoints,
metadata.call_attempts, prompt linkage) continue to emit per
§8.4.3 and §8.4.4 regardless of the payload flag, as does a failed Generation's
`metadata.error_type` and its error category / `statusMessage`, which are classifications rather than
harvested text (§5.5.4, §8.4.2).

**Truncation contract.** The §5.5.5 per-value byte cap applies to the OA-attribute source
values; when the source attribute is truncated, the Langfuse observer receives the
already-truncated string (the OTel and Langfuse observers MAY share the same truncation
implementation upstream). In this **inheritance** arm the value is governed by the cap of the
observer that produced the source attribute, and the Langfuse observer does **not** re-apply its
own cap to it. That is deliberate, and it is why the direct-application arm below sources the cap
differently: an inherited value has already been truncated once, and re-truncating it against a
second cap would move the marker and misreport `M`. A value with no such source has been truncated
by nobody, so the observer that writes it applies its own. The Langfuse observer:

- Sets `generation.input` / `generation.output` / `generation.metadata.request_extras` to the
  truncated value as-is when the source string ends with the §5.5.5 truncation marker
  (`…[truncated, M bytes total]`). For `generation.input` and `generation.metadata.request_extras`
  (which are intended to be structured objects in Langfuse, not strings), the truncated form is
  not parseable JSON — the observer MUST set those fields to the raw truncated string in that
  case, preserving the marker; the Langfuse UI surfaces this as a string rather than a structured
  view. This matches the §5.5.5 design intent: the unparseable JSON IS the truncation signal.

The paragraph above covers **inheritance** from an already-truncated attribute source. A failed
observation's `metadata.error_message` has no such source: nothing writes it to a span attribute, so the
Langfuse observer applies the cap **directly** when it writes the field, on a failed Generation and on its
Embedding, Tool and Retriever counterparts (§8.4.5 to §8.4.7). The **Langfuse observer's own** configured
cap governs, since §5.5.5 makes the cap per-observer and §8.9 makes the two observers independent; an
observer **MUST NOT** take the OTel observer's cap for this value. `error_message` is not JSON-encoded, so
per §5.5.5 the marker is appended to the plain string and the unparseable-JSON signal does not apply.

**Inline-image redaction.** The §5.5.5 inline-image redaction rule applies identically — inline
image bytes never reach Langfuse, only the placeholder `{type: "image", source: {type:
"inline_redacted", byte_count: N}, media_type, detail?}` record does. This is a hard rule,
ungated by `disable_provider_payload`.

### 8.8 Prompt linkage

Per §8.4.4. The two cases (prompt source exposes a Langfuse Prompt reference vs. does not)
determine whether a Prompt-entity link is established in addition to metadata. The metadata shape
is normative for cross-implementation parity; the link establishment is conditional on the
source's capability, not on any specific backend identity.

The propagation mechanism — how `openarmature.prompt.*` attributes reach the LLM provider span
at emission time — is the prompt-management capability's concern (§11 of prompt-management; the
mechanism is implementation-defined). This mapping consumes the attributes once they're on the
span.

### 8.9 Composition with OTel

The Langfuse observer and the OTel observer are independent §6 event consumers. A graph MAY have
both attached; both MAY emit during the same invocation.

Each observer's behavior is governed by its own configuration:

- **`disable_llm_spans`** — each observer supports the flag independently. Setting
  `disable_llm_spans: true` on one observer does NOT suppress emission on the other. Use case: a
  user has external auto-instrumentation writing OTel spans for LLM calls and also wants the
  Langfuse observer to emit Generations natively; they set `disable_llm_spans: true` on the OTel
  observer (so OA doesn't duplicate the external library's spans) and leave it `false` on the
  Langfuse observer (so Generations still emit to Langfuse).

- **`disable_provider_payload`** — each observer supports the flag independently. A user MAY emit full
  payload to Langfuse (their canonical generation-rendering tool) while keeping OTel-side payload
  off (cost / size reasons). Defaults: `true` for OTel per §5.5.4, `true` for Langfuse for
  symmetric privacy posture. (Renamed from `disable_llm_payload` by proposal 0059; covers any
  provider call's payload including embedding.)

- **`disable_genai_semconv`** — only meaningful to the OTel observer per §5.5.4. The Langfuse
  observer does not emit GenAI semconv attributes (it uses Langfuse-native fields); the flag is
  ignored by the Langfuse observer.

The cross-backend correlation ID (§3) is the join key. A user filtering by `correlation_id` in
Langfuse can find the same `correlation_id` in their OTel logs (HyperDX, Datadog) and pivot
between the two views of one invocation.

**Unified Langfuse configuration.** Implementations SHOULD allow a single Langfuse client
configuration (host, public key, secret key, or equivalent) to be shared across any
Langfuse-consuming surfaces the implementation exposes — the Langfuse observer, a Langfuse-aware
PromptBackend, and any future Langfuse-aware capability the implementation adds. The API shape
is implementation-defined; the behavioral contract is that the user configures Langfuse
credentials once and all Langfuse-consuming surfaces use them.

**Client ownership.** An implementation exposes the Langfuse client through this observer in two forms, and
**MUST** support both:

- **(a) Caller-constructed client.** The caller builds and configures the Langfuse client (its credentials,
  and any client-level configuration the SDK exposes — including the `TracerProvider` it binds to) and
  supplies it to the implementation. The implementation does not own the client's construction.
- **(b) Credentials.** The caller supplies Langfuse credentials (host, public/secret key, or equivalent)
  and the implementation constructs and owns the client.

The API shape of each form is idiomatic per language, but **both capability modes MUST be offered** so that
implementations do not diverge on which is available. Mode (a) preserves caller control (a custom processor
pipeline, a client shared across the application, composition with an existing Langfuse setup); mode (b)
lets the implementation apply a safe provider default where it owns construction (§6). The existing contract
— a single Langfuse configuration shared across all Langfuse-consuming surfaces — applies to both modes; the
mechanism by which the shared configuration reaches those surfaces is implementation-defined, as today.

A Langfuse client's tracer-provider isolation is governed by §6 (per the ownership mode):
composing the Langfuse observer with an OTel observer on a shared global provider duplicates Langfuse
observations onto the OTel exporters.

### 8.10 Out of scope

Not covered by this section; deferred to follow-on proposals:

- **Langfuse Scoring.** Quality scoring of Generations / Traces is a separate surface that the
  OA spec does not currently address. A future `openarmature.score.*` attribute family and
  corresponding Langfuse `score` API call would land via a separate proposal.
- **Langfuse Cost / Custom token pricing.** Cost computation belongs to the Langfuse-side or to
  a future OA cost-tracking capability; this mapping uses Langfuse's `usageDetails` map, with the key
  names its built-in price definitions carry.
- **LangfusePromptBackend caching policy.** Backend-side caching is permitted by
  prompt-management §5 and is implementation-defined; this mapping does not constrain it.

## 9. Queryable observer pattern

The `Observer` protocol (per graph-engine §6) is intentionally minimal — a single async callable
receiving node events from the strictly-serial delivery queue. **Concrete observer types MAY
expose additional read methods** on the instance attached to the graph; pipeline nodes MAY hold
a reference to the observer they attached and consume those methods at runtime.

This section describes the pattern's normative constraints. It does NOT add new abstract surface
to the `Observer` protocol itself — the protocol's single async-callable shape is unchanged. The
pattern is a convention for how concrete observer implementations expose read-augmenting state
to the pipeline.

### 9.1 Read-method contract

Read methods on a queryable observer MUST be:

- **Query-only.** No graph state mutation (the pipeline state is managed exclusively by the
  graph engine; observers MUST NOT modify it).
- **No routing side effects.** The observer's read MUST NOT influence edge resolution,
  conditional branching, or node dispatch.
- **No observer-side emission.** Read methods MUST NOT emit events to other observers, directly
  or indirectly. The observer's role in the event stream is event consumption (via the
  `Observer.__call__` surface); cross-observer notification would create ordering dependencies
  the spec does not establish.
- **Non-blocking from the event-loop perspective.** Read methods SHOULD be local-state accesses
  (synchronous reads against in-memory data the observer accumulated). If a method must perform
  I/O (e.g., a cached remote lookup), it SHOULD use the event loop's non-blocking primitives and
  document the latency expectations so callers can decide whether to call from within a node
  handler. The spec does not forbid I/O outright — implementations that expose I/O-backed reads
  accept responsibility for the latency envelope.

Queryable observers are a **read-augmenting** convenience for patterns where pipeline
computation depends on cross-cutting data derived from event emissions (per-node usage
summaries, per-node latency rollups, per-node error counts). They are NOT a replacement for
State — see *Three-channel data-access guidance* (§9.3 below).

### 9.2 Async-safety contract

Read methods on a queryable observer MAY race with concurrent event emission to the same
observer. Implementations MUST ensure the observer's internal state is **read-consistent** — a
read MUST NOT return a torn or partially-mutated view (no half-updated dictionaries, no
inconsistent counter pairs) — but they MUST NOT guarantee that a read sees all events emitted up
to a particular point in wall-clock time.

A consumer that needs **post-completion stability** (e.g., a final-summary node that wants to
read after every event for the invocation has been delivered) MUST gate the read on observing
the invocation's completion signal (the strictly-serial observer delivery queue per graph-engine
§6 guarantees prior events are delivered before the invocation's terminal event reaches the
observer). Implementations MAY offer stricter guarantees as concrete-observer features (e.g., a
`get_stable_total()` accessor that blocks until completion); the spec defines the floor.

### 9.3 Three-channel data-access guidance

Pipelines have three distinct read surfaces for data accumulated across an invocation. Use the
right one for the use case:

| Channel | Shape | Use when |
|---|---|---|
| **State** (graph-engine §2) | Typed schema with declared reducers; participates in graph routing; survives checkpoint / resume; canonical mutable data plane | Pipeline computation data; data the next node's behavior depends on; data that needs to round-trip through reducers; data that needs to survive a crash |
| **Invocation metadata** (§3.4) | Untyped per-invocation key/value channel; cross-cutting attribution; per-async-context scoped (read via `get_invocation_metadata()`) | Span / trace attributes; user / request IDs; audit context; values that don't belong in the typed schema; cross-cutting attribution consumed by one end-of-invocation node |
| **Queryable observer accumulator** (this section) | Derived summary state on a concrete observer instance; queried via read methods at runtime | Per-node summaries derived from event emissions (usage tokens per node, latency per node, retry count per node); when adding the summary as a State field would force reducer-shape pollution |

**Default: prefer State.** State is the canonical mutable data channel for pipeline computation.
Invocation metadata and queryable observer accumulators are narrow carve-outs.

**Invocation metadata** is the right answer when:

- The data is cross-cutting attribution (user, request, audit context), AND
- Adding the data as a State field would be schema pollution, AND
- The data doesn't need reducer semantics, AND
- The data doesn't survive across invocations.

**Queryable observer accumulator** is the right answer when:

- The data is a derived summary (counts, sums, ratios) over event emissions, not raw input, AND
- Adding the summary as a State field would force schema pollution (incompatible reducer
  shapes, fan-out vs non-fan-out asymmetry, etc.), AND
- The consuming node is downstream of the event emissions it needs to read.

The three channels are independent — a real pipeline may use all three. A "persist" node at the
end of an invocation might read its canonical computation results from State, its user
attribution from invocation metadata, and its per-LLM-call token rollup from a queryable
accumulator. The shapes are different; the data lifetimes are different; the spec carves out
each lane explicitly to keep them from blurring.

### 9.4 Lifecycle

This subsection's rules apply only to queryable observers that accumulate per-invocation state
(e.g., per-node-summary accumulators). Observers that expose query methods over non-accumulated
data (e.g., a pass-through inspector that returns the latest event seen) are not subject to the
lifecycle rules below.

Accumulating queryable observers MUST NOT auto-drop accumulated state on the invocation's
completion signal — an end-of-invocation reader (typically a "persist" or "summary" node running
as the final invocation step) legitimately needs to read the bucket BEFORE the invocation
completes; auto-drop on the completion signal would race against the read.

Concrete accumulating observers MUST provide an **explicit drop / cleanup mechanism** — a method
that releases the accumulated state for a given invocation (e.g., `drop(invocation_id)` in
Python; per-language idiomatic equivalents). The consuming node calls drop after reading.
Implementations SHOULD document the cleanup discipline in the observer's API documentation.

Long-lived accumulators (an observer that survives across many invocations) accumulate buckets
per `invocation_id` until explicitly dropped — this is a feature (session-scoped accumulators
surviving across resumes) and a cost (memory pressure if drops are missed). The spec does NOT
mandate a maximum retention policy; concrete accumulating observers MAY offer ergonomic safety
features (e.g., LRU eviction, TTL-based cleanup) on top of the spec contract.

## 10. Determinism

OTel span content is a function of (a) the §6 observer event stream and (b) implementation-specific
data (timestamps, span IDs, trace IDs). The graph-engine §5 determinism guarantee covers the §6
event stream — for the same input, the same events fire in the same order with the same payloads.
The implementation-specific data (IDs, timestamps) is inherently nondeterministic and is therefore
NOT covered by determinism guarantees.

Langfuse observation content (per §8) is similarly a function of (a) the §6 observer event stream
and (b) implementation-specific data (timestamps, observation IDs, trace IDs); the same determinism
boundary applies — the deterministic portion of observation content is covered, the
implementation-specific data is not.

The conformance suite asserts determinism over the *deterministic* portion of span / observation
content: hierarchy, names, attributes / metadata (excluding timing-derived ones), and status. It
does NOT assert exact timestamps or IDs.

## 11. Metrics

Observability so far has been span-based (§4–§6) and log-correlated (§7). This section adds the
OpenTelemetry **metrics** signal: aggregatable histograms over provider calls, complementing the
per-call spans. Metric observations are a projection of the same §6 observer event stream — the typed
LLM completion event (§5.5.7), typed embedding event (§5.5.9), and typed rerank event (§5.5.14) for
successful calls, and the typed `LlmFailedEvent` / `EmbeddingFailedEvent` / `RerankFailedEvent`
(graph-engine §6, per proposals 0058 / 0059 / 0060) for failed calls (the source of a failed call's
duration sample and its `error.type` dimension, §11.3, apart from a failure raised after the call's last
dispatched attempt, which records no duration sample, §11.2). An LLM attempt whose outcome the terminal
typed event does not report has no typed event of its own (graph-engine §6). That is an attempt that
call-level retry catches, and the last dispatched attempt of a call that failed after it. Its duration
sample, its `error.type` and any token-usage samples come from the implementation's record of that attempt,
the same data its §5.5 span carries. Metrics introduce no other data source.

### 11.1 Emission and the Meter

Metrics are **opt-in**. Implementations MUST provide an observer-level boolean flag `enable_metrics`
(default `false`); specific ergonomics (constructor argument, builder method, etc.) are
implementation-defined, but the flag name is normative for cross-implementation consistency. When
`enable_metrics` is `false`, no metric instrument is created and no measurement is recorded.

When `enable_metrics` is `true`, the implementation obtains a `Meter` from the configured OTel
`MeterProvider` — parallel to how the span-emitting observer obtains a `Tracer` from the
`TracerProvider`. When no `MeterProvider` is configured, recording MUST be a silent no-op (the OTel
global / no-op meter); it MUST NOT raise.

Metric emission is **independent of span emission**. The `disable_llm_spans` /
`disable_provider_payload` / `disable_genai_semconv` flags (§5.5.4) govern spans only; metrics MAY be
enabled with spans disabled, and vice versa. (Both draw from the §6 event stream and, for an attempt
call-level retry catches, the implementation's record of that attempt, and neither depends on span
emission.) The implementation MAY package metric emission in the same observer that
emits spans or in a dedicated metrics observer; the behavioral contract below is on which measurements
are recorded, not on observer packaging.

### 11.2 Instruments

The upstream OTel GenAI metric instruments are at **Development** status (per `docs/compatibility.md`;
re-verified at acceptance). Their instrument names are not among the recognized **core** `gen_ai.*`
names the §5.5 *GenAI semconv attribute adoption* carve-out adopts directly, so OA emits the
OA-namespaced instruments below — mirroring the upstream instrument type, unit, and explicit bucket
advisory so a future cutover to the `gen_ai.client.*` names is mechanical (strip the `openarmature.`
prefix). Recording cadence under call-level retry is covered in *Call-level retry* below.

- **`openarmature.gen_ai.client.token.usage`** — **Histogram**, unit `{token}`. Mirrors upstream
  `gen_ai.client.token.usage`. SHOULD be configured with explicit bucket boundaries
  `[1, 4, 16, 64, 256, 1024, 4096, 16384, 65536, 262144, 1048576, 4194304, 16777216, 67108864]`. For
  an LLM completion, the implementation records **two** observations: the input-token count with
  dimension `openarmature.gen_ai.token.type` = `"input"`, and the output-token count with `"output"`,
  sourced from the response usage record (§5.5.3 `gen_ai.usage.input_tokens` /
  `gen_ai.usage.output_tokens`). For an embedding call, it records **one** observation — the
  input-token count with `"input"` (embeddings have no output tokens, per retrieval-provider §2). For a
  rerank call, it records the input-token count with `"input"` only when the rerank usage reports
  `input_tokens` (rerank has no output tokens; `search_units` is a billing unit, not a token, and is
  not recorded as a token-usage measurement). Each observation is recorded **only when its counter is reported**: when a call's usage record is absent
  (the provider returned no usage), or a counter is not reported (malformed per llm-provider §7, or
  individually null), no observation is recorded for that token type — the LLM branch is per-counter, as
  the rerank branch above already is.

- **`openarmature.gen_ai.client.operation.duration`** — **Histogram**, unit `s`. Mirrors upstream
  `gen_ai.client.operation.duration`. SHOULD be configured with explicit bucket boundaries
  `[0.01, 0.02, 0.04, 0.08, 0.16, 0.32, 0.64, 1.28, 2.56, 5.12, 10.24, 20.48, 40.96, 81.92]`. Records
  the wall-clock duration of the provider call — the same interval the §4.1 provider span covers —
  **including** attempts that ended in error (carrying the `error.type` dimension; see §11.3).

**Call-level retry.** Under call-level retry (llm-provider §7.1, surfaced as N attempt spans per §5.5),
the duration histogram records **once per attempt** — each attempt is a real latency sample, and a
failed attempt carries `error.type` (§11.3) — matching the per-attempt span model. The token-usage
histogram records **only for an attempt that returned a usage record** — failed attempts that received
no response contribute nothing, **but a `structured_output_invalid` failure carries a usage record (on
the call's `LlmFailedEvent.usage` when that event reports the attempt, per §5.5.7, and otherwise in the
implementation's record of the attempt) and records token usage like a completion**
(the response was received; tokens were consumed; the duration histogram and its `error.type` dimension
per §11.3 are unchanged). The attempt index is deliberately NOT a dimension (it would create
unbounded cardinality); attempts are disambiguated on the spans, not the metrics. A failure raised after
the last dispatched attempt and before another request, such as an empty re-ask pair or an exception from
the `reask` builder or the `accept` hook (llm-provider §7.1), sent no request of its own, so it records no
duration sample, though the call's `LlmFailedEvent` reports it. The attempts before it record theirs as
above.

**Token-budget instruments (proposal 0083; opt-in via the same `enable_metrics` flag).** Recorded from a
terminal typed event carrying both `usage` and a non-null `token_budget` — every §5.5.7
`LlmCompletionEvent`, and a `structured_output_invalid` `LlmFailedEvent` (per §5.5.7 / proposal 0082) —
keeping coverage aligned with the `token.usage` instrument above:

- **`openarmature.gen_ai.client.token_budget.exceeded`** — **Counter**, unit `{call}`. Incremented by 1
  for each declared bound the call's usage exceeded (a call over both input and total budgets increments
  twice, once per `kind`). Carries the §11.3 dimensions plus **`openarmature.gen_ai.token_budget.kind`** =
  `"input"` / `"total"`. The clean signal for alerting / over-budget rate without histogram-bucket math.
- **`openarmature.gen_ai.client.token_budget.utilization`** — **Histogram**, unit `1` (dimensionless
  ratio). Records `actual / budget` per declared bound — `prompt_tokens / input_max_tokens` (`kind`
  `"input"`), `total_tokens / total_max_tokens` (`kind` `"total"`) — on **every** call with that bound
  declared, exceeded or not, so the distribution shows how close prompts run to budget (`> 1.0` is over
  budget) — **provided the bound's actual counter is reported**. A bound whose counter is not reported
  (malformed per llm-provider §7, or a derived total with an unreported addend) is **not evaluated**: no
  observation, and `token_budget.exceeded` is not incremented for it (a comparison or ratio against a null
  is undefined, not `false` / `0`); the §5.5.15 span signal follows the same rule. SHOULD use explicit bucket boundaries `[0.1, 0.25, 0.5, 0.75, 0.9, 1.0, 1.1, 1.25, 1.5, 2.0, 4.0]`.
  Recording on every budgeted call is observation volume, not cardinality (the dimensions are bounded; the
  histogram aggregates), and the sub-`1.0` distribution is the instrument's point.

The exceeded counter is derivable from the histogram's `> 1.0` buckets, but the two serve different needs
(distribution vs. a monotonic over-budget count split by `kind`); both are recorded. These two are
LLM-only (`operation` is always `"chat"`); the namespace + `operation` dimension leave room for
embedding / rerank budgets later.

The `token.usage` and `operation.duration` instruments use an `openarmature.gen_ai.*` namespace (not
`openarmature.llm.*`) because they are operation-generic — one instrument per signal, dimensioned by
operation, covering LLM completions, embedding calls, and rerank calls. (The two token-budget instruments
above share that namespace but are LLM-only today — `operation` is always `"chat"` — leaving room for
embedding / rerank budgets later.) This mirrors the upstream single-instrument model and differs
deliberately from the LLM-specific `openarmature.llm.*` attribute names of §5.5.3.1, which sit on the LLM
span.

### 11.3 Dimensions

Measurements carry the following dimensions, reusing the keys the provider (§5.5.3), embedding
(§5.5.8), and rerank (§5.5.13) spans already emit, under the same adoption split the §5.5 *GenAI semconv attribute adoption*
carve-out applies to those span attributes. Implementations MUST keep dimensions low-cardinality (no
free-form per-request values).

| Dimension key | On | Source | Notes |
|---|---|---|---|
| `openarmature.gen_ai.operation` | both | the operation kind | `"chat"` for LLM completion, `"embeddings"` for embedding, `"rerank"` for rerank. Mirrors the **peripheral** Development `gen_ai.operation.name` (mirrored to `openarmature.*` per the §5.5 carve-out / §5.5.8). |
| `gen_ai.request.model` | both | §5.5.3 / §5.5.8 request model | Adopted directly as a **recognized-core** de-facto-standard name (§5.5 carve-out) — the model key the LLM (§5.5.3), embedding (§5.5.8), and rerank (§5.5.13) spans already emit. Cardinality is bounded by the set of models in use. |
| `gen_ai.system` | both | §5.5.3 / §5.5.8 system identifier | Adopted directly as a recognized-core name and **retained** per the *post-adoption retention* rule (upstream removed it in favor of `gen_ai.provider.name`; §5.5.3). The provider identifier all three spans already emit. |
| `openarmature.gen_ai.token.type` | token.usage only | `"input"` / `"output"` | Mirrors the **peripheral** Development `gen_ai.token.type`. |
| `error.type` | duration only, when the attempt errored | the llm-provider §7 error category (per retrieval-provider §7 for embedding and rerank), carried as `error_category` on the graph-engine §6 typed `LlmFailedEvent` / `EmbeddingFailedEvent` / `RerankFailedEvent` when that event reports the attempt, or otherwise, for an LLM attempt under call-level retry, the category the implementation's record gives that attempt | **Stable** core semantic-conventions attribute (not GenAI-scoped), used directly. Absent on an attempt with no failure of its own, such as one that succeeded or one whose valid content the `accept` hook raised on (llm-provider §7.1). |
| `openarmature.gen_ai.token_budget.kind` | the token-budget instruments only | `"input"` / `"total"` | The budgeted bound a `token_budget.exceeded` / `.utilization` observation pertains to (proposal 0083). Low-cardinality (two values). |

The two `openarmature.*`-mirrored dimensions track the peripheral Development `gen_ai.operation.name` /
`gen_ai.token.type` attributes; a follow-on adopts the `gen_ai.*` names if they reach Stable or become
demonstrably ubiquitous (the §5.5.3.1 / 0047 mirror pattern, tracked in `docs/compatibility.md`). The
Stable upstream `server.address` / `server.port` dimensions (the provider endpoint) are out of scope
for v1 (endpoint cardinality).

### 11.4 Determinism

graph-engine §5 determinism covers the *structure* of the §6 event stream — which events fire, in what
order — but NOT the values a node's external call returns: a real provider's token counts and latencies
vary run to run (graph-engine §5 explicitly excludes node-implementation / external-I/O
nondeterminism). Per §10, the conformance suite asserts only the deterministic portion under its mocked
provider — that the expected observations are recorded with the expected dimensions (and, for the
suite's fixed-usage mock, token counts; and, per proposal 0083, the token-budget `utilization` ratio,
which the fixed mock usage + a fixture's declared budget make deterministic) — and does NOT assert
duration values, histogram bucket assignment, or timestamps.

### 11.5 Conformance support

Asserting metrics requires capturing recorded measurements in memory. Implementations MUST provide an
in-memory **metric-capture** harness primitive, sibling to the §6.3 OTel collector capture for spans and
exposed to the conformance adapter per conformance-adapter §6.9. It records each measurement individually, as
a recording hook sees it, so that an aggregating reader's merge of two identical recordings cannot hide a
repeat. Fixtures
assert the token-usage observations (value + dimensions) recorded for a completion, embedding, or
rerank call, and assert the duration instrument's presence + dimensions (not its value, per §11.4). Per
proposal 0083, fixtures also assert the token-budget instruments — the `token_budget.exceeded` counter
(dimensions + `kind`) and the `token_budget.utilization` histogram (its deterministic ratio value +
`kind`, per §11.4).

## 12. Out of scope

Not covered by this specification; deferred to follow-on proposals or sibling sections of this
spec:

- **Custom backends** — users may emit any custom backend by implementing observers and middleware
  that consume the §6 stream and the spec doesn't constrain those.
- **Sampling** — OTel sampling is configured at the SDK level, outside the framework's contract.
  Implementations MAY hint via `record_exception` and span priority but the contract here is on
  the structure of emitted spans, not on whether to emit them.
- **Graph-level metrics** — counters / histograms for node and invocation operations (as opposed to
  the provider-call metrics of §11). Deferred to a future proposal.
- **Streaming and server GenAI metrics** — the upstream `gen_ai.client.*` streaming histograms
  (time-to-first-chunk, time-per-output-chunk) and the `gen_ai.server.*` metrics. The streaming ones
  are deferred until LLM streaming (proposal 0062) lands a streaming provider contract; the server
  ones do not apply (OA is always the GenAI client).
- **Adopting the upstream `gen_ai.client.*` instrument names and the Development `gen_ai.*` dimension
  names** — deferred to a stable-cutover follow-on per the *Stable-only upstream adoption* policy.
- **Baggage and context propagation** — OTel baggage for request-ID-style propagation across
  service boundaries. Defer until a concrete cross-service use case surfaces.
- **Span links beyond detached-trace / suspend-resume** — OTel span links between traces are used
  where this spec specifies them: §4.4 detached-trace mode (the parent's dispatch span carries a
  `Link` to each detached child trace) and §4.3 suspend-resume (observers SHOULD link the resume
  invocation span to the suspended one). Span links for *other* patterns — e.g., batch operations
  that accumulate inputs from many traces (many-to-one fan-in) — are out of scope; defer until
  needed.

## History

- created by [proposal 0007](../../proposals/0007-observability-otel-span-mapping.md)
- §5.5 extended with LLM input/output payload attributes (default-off), `RuntimeConfig` request parameters under the OpenTelemetry GenAI semantic conventions, a minimum set of GenAI semconv response attributes, two new opt-out flags (`disable_llm_payload`, `disable_genai_semconv`), and a per-attribute truncation contract (64 KiB default cap, UTF-8-boundary-safe algorithm, 256-byte minimum, inline-image redaction) by [proposal 0024](../../proposals/0024-llm-span-payload-and-semconv.md)
- §8 added — Langfuse backend mapping (sibling to the OTel mapping in §3–§7); covers observation-type mapping (invocation → Trace, node/subgraph/fan-out → Span observation, LLM provider → Generation observation), attribute translation from `openarmature.*` and `gen_ai.*` to Langfuse native fields, correlation ID realization on Trace + Observation metadata, `langfuse.trace.name` source, prompt linkage to a Langfuse Prompt entity when the prompt's source exposes one (falling back to metadata-only otherwise), and composition rules with the OTel observer; renumbers existing §8 Determinism → §9 and §9 Out of scope → §10 by [proposal 0031](../../proposals/0031-observability-langfuse-mapping.md)
- §5.5.2 attribute list extended with three new GenAI semconv attributes (`gen_ai.request.frequency_penalty`, `gen_ai.request.presence_penalty`, `gen_ai.request.stop_sequences`) corresponding to the three new declared `RuntimeConfig` fields introduced by llm-provider [proposal 0032](../../proposals/0032-llm-provider-runtime-config-refinements.md). The §8.4.3 Langfuse-mapping reference to §5.5.2 expands by inclusion: the three new attributes flow into `generation.modelParameters.{frequency_penalty, presence_penalty, stop_sequences}` automatically, no §8 edit required.
- §3 extended with new §3.4 *Caller-supplied invocation metadata* subsection — sibling caller surface to `correlation_id` accepting an arbitrary key/value mapping at `invoke()` time, propagated via the language's context primitive, augmentable mid-invocation via a framework helper (each fan-out instance gets its own per-async-context copy so per-instance additions don't leak to siblings), invocation-scoped (flows through detached subgraphs and fan-outs); §5.6 cross-cutting attribute family extended with `openarmature.user.*` (appears on every span and OTel log record, using the in-scope metadata at span emission time); §7 log records extended to carry the same family; §8.4.1 and §8.4.2 Langfuse propagation extended with caller metadata merged into `trace.metadata` and every `observation.metadata` as top-level keys (with a Langfuse-Sessions distinction note clarifying that this is orthogonal to Sessions/`sessionId`, which remain deferred to proposal 0020); graph-engine §3 gains a clarifying paragraph noting `invoke()` accepts the metadata mapping by [proposal 0034](../../proposals/0034-caller-supplied-invocation-metadata.md)
- §5.6 cross-cutting attribute family extended with `openarmature.session_id` (appears on every span when the invocation is session-bound; same ambient-context propagation as `correlation_id`, absent otherwise); §7 log records extended to carry `openarmature.session_id` via the same OTel Logs Bridge mechanism; §7 detached-trace-mode paragraph extended to note `session_id` is invocation-scoped and unchanged across detached / parent traces by [proposal 0020](../../proposals/0020-sessions-capability.md)
- §3.4 reserved-key enumeration extended with `branch_name`, `detached`, `detached_from_invocation_id` (24-name set total) — closes a coverage gap in 0041's reservation against the §8.4 Langfuse top-level metadata keys; §8.4.1 gains a `trace.metadata.detached_from_invocation_id` row (detached child trace's inverse pointer to the parent invocation); §8.4.2 gains `observation.metadata.branch_name` (per-branch Span observation) and `observation.metadata.detached` (dispatching observation flag) rows by [proposal 0042](../../proposals/0042-observability-reserved-keys-extension.md)
- §8.2 Trace entity definition extends with `input` / `output` payload fields (documenting existing Langfuse Trace fields surfaced as headline columns); §8.4.1 gains `trace.input` and `trace.output` mapping rows + a *Trace input/output sourcing* paragraph defining the `disable_state_payload` Langfuse-observer privacy knob (symmetric to §5.5.4's `disable_llm_payload`, default ON), the three-lever source decision tree (caller hook → raw state when knob is off → privacy-safe minimal stub), a closed `{completed, failed}` status enum on the stub's `trace.output`, the caller-hook contract for optional domain-shaped summaries, and resume semantics (fresh Langfuse trace per resumed `invocation_id`, hooks re-fire on the resumed trace) by [proposal 0043](../../proposals/0043-observability-langfuse-trace-input-output.md)
- §4.3 *Parent-child rules* gained a parallel-branches dispatch span rule (inner-branch spans parent under a synthesized per-branch dispatch span); §6 *Driving span lifecycle* span-stack key widens to include `branch_name` and gains a *Parallel-branches dispatch span synthesis* sub-paragraph (cache + key by the parallel-branches NODE's full event-source identity + lazy per-branch dispatch span creation on first inner event); new §5.7 *Parallel-branches span attributes* added — `openarmature.node.branch_name` (new OTel attribute paralleling `openarmature.node.fan_out_index`), `openarmature.parallel_branches.parent_node_name` on dispatch spans, plus `openarmature.parallel_branches.branch_count` and `openarmature.parallel_branches.error_policy` on the parallel-branches node span by [proposal 0044](../../proposals/0044-parallel-branches-dispatch-span.md)
- §3.4 *Mid-invocation augmentation* ancestor/sibling boundary rewritten as a lineage-aware three-rule structure — *Augmenter's call-stack ancestor chain (MUST)* (each strict dispatch ancestor on the augmenter's specific call-stack path — outer fan-out instance, outer parallel-branches branch, outer serial-subgraph wrapper — gets the update), *Sibling boundary (MUST NOT)* (siblings at any depth do not), *Shared-parent boundary (MUST NOT)* (the fan-out node, parallel-branches node, invocation span — visible to multiple sibling instances — do not), plus a three-step boundary decision tree; §3.4 *Per-async-context scoping* gained a follow-up *Per-depth lineage tracking* paragraph requiring implementations to preserve the dispatch-context lineage as a list (one entry per dispatch depth) rather than a single scalar identifier, so the observer can locate ancestor open spans at augmentation time by [proposal 0045](../../proposals/0045-observability-nested-lineage-augmentation.md)
- §5.5.3 extended with a new §5.5.3.1 sub-subsection *OA-namespaced cache attributes (stable-only mirror)* defining two new attributes on the LLM provider span: `openarmature.llm.cache_read.input_tokens` (sourced from the §6 `Response.usage.cached_tokens` field, emitted when the field is populated) and optional `openarmature.llm.cache_creation.input_tokens` (sourced from `Response.usage.cache_creation_tokens`, populated primarily by providers with explicit cache-control surfaces); OA-namespace placement governed by the *Stable-only upstream adoption* policy because the upstream OTel attribute names `gen_ai.usage.cache_read.input_tokens` / `gen_ai.usage.cache_creation.input_tokens` are at Development status as of OTel semconv v1.41.1; emission honors the existing `disable_genai_semconv` opt-out (§5.5.4) by [proposal 0047](../../proposals/0047-implicit-prefix-cache-wire-stability.md)
- §3.4 *Caller-supplied invocation metadata* extended with a *Read access* paragraph block introducing the symmetric `openarmature.observability.get_invocation_metadata()` read primitive — returns an immutable mapping snapshot of the metadata visible in the current async context, scoped per-async-context per the existing copy-on-write rule (sibling-instance writes invisible after fan-out joins; outermost-serial reads see only the outermost view), per-attempt under retry middleware (prior failed attempt's writes do NOT carry over), silent no-op (empty mapping) outside an active invocation, no observer emission on read, immutable-mapping return type with typed wrappers deferred; new §9 *Queryable observer pattern* (renumbers existing §9 *Determinism* → §10 and §10 *Out of scope* → §11) defining a normative convention for concrete observers exposing read methods on the instance — §9.1 read-method contract (query-only, no routing side effects, no observer-side emission, non-blocking SHOULD), §9.2 async-safety contract (read-consistent floor; post-completion stability gates on the invocation's completion signal), §9.3 *Three-channel data-access guidance* table comparing State / invocation-metadata / queryable observer accumulator carve-outs (default: prefer State), §9.4 lifecycle (auto-drop on completion rejected; explicit `drop()` required for accumulating queryable observers; long-lived accumulator memory-pressure caveat) by [proposal 0048](../../proposals/0048-read-symmetric-invocation-metadata-queryable-observer.md)
- §5.5 gained a new §5.5.7 *Typed LLM completion event* sub-subsection framing the typed `LlmCompletionEvent` variant (defined on the graph-engine §6 observer event union) as the structured form of the §5.5 LLM provider span attribute surface — same identity / scoping / outcome data, in a structured form rather than as separate span attributes; observers MAY filter via type discrimination rather than via the impl-current sentinel-namespace string match; a SHOULD-emit-both transition lets implementations that historically emitted a sentinel-namespaced NodeEvent for LLM completions continue emitting it alongside the typed event for an implementation-defined transition window (the spec does not pin the legacy NodeEvent shape — the sentinel `"openarmature.llm.complete"` value remains the OTel span name per §5 but is impl-current as a NodeEvent's `node_name` value); backends SHOULD subscribe to one variant per LLM completion to avoid double-counting by [proposal 0049](../../proposals/0049-typed-llm-completion-event.md)
- §5.5 baseline LLM provider span attribute list extended with `openarmature.llm.attempt_index` (int; `0..N-1` for an N-attempt call-level retry per llm-provider §7.1; defaults to `0` when call-level retry is not configured, preserving the single-span case verbatim); §5.5 single-span framing paragraph amended from "MUST emit a span around each `complete()` call" to "one span per attempt under call-level retry; one span per `complete()` call when retry is absent (the default)" — N attempts emit N sibling spans parented under the calling node's span, disambiguated by the new attribute. The attribute is OA-namespace because no upstream OTel GenAI semconv stable equivalent exists; a follow-on proposal MAY mirror to `gen_ai.*` if upstream stabilizes such an attribute by [proposal 0050](../../proposals/0050-retry-and-degradation-primitives.md)
- §8.4.1 *Trace input/output sourcing* block gained an *Implementation surface caveat* paragraph noting that the vendor SDK method delivering the §8.4.1 contract's UI-visible projection (Langfuse SDK v4's `set_current_trace_io` / `Span.set_trace_io`, empirically verified 2026-05-31) is marked deprecated by the upstream vendor with stated removal in a future major version; the non-deprecated `propagate_attributes` does not currently project to the headline UI columns. The §8.4.1 normative contract (three-lever decision tree, hook signatures, status enum, resume semantics) is explicitly decoupled from any specific SDK-method binding and remains stable across SDK migrations. Cross-references `docs/compatibility.md` per the *External-dependency adoption* policy as the operational tracking record. No conformance fixture impact — the existing §8.4.1 fixture set remains valid unchanged by [proposal 0051](../../proposals/0051-langfuse-trace-io-deprecation-caveat.md)
- §5.1 invocation span attribute set gained two new implementation-emitted attributes — `openarmature.implementation.name` (string; canonical values `"openarmature-python"` / `"openarmature-typescript"` / `"openarmature-<language>"` matching the language's package-registry shape) and `openarmature.implementation.version` (string; sourced from the implementation library's package metadata in the language-idiomatic way — `openarmature.__version__` for Python, `package.json` `version` for TypeScript). Both attributes are reserved per §3.4 (the reserved-key set extends from 24 → 26 names) so a caller-supplied colliding key is rejected at the `invoke()` API boundary. New *Always-emit invariant* paragraph in §5.1 framing both new attributes plus the existing `spec_version` and `correlation_id` as runtime-identity constants that emit regardless of `disable_state_payload` / `disable_llm_payload` privacy knobs (privacy knobs gate runtime data, not runtime identity). §8.4.1 trace-level mapping table gained two new rows — `openarmature.implementation.name` → `trace.metadata.implementation_name` and `openarmature.implementation.version` → `trace.metadata.implementation_version` — sourced from the §5.1 attributes (parallel to the existing `spec_version` mapping row); the Langfuse rows inherit the always-emit invariant from the §5.1 attributes by [proposal 0052](../../proposals/0052-implementation-attribution-rows.md)
- §3.4 *Shared-parent boundary (MUST NOT)* paragraph rewritten from "all three are unconditional shared parents regardless of runtime cardinality" prose to a three-bullet structural classification — fan-out node always a shared parent, parallel-branches node always a shared parent, invocation span a shared parent **only when** at least one fan-out or parallel-branches dispatch is on the augmenter's call-stack path (predicate stated via the lineage chain having non-`null` `fan_out_index` or `branch_name` entries; pure-serial augmentations reach the invocation span via rule 2 of the boundary decision tree). The decision tree's rule 3 gains a short parenthetical pointing readers at the conditional invocation-span classification. Documentary tightening only — fixtures 034 (outermost-serial updates invocation span) and 039 (nested cases do not) already exercise the predicate-derived behavior; this proposal closes the spec-text-vs-fixture ambiguity that previously made the two fixtures' behavior unreconcilable from §3.4's text alone by [proposal 0053](../../proposals/0053-shared-parent-boundary-clarification.md)
- §4.2 *Status mapping* table extended with a new row for the `SUSPENDED` logical status (applied to both the suspending node's span and the invocation root span when a node calls `suspend()` per the suspension capability §3); new *Suspended status mapping* paragraph defining the OTel physical mapping (status `OK` plus an `openarmature.outcome = "suspended"` span attribute, since OTel's native status code field lacks a third state) with backend-mapping freedom for non-OTel backends. §4.3 *Parent-child rules* gained a *Suspended-resume invocation spans* paragraph defining the cross-invocation-span correlation invariant for suspension-resume (per suspension §7) — the resume invocation span carries the same `openarmature.invocation_id` as the suspended one; OTel observers SHOULD additionally link via span-link or parent-of mechanisms; explicitly distinguishes from checkpoint-resume per pipeline-utilities §10.4 (fresh `invocation_id`, correlated only via shared `correlation_id`). New §5.8 *Suspension span attributes* defining `openarmature.suspension.signal_id` (string; always present on a `suspended` node span; carries the descriptor's `signal_id` per suspension §4) and `openarmature.suspension.metadata.*` (flattened descriptor metadata fields, OTel-attribute-compatible scalars per §3.4 value-type contract) with composition rules for detached trace mode (§4.4) by [proposal 0021](../../proposals/0021-graph-suspension.md)
- §4 *Span hierarchy* gained a new §4.6 *Turn-level wrapper span (harness capability)* — the harness MAY open a turn-level wrapper span around `invoke()` when running inside a deployment runtime, with the invocation root span becoming its child. Wrapper is OPTIONAL (runtimes that already provide a transport-level parent span MAY skip it). Span name + attributes are harness-implementation-defined; turn-level attributes follow §5.6 (`openarmature.session_id` in sessioned mode) and §5.8 (suspension descriptor attributes on signal-resume turns). See the harness capability spec for the full contract by [proposal 0022](../../proposals/0022-harness-contract.md)
- §5.5.4 observer-level privacy flag renamed `disable_llm_payload` → `disable_provider_payload`; semantics broadened to cover payload from any provider call (LLM completion + embedding + rerank when it lands) rather than LLM-only, same default-conservative posture (default `true`); cross-references in §8 + graph-engine §6 updated. New §5.5.8 *Embedding provider attributes* sub-subsection covering OTel mapping for `EmbeddingProvider.embed()` calls: span name `openarmature.embedding.complete`, Stable GenAI semconv attribute subset (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.response.model`, `gen_ai.response.id`, `gen_ai.usage.input_tokens`), OA-namespace `openarmature.embedding.*` attributes (`input_count`, `dimensions`, payload-gated `input.strings` + `request.extras`); the upstream `gen_ai.operation.name` attribute deferred per the stable-only adoption policy (operation discrimination via span name + provider). New §5.5.9 *Typed embedding events* sub-subsection framing the `EmbeddingEvent` + `EmbeddingFailedEvent` typed-event surface as the structured form of the embedding-span attribute surface (paralleling §5.5.7 for LLM completion). New §8.4.5 *Embedding-specific mapping* sub-subsection covering Langfuse mapping: embedding calls render as a dedicated `Embedding` observation type (created via the SDK's `asType: "embedding"`), NOT `Generation` with operation metadata; both `input` strings and `output` vectors are payload-bearing and gated by `disable_provider_payload` under the vec2text-aware privacy posture by [proposal 0059](../../proposals/0059-retrieval-provider-embedding.md)
- §4.4 *Detached trace mode* updated so a detached OTel trace roots in its own `openarmature.invocation` span carrying the **same** `invocation_id` as the parent invocation (detached mode is an observer-side trace-rendering choice, not an engine-level sub-invocation, so the run identity is unchanged), with the detached unit's spans nested under it — replacing the prior "spans use the new `trace_id` as their root, not children of any invocation span" shape; §4.1 *Span timing* gained a detached-invocation-span window paragraph (the detached-unit window, not the outer `invoke()` window); §4.2 *Status mapping* gained a *Detached invocation span status* note (the detached unit's own outcome — a raising detached subgraph surfaces `ERROR` on both the parent dispatch span and the detached invocation span); §4.3 gained a *Detached-dispatch invocation spans* paragraph pinning the shared-`invocation_id` correlation (`trace_id` = per-backend rendering identity, `invocation_id` = shared engine-level run identity, distinct from checkpoint-resume's fresh `invocation_id`); §5.1 + §4.5 gained multiple-invocation-spans-per-run notes (the always-emit attribution invariant applies to each invocation span); §8.4.1 gained a detached-trace attribution-sourcing note (no normative Langfuse change). Reconciles the contradicting expected span trees in conformance fixtures `008-otel-detached-trace-mode` and `058-implementation-attribution-otel`; no graph-engine change by [proposal 0061](../../proposals/0061-detached-trace-invocation-span.md)
- §8.4.1 Trace-level mapping gained two rows — `openarmature.session_id` → `trace.sessionId` (groups every trace sharing a session id into one Langfuse Session) and a recognized `userId` caller-metadata key → `trace.userId` (Langfuse's Users dimension; additive — the key also remains at `trace.metadata.userId`; recognized, not reserved) — plus a *Session / user trace-field sourcing* paragraph (the MUST-set / unset rules, the OTel-has-no-trace-level-equivalent asymmetry, and multi-invocation / detached / suspend-resume grouping semantics). §8.1 and the §8.4 *Distinction from Langfuse Sessions / Users* note updated to record that Sessions / Users grouping is now realized; §8.10's *Langfuse Sessions* out-of-scope bullet removed (realized — the sessions capability, proposal 0020, is Accepted). New conformance fixture `084-langfuse-session-user-promotion`; no OTel-side change by [proposal 0064](../../proposals/0064-observability-langfuse-session-user-promotion.md)
- §5.5 gained a *GenAI semconv attribute adoption* framing note recording that the emitted `gen_ai.*` attributes are adopted under the new GenAI **de-facto-standard carve-out** (`GOVERNANCE.md` *External-dependency adoption*): recognized **core** names are emitted directly even though the upstream GenAI semantic conventions are wholly Development (they moved to the dedicated `semantic-conventions-genai` repo — 96 attributes Development, none Stable), while **peripheral** Development attributes are mirrored to `openarmature.*` (§5.5.3.1) until Stable or demonstrably ubiquitous — the deciding line being installed-base recognition, not the upstream maturity label. §5.5.3's `gen_ai.system` entry notes the attribute is **retained** per the new **post-adoption retention** rule even though upstream removed it in favor of `gen_ai.provider.name` (migration deferred); the §5.5.3.1 and §5.5.8 *until upstream Stable* wording is reconciled to *Stable or demonstrably ubiquitous*. Reframes adoption rationale only — no emitted attribute changes, existing `gen_ai.*` fixtures remain valid — and adds the de-facto-standard carve-out + retention rule to `GOVERNANCE.md`, correcting `docs/compatibility.md` accordingly by [proposal 0073](../../proposals/0073-genai-semconv-adoption-reconciliation.md)
- §5.7 *Parallel-branches span attributes* gained a note for proposal 0075's inline-callable branch form: a `call` branch (pipeline-utilities §11.1.1) renders a per-branch dispatch span under `openarmature.node.branch_name` (the branch is the single emitting unit, with no inner-node spans beneath it), and a `when`-skipped branch (§11.10) produces no span. No new attribute; reuses the §5.7 surface by [proposal 0075](../../proposals/0075-parallel-branches-lightweight-branches.md)
- §8.3 / §8.4.3 clarified the Langfuse mapping under **call-level retry**: §5.5's N per-attempt spans render as **one terminal Generation per `complete()` call** (the call's terminal outcome — the §5.5.7 completion on success, the terminal failure on exhaustion), not one Generation per attempt — the per-attempt surface is OTel-span-only (`openarmature.llm.attempt_index`); success → the terminal response Generation, retry exhaustion → the terminal failed Generation; distinct from node-level retry (pipeline-utilities §6.1), which renders one observation per attempt. The §8.3 "LLM provider span → Generation" row is qualified to match. Clarification of an already-implied consequence of the §5.5.7 terminal-event model; no behavior or fixture change — spec v0.66.1 (clarification PATCH, no proposal)
- §5.5 gained an output-side home for the model's tool calls (proposal 0076): §5.5.1 adds the **gated** payload attribute `openarmature.llm.output.tool_calls` serializing the output tool calls `[{id, name, arguments}]` — the output-side counterpart to the input tool-call serialization (§5.5.5), since `output.content` is text only and omitted for tool-call-only completions; §5.5.10 adds the **ungated** identity projections `openarmature.llm.output.tool_calls.count` / `.names` / `.ids` so *which* tools were requested (and how many, and their ids) stays visible under the default payload-off posture and queryable without parsing the serialized calls. OA-namespace with no `gen_ai.*` mirror (verified the GenAI registry carries output tool calls as `tool_call` parts inside structured `gen_ai.output.messages`, and `gen_ai.tool.*` is the `execute_tool`/execution surface), the `openarmature.llm.attempt_index` (0050) precedent. The §5.5.5 *Tool-call serialization* forecast is retired. New fixtures 085–087 by [proposal 0076](../../proposals/0076-tool-call-request-observability-llm-spans.md)
- §11 *Metrics* added — the OTel metrics signal complementing the §4–§6 spans and §7 logs: two opt-in OA-namespaced histogram instruments over provider calls, `openarmature.gen_ai.client.token.usage` (`{token}`) and `openarmature.gen_ai.client.operation.duration` (`s`), mirroring the Development-status upstream `gen_ai.client.*` instruments (per *Stable-only upstream adoption*; instrument-name cutover deferred), opt-in via an `enable_metrics` observer flag, recorded from the §5.5.7 / §5.5.9 typed completion events (and the typed `LlmFailedEvent` / `EmbeddingFailedEvent` for an errored attempt's duration + `error.type`), dimensioned per the §5.5 GenAI de-facto-standard carve-out (recognized-core `gen_ai.request.model` / `gen_ai.system` used directly — `gen_ai.system` retained; peripheral `gen_ai.operation.name` / `gen_ai.token.type` mirrored to `openarmature.gen_ai.*`; Stable `error.type` used directly), recorded per-attempt under call-level retry. Existing §11 *Out of scope* renumbered → §12, its *Metrics* bullet narrowed to graph-level metrics (+ streaming/server + instrument-cutover deferrals). New fixtures 088–091 by [proposal 0067](../../proposals/0067-observability-genai-metrics.md)
- §5.5 gained §5.5.11 *Tool-execution span* (the OTel tool span `openarmature.tool.call` for the graph-engine §6 tool-call instrumentation scope: OA-namespace `openarmature.tool.*` attributes mirroring the Development `gen_ai.tool.*` / `execute_tool` surface — assessed **peripheral** under the §5.5 GenAI de-facto-standard carve-out, mirrored until recognized-core / Stable — plus the Stable `error.type` on failure; distinct from §5.5.10's tool-call *request* projections) and §5.5.12 *Typed tool events* (the `ToolCallEvent` / `ToolCallFailedEvent` structured-form note, paralleling §5.5.7 / §5.5.9); §5.5.4 `disable_provider_payload` extended to gate the tool payload attributes (`openarmature.tool.call.arguments` / `.result`); §8.4.6 *Tool-execution mapping* (Langfuse dedicated `Tool` observation via `asType: "tool"`, payload-gated `input` / `output`, `ERROR` level on `ToolCallFailedEvent`). New fixtures 092–098 by [proposal 0063](../../proposals/0063-tool-execution-observability.md)
- §5.5 gained §5.5.13 *Rerank provider attributes* (the OTel rerank span `openarmature.rerank.complete` for `RerankProvider.rerank()`: the core GenAI semconv subset per the §5.5 de-facto-standard carve-out — with `gen_ai.usage.input_tokens` conditionally emitted since rerank providers vary on reporting it — plus OA-namespace `openarmature.rerank.*` attributes including the conditionally-emitted `search_units`; `gen_ai.operation.name` deferred, no upstream rerank coverage) and §5.5.14 *Typed rerank events* (the `RerankEvent` / `RerankFailedEvent` structured-form note, paralleling §5.5.9); §8.4.7 *Rerank-specific mapping* (Langfuse dedicated `Retriever` observation via `asType: "retriever"`, payload-gated `input` / `output`, the OA `usageDetails.searchUnits` convention). The §5.5.4 `disable_provider_payload` flag (proposal 0059) already gates the rerank payload attributes. §11 metrics: rerank joins the operation-generic GenAI instruments (the `openarmature.gen_ai.operation` value `rerank`; `RerankFailedEvent` as a duration / `error.type` source; token-usage records rerank `input_tokens` only — no output tokens, `search_units` is not a token), completing the rerank hook 0067 left in §11.2 / §11.3. New fixtures 099–109 by [proposal 0060](../../proposals/0060-retrieval-provider-rerank.md)
- §5.5.7 (OTel) and §8.4.3 (Langfuse) gained notes that the bundled observers do NOT render the graph-engine §6 `LlmTokenEvent` (streaming, proposal 0062): no per-token spans / observations; trace recording stays atomic at the terminal `LlmCompletionEvent` (the `openarmature.llm.complete` span and the Langfuse Generation collapse the streamed deltas back into one input / output payload). `LlmTokenEvent` (including its `delta_kind` content / reasoning split) is for custom forwarding observers (§9) by [proposal 0062](../../proposals/0062-llm-completion-streaming.md)
- §4.1 / §4.3 / §6 span keying and §5.5 provider-span parenting made lineage-chain-aware for nested fan-out (proposal 0084): the driving-span key and the §4.3 parent-child rules key by the §6 `fan_out_index_chain` / `branch_name_chain` rather than the innermost scalar, so concurrent nested fan-out instances' inner spans no longer collide and drop; §5.5 gained a *Lineage-resolved parent* clause (shared by the embedding §5.5.8 / tool §5.5.11 / rerank §5.5.13 spans) — a provider span exact-matches its lineage-disambiguated calling-node span, and falls back to the nearest enclosing wrapper (the correct inner instance via the chain) when that span is not open; §8.4.3 / §8.4.6 note the Langfuse observation parent follows the same resolution by [proposal 0084](../../proposals/0084-nested-fan-out-span-lineage.md)
- §8 *Langfuse mapping* brought to parallel-branches parity with the OTel side and the fan-out mapping (proposal 0088): new §8.4.8 *Parallel-branches dispatch-span mapping* (the Langfuse observer synthesizes the per-branch dispatch Span observation — the three-level tree mirroring the OTel §4.3 / §6 synthesis — with `observation.name` = `branch_name`, resolving §5.7's dangling forward-reference); §8.3 gains observation-type rows for the parallel-branches node span + per-branch dispatch span; §8.4.2 gains the `parallel_branches_branch_count` / `_error_policy` / `_parent_node_name` attribute rows (the §5.7 attributes, flattened like `fan_out_*`); §3.4's reserved caller-metadata-key set gains those three keys (26 → 29). New fixture `136`. Additive — brings the spec into line with already-conformant Langfuse behavior by [proposal 0088](../../proposals/0088-observability-langfuse-parallel-branches-parity.md)
- §8.4.5 / §8.4.7 output mappings (`embedding.output` / `retriever.output`) and the OTel §5.5.13 `openarmature.rerank.results` attribute re-sourced from the new graph-engine §6 `EmbeddingEvent.output_vectors` / `RerankEvent.output_results` (the observer's input is the typed event, not the response object) — making the existing fixtures `083` / `108` satisfiable; §8.4.5 / §8.4.7 gained *Failure observations* paragraphs (`ERROR`-level `Embedding` / `Retriever` observation on `EmbeddingFailedEvent` / `RerankFailedEvent`, mirroring §8.4.6 tool); §5.5.9 / §5.5.14 privacy-posture notes list the new fields; the §8.4.5 / §8.4.7 input rows re-sourced from the event. The `disable_llm_spans` scoping (§5.5.8 / §5.5.13) is unchanged by [proposal 0089](../../proposals/0089-embedding-rerank-typed-event-output.md)
- §5.5.8 (OTel embedding span) `gen_ai.usage.input_tokens` and §8.4.5 (Langfuse embedding observation) `embedding.usageDetails.input` made **conditionally emitted** — present only when the provider reports a usage record, omitted for no-usage providers (e.g. TEI `/embed`) — tracking retrieval-provider §4's now-nullable `EmbeddingResponse.usage`; §5.5.13's rerank `input_tokens` guard rephrased record-aware and its stale "the embedding span, where `input_tokens` is always present" parenthetical corrected (both spans now emit conditionally); §8.4.7 (Langfuse rerank) `retriever.usageDetails.input` likewise record-aware. No change to §11 metrics or graph-engine §6 (already null-usage-aware). New fixtures 139–143 (OTel + Langfuse embedding and rerank no-usage spans/observations; embedding no-usage metric exercising §11's zero-token-observation branch) by [proposal 0093](../../proposals/0093-nullable-provider-usage-records.md)
- LLM usage surfaces reconciled for a **not-reported counter** (llm-provider §7 *Malformed usage counter*): §5.5.3 `gen_ai.usage.input_tokens` moves from a per-*record* omit-guard to per-*field* (omit when the counter is null — record absent or the counter malformed/unreported), aligning it with the existing per-field `output_tokens` and `openarmature.llm.usage.*` guards; §11.2's token-usage histogram makes the LLM branch **per-counter** (a null counter records no observation for that token type, as the rerank branch already does); the §11.2 token-budget instruments and the §5.5.15 span signal **do not evaluate** a bound whose counter is not reported (no `utilization` observation, no `exceeded` increment — a comparison / ratio against a null is undefined, not `false` / `0`; the `total` bound follows §8.2's derived-total rule); and the §8.4.3 Langfuse `Generation` `usage` omits a counter that is not reported, as the `Embedding` / `Retriever` `usageDetails` already do. No attribute or observation is ever emitted from a null counter by [proposal 0101](../../proposals/0101-malformed-usage-counter-llm-observability.md)
- §8.9 *Composition with OTel* gained a **Client ownership** contract requiring implementations to support both a caller-constructed Langfuse client and constructing the client from caller-supplied credentials (closing a cross-implementation divergence the section previously left open); §6 *Driving span lifecycle* extended the TracerProvider-isolation subsection to openarmature's **Langfuse observations** with obligations that track which party controls the provider — where the implementation constructs the client it SHOULD isolate the client's provider by default and MUST isolate where a shared provider would defeat an OTel-side `disable_provider_payload` suppression; where the caller supplies the client the implementation MUST NOT mutate or misrepresent it, SHOULD document the remedy, and MAY warn best-effort (reading a supplied client's provider is not portably guaranteed); the §6 rationale list's `Langfuse v3` example updated to `Langfuse v4`. No new fixtures — the contract concerns observer construction and provider wiring, outside the graph-run fixture vocabulary by [proposal 0114](../../proposals/0114-langfuse-client-provider-isolation.md)
- §6 *Driving span lifecycle* replaced the mode-(b) Langfuse-isolation obligation with a **payload-leak invariant**: when the implementation constructs the client and the Langfuse observer emits payloads, openarmature **MUST** keep them off a provider shared with the application — isolate (SHOULD, the default), **raise** `langfuse_provider_isolation_unavailable` where it establishes the observations would reach a shared provider, or **suppress** its own Langfuse-side payload where it cannot establish the binding (best-effort detection, since reading the client's bound provider rests on non-portable SDK internals with no cross-language guarantee — the same fact that makes the mode-(a) warn a MAY), with a single explicit caller opt-out to accept a shared provider. The detection keys on the leak condition (a provider not among those openarmature established as isolated), not on identity with the provider supplied on a given call. Defines the `langfuse_provider_isolation_unavailable` error category, carves the *No hard failure* rule for the one detected-leak / not-opted-in case, and rewords the *isolation trade-off* paragraph. New fixture **158** gates the raise (on adapters declaring bound-provider detection) and the suppress floor (on adapters without it) and the opt-out path. Closes the Langfuse-SDK per-credential-singleton gap that could silently defeat 0114's mode-(b) isolation by [proposal 0116](../../proposals/0116-langfuse-isolation-fail-loud.md)
- §6 *Driving span lifecycle* broadened the mode-(b) payload-leak invariant (proposal 0116) from the provider-payload channel to **every channel openarmature emits harvested payload through** — adding the Trace-level **state payload** (`disable_state_payload` + the `trace_*_from_state` hooks, §8.4.1) and a failed Tool/Embedding/Retriever observation's **error message** (§8.4.5–§8.4.7, ungated by any privacy knob) — with an explicit **exemption** for the caller-attached identity/correlation dimensions (`correlation_id`, `session_id`, the promoted `userId`, trace name, caller metadata) as opaque cross-backend join keys the caller owns. The construction-time raise/suppress arms cover the provider + state channels (gated on a live payload channel); the error-message channel is handled per-emission (omit to a not-established-isolated provider, category only — a failed Tool observation has no error category, so nothing message-derived is surfaced). Reconciled the §6 section-level paragraphs (subsection lead-in, *No hard failure*, *isolation trade-off*), the §8.4 header and §8.4.1 / §8.4.2 / §8.4.5–§8.4.7 mappings (adding the §8.4.2 `error_type` / `error_message` row, in-cell-scoped to the three failed provider observations), and fixed the now-false "only metadata and span structure" clause. Fixture **158** gains six cases (state-raises, hook-raises, error-message-omitted, tool-failure-omitted, state-suppress, hook-suppress) by [proposal 0117](../../proposals/0117-payload-leak-invariant-channels.md)
- §5.5.4 *Opt-out flags* extended `disable_provider_payload` to gate a failed provider call's harvested exception **text** (the `error_message` field the Langfuse mapping writes to `observation.metadata`), so the default posture withholds it. `error_type` is deliberately **not** gated: it is a classification token, so suppressing it buys no privacy while removing the only failure discriminator on a Tool observation, which has no error category (conformance-adapter §6.4's payload-bearing classification is narrowed to match). §8.7 lists the message in both the flag-`false` emission set and the flag-`true` suppression set. Langfuse-side only, since the OTel surface defines no `error_message` attribute and its `record_exception` path is unaffected. §8.4.2 / §8.4.3 additionally added the failed **LLM Generation** to the mapped error-message surfaces, which proposal 0117 had excluded on the rationale that a Generation's error output is the payload-gated `generation.output`; that holds only for `structured_output_invalid`, while every other failure category carries no output, leaving the exception message (`LlmFailedEvent` §5.5.7) as its only harvested error content. §6 **retired 0117's per-emission error-message rule**, which the flag makes unreachable in every configuration, keeping the suppress-all arm's coverage of the error message and the Tool anti-smuggling MUST NOT, and reconciled the *No hard failure* and *isolation trade-off* paragraphs. New fixture **159** (`langfuse-llm-failure-error-message`, two cases) gates the flag on a normal provider: flag on withholds the message while `error_type` and the category are retained, flag off emits it. Five shipped fixtures that asserted the message present under the default posture were **reconciled in the same change** (137 / 138 assert it absent; 150 / 151 / 098's failure case move to the flag-off configuration their literal assertions require), since leaving them would have made the corpus unsatisfiable. **098** gained a default-posture case carrying the Tool anti-smuggling clause for every adapter, and **123**'s payload-disabled case gained `metadata_absent: [error_message]`, gating the `structured_output_invalid` leak this change exists to close. Fixture **158**'s two error-message cases were repointed to the flag-off suppress arm, where they gate suppress-all covering the message. conformance-adapter §5.5 gained `metadata_absent` for the absence assertions this requires by [proposal 0118](../../proposals/0118-llm-error-message-channel.md)
- §8.4 *Attribute mapping table* and §6 added the **exhaustive-mapping rule** (elevating proposal 0117's Open Question #2 to normative): the §8.4.x tables are the complete definition of the **harvested content** openarmature renders to Langfuse, so a harvested error message / content field is emitted only where a table maps it (there, subject to §6's rule) and harvested content no table maps — a stacktrace, or the exception detail on a framework-emitted observer event the tables do not render (e.g. the failure-isolation event's `caught_exception`, pipeline-utilities §6.3) — is **non-conforming over-emission** that **MUST NOT** be written to any Langfuse observation; such detail reaches consumers through the surface that owns it (openarmature's OTel span via `record_exception` where the error propagates, else the typed observer event itself). Caller-**attached** dimensions (the failure-isolation `event_name`, the §6-exempt identity/correlation tags) stay governed by the harvest-vs-attach exemption. §8.4.2 additionally states that framework-emitted observer events the tables do not render — notably the failure-isolation event, which carries neither `NodeEvent.error` nor a §4 category — have no mapping there at all. Closes the invariant's channel enumeration after the failure-isolation event's caught-exception message surfaced as a second missed emission site. That event is observer-event-only (§6.3), carrying neither `NodeEvent.error` nor a §4 category, and the §8.4.x tables render it nowhere, so it was never a fifth channel: any Langfuse `error_message` on it is an emission the tables never defined. The rule forbids such emission, so it is gated by the mapping tables themselves rather than by a fixture by [proposal 0118](../../proposals/0118-llm-error-message-channel.md)
- §7 *Log correlation* gained a **Diagnostic event names** rule: a log record openarmature emits to signal one of the conditions the section's table enumerates MUST carry that condition's event name on the OTel `LogRecord` `EventName` field, in the `openarmature.` namespace and never reworded once shipped. The table is the complete set and the rule reaches exactly what it lists; a record the table does not name carries no obligation and an implementation MUST NOT invent a name for one. Five diagnostics are enumerated, and every emission site the table names cross-references its row. Fixture 158's six `WARNING` cases gain `event_name` assertions, and twelve cases across eleven fixtures migrate off a bare case-level OTel observer flag onto the new `otel_observer` directive. Adopting the `EventName` field is distinct from adopting an upstream event name; the Event semantic conventions remain Development by [proposal 0121](../../proposals/0121-diagnostic-event-names-and-otel-observer-directive.md)
- §5.5.5 *Truncation contract* generalized from an enumerated list of `openarmature.*` span attributes to **every payload-classified value**, with the cap applied by the backend mapping that writes a value having no span-attribute source, and a note that the marker is appended to a plain string for a value that was never JSON-encoded. §8.7 gained the direct-application arm for a failed observation's `metadata.error_message` under the Langfuse observer's own cap; §5.5.4 states that a message the payload flag permits is subject to the cap. §3.4 reserved four further exact names (`error_type`, `error_message`, `token_budget`, `token_budget_exceeded`) and extended the reserved-namespace rule to `openarmature_`, closing the nine underscore-prefixed keys §8.4.5 to §8.4.7 write, with §3.4's maintenance rule reconciled so a key already under a reserved namespace needs no redundant exact-match entry. The generalization reaches the operative rules, not only the framing: the cap, the truncation algorithm and the measurement basis are stated over a **value** rather than an attribute, the OTel `record_exception` path is carved out explicitly as one §5.5.4 keeps full, and the two source-less
values are stated to be strings so the rule does not silently reach a structured payload, and the §8.7 inheritance arm now says why it sources the cap differently from the direct-application arm. New fixture 160 (five cases, gating the Embedding, Generation and Retriever arms plus a below-cap control; the Tool arm left unwritten at the time, and closed later by proposal 0125); fixture 028 gained five rejection cases by [proposal 0119](../../proposals/0119-error-message-cap-and-reserved-keys.md)
- §5.5.1's `openarmature.llm.request.extras` description dropped a language-specific configuration idiom (`extra="allow"`) that the language-agnostic rule forbids, and that stated the flat extras model llm-provider §6 now settles against. It reads "the `RuntimeConfig` extras container (the undeclared pass-through keys llm-provider §6 permits)" by [proposal 0122](../../proposals/0122-declared-field-collision-reachability.md)
- §5.5 *Lineage-resolved parent* gained **Resolution is structural**: the enclosing wrapper is determined by the call's position in the graph, not by which spans an observer has materialized when it resolves. An implementation MUST NOT select a different parent because a wrapper span does not yet exist, and MUST NOT let the parent depend on event ordering. The six span-openness conditionals that made the temporal reading available are reworded to key on structural enclosure: two inside §5.5 and one each in the §5.5.8 / §5.5.11 / §5.5.13 cross-references, plus §5.5's own retry-sibling clause. §6's synthesis trigger changes from the **first inner `started` event** to the **first event that needs the span**, stated over any event whose span resolves under §5.5 rather than over provider events, so the LLM, embedding, tool-execution and rerank spans are covered without enumeration; the start time re-anchors to the triggering event, and a fifth statement of the trigger three paragraphs below is widened to match rather than left to be read as still confining synthesis. §5.4 gains the instance-span synthesis statement the per-branch dispatch span already had, so the two kinds are governed symmetrically. §5.7's `branch_name` sourcing re-anchors to the triggering event. On the Langfuse side §8.4.8's trigger defers to §6, and the four counterparts in §8.4.3 / §8.4.5 / §8.4.6 / §8.4.7 stop routing to the nearest **open** ancestor; §8.4.3's parity promise and its temporal routing were one sentence and moved together, since rewording only the routing would have left the promise asserting a parity the two trees no longer had by [proposal 0124](../../proposals/0124-orphan-provider-span-parent-resolution.md)
- §5.5's baseline attributes gain **`openarmature.llm.structured_output.path`**, set on an LLM provider span when the call supplied a `response_schema` and sent a request, and never otherwise; a classification, not payload-gated. §5.5.7 gains **A schema the provider did not honor**: for each wire attempt of a `complete()` call, including an attempt call-level retry catches, an implementation MUST emit exactly one `WARNING` log record, however many observers are attached, when the attempt failed `structured_output_invalid` with content that is not well-formed JSON or not a JSON object, on the `"native"` path, with `finish_reason` `"stop"` and no stop sequence on its request, declared or under the mapping's stop key in its extras. It keys on malformed or non-object content alone, because vendors document schema non-conformance on a normal finish but promise well-formed JSON, and it is evaluated per attempt so that a reask that recovers cannot hide it. The record is advisory and MUST NOT by itself cause a retry, a path change or an altered request, and it carries `openarmature.llm.provider`, `openarmature.llm.model`, `openarmature.llm.call_id` and `openarmature.llm.attempt_index`. §5.5.2's absence rule reads per request, so each attempt's span reports its own request parameters. §11 takes a caught attempt's duration, `error.type` and token-usage samples from the implementation's record of that attempt, since it has no typed event, and §11.3's `error.type` applies per attempt. §7's *Diagnostic event names* table gains `openarmature.structured_output.schema_not_honored` (MUST) by [proposal 0126](../../proposals/0126-structured-output-failure-completeness.md)
- §11.5 *Conformance support*: the metric-capture primitive records each measurement individually, as a recording hook sees it, rather than through an aggregating in-memory `MetricReader`, so conformance-adapter §5.8's complete `metrics` list can count a repeated recording by [proposal 0127](../../proposals/0127-assertion-matching-rules.md)
- §2, §3.4, §4.4, §4.5, §5.5.7, §5.5.9, §5.5.12, §5.5.14 and §6 use language-neutral notation. The Python configuration example and the observer and middleware code blocks become prose and pseudo-code, the `isinstance(...)` examples name the event type an observer filters on, single-language names such as `add_subgraph_node` and `ContextVar` become plain words, and the middleware-driven block restores the previous current span when its span ends. No behavior change; spec v0.120.1 (clarification, no proposal)
- §3.4, §5.5, §5.5.4, §5.5.6, §5.5.13, §6, §8.4 to §8.4.7, §8.7, §8.9 and §11.1 use language-neutral notation. Python's `None`, `True` and `False` become `null`, `true` and `false`, keyword arguments are written `name: value`, and §3.4's metadata type is `dict<string, AttributeValue>`. §8.4.1's trace hooks are written as returning `InputValue` and `OutputValue`, with the null return stated in the text that follows. No behavior change; spec v0.120.2 (clarification, no proposal)
- §3.4 reserves `cache_breakpoints`. §5.5.3.1's cache-creation attribute is populated whenever the provider reports a cache-write count, and the new `openarmature.llm.cache_creation.long_ttl.input_tokens` carries the writes made with the `long` lifetime class. New §5.5.16 puts the caller's prompt-cache settings and the locators of its cache breakpoint markers on the LLM provider span, ungated by `disable_provider_payload` and `disable_genai_semconv`, and §5.5.7's typed event carries both. §8.4.3 sends the Generation's usage as `usageDetails`, never the deprecated `usage`, with cache reads and writes as their own keys (`input_cache_read`, `input_cache_creation`, `input_cache_creation_1h`) and `input` net of them, while `total` stays the provider's total; it maps the cache settings to `modelParameters` and the locators to `metadata.cache_breakpoints`. §8.2, §8.7 and §8.10 name `usageDetails` in place of `usage`, by [proposal 0129](../../proposals/0129-llm-provider-prompt-caching.md)
- §8.4.3 *Usage keys*: the short rate is the price of an OpenAI call that asks for the `long` class, because llm-provider §8.1.1 sends no lifetime for that class and the call's writes get OpenAI's 30-minute lifetime. The usage keys a Generation sends do not change, by [proposal 0134](../../proposals/0134-llm-provider-openai-cache-breakpoint-lifetime.md)
- §5.5 defines `openarmature.llm.retry_reason` (`transient`, `reask` or `structured_output_invalid`), which MUST be set from attempt 1 on and MUST NOT be set on attempt 0, never gated, and the `structured_output.path` rule says "dispatched". §5.5.15: under call-level retry each attempt's span evaluates `openarmature.llm.token_budget.exceeded` from its own usage, taken from the terminal event for the attempt that event reports and from the implementation's record for every other, while the WARNING record, the Langfuse WARNING level and flag, and the §11.2 token-budget instruments come once per call from the terminal event. §7's token-budget WARNING record carries `openarmature.llm.attempt_index` and, from attempt 1, `openarmature.llm.retry_reason`. §8.4.3: a Generation's `usageDetails` sums every attempt the call dispatched, and `metadata.call_attempts` carries the attempt summary, ungated, when the call made more than one attempt, each record with all five keys; §8.7 lists it among the fields the payload flag leaves alone, and the Generation's `output` and `finish_reason` come from the terminal event. §3.4 reserves `call_attempts`. §11: a failure raised after the last dispatched attempt, such as an empty re-ask pair or an exception from the `reask` builder or `accept` hook, sent no request and records no duration sample, and §11's sources name the terminal event for the attempt it reports and the implementation's record for every other. New fixtures 164 to 166, and 028 gains a case, by [proposal 0131](../../proposals/0131-observability-retry-attempts.md)
- §4.2: on a provider span (LLM, embedding, rerank or tool), `disable_provider_payload` governs the exception event's message and stack trace, and a new *Failed provider spans* paragraph makes the status description a classification under every posture: the error category the span MUST carry as `openarmature.error.category`, or the tool span's `error.type`. §5.5.4 replaces its "Langfuse-side only" paragraph: with the flag `true`, a provider span's exception event carries `exception.type` and neither `exception.message` nor `exception.stacktrace`, and graph-mechanism spans stay outside the flag. §5.5.5 caps the text the flag permits, and scopes its two values with no span-attribute source to those a backend mapping writes. §5.5, §5.5.8 and §5.5.13 list `openarmature.error.category`, and §5.5.11's `error.type` row follows. §6 and §8.4 name the surfaces that own a message the flag withholds: the typed failure event's `error_message` for the failure it reports, and `on_retry` for an attempt a retry follows, by [proposal 0132](../../proposals/0132-observability-provider-span-exception-text.md)
