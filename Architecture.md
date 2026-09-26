# Architecture (hypotheses, refinable with evidence)
- Rust canonical core under crates/. TypeScript only for SDKs and integrations.
- Pipeline: Intent → Command → Transaction → Operations → CRDT State → Repository → Filesystem View.
- Nodes {id, kind, parent, name, content}. NodeId is persistent; a path is not identity. Rename and move preserve NodeId.
- Immutable operations with causal deps; never wall-clock ordering. History is a causal graph.
- Invariant: Ops(A)==Ops(B) ⇒ State(A)==State(B).
- Structural conflicts are distinct from semantic conflicts. Preserve intent, converge deterministically, never silently drop concurrent intent.
- CRDT engine (Automerge, Loro, or custom) is undecided until the semantics are defined.
