# Repository-Semantics
Order: 1 repository model, 2 operation model, 3 concurrency matrix, 4 version model, 5 sync model.
Labels: **[decision-proposal]** = proposed, refinable with evidence; **[open question]** = unresolved.

## 1 Repository model

### 1.1 NodeId
- **[decision-proposal]** `NodeId = (ReplicaId, Counter)`. `ReplicaId` is a 128-bit random id generated once per replica (device/process lineage); `Counter` is a u64 that the replica increments monotonically for every id it mints (Lamport-style, never reused, persisted before use).
- **[decision-proposal]** Uniqueness without coordination: two replicas never share a ReplicaId (collision probability ~2^-64 at 2^32 replicas, accepted); within a replica the counter is strictly increasing. Hence ids are globally unique without a server.
- **[decision-proposal]** NodeIds are totally ordered by `(Counter, ReplicaId)` lexicographically; this order is used only for deterministic tie-breaking, never as meaning.
- **[decision-proposal]** The root has a reserved well-known id `ROOT = (ReplicaId::ZERO, 0)`, identical on all replicas. A special `TRASH` id may be reserved likewise (see 1.4).
- **[open question]** Whether Counter is shared with operation ids (one Lamport clock per replica) — to be settled in section 2.

### 1.2 Node and kinds
A node is `{id, kind, parent, name, content}`. `kind` is immutable for the lifetime of a NodeId.
| Kind | parent | name | content |
|---|---|---|---|
| `Root` | none | none (empty) | none |
| `Directory` | a node id | UTF-8 name, no `/`, not `.`/`..`, non-empty | none; children are derived from other nodes' `parent` |
| `File` | a node id | as above | see below |
- **[decision-proposal]** File content is one of: `Bytes` (opaque blob, whole-value replace, last-writer by causal order + id tie-break) or `Text` (a sequence CRDT). The variant is fixed at creation.
- **[open question]** Which text sequence CRDT (Automerge text, Loro text, Fugue, custom) and whether line- or char-granular. Deferred to research.
- **[open question]** Symlinks, executable bit, and other metadata. Not in v0.
- **[decision-proposal]** A node may never have `kind = Root` other than `ROOT`.

### 1.3 Tree invariants
Invariants hold on every **converged state** (after applying any set of operations in any causal order). Each is phrased to become a property test.
1. **Single root**: exactly one node has kind `Root`, its id is `ROOT`, and it has no parent.
2. **Parent exists**: every non-root live node has exactly one parent, and that parent is a live `Root` or `Directory` node (never a `File`).
3. **Acyclic / reachability**: following `parent` from any live node reaches `ROOT` in a finite number of steps (at most the number of nodes); no node is its own ancestor.
4. **Identity stability**: rename and move never change a node's `NodeId` or `kind`; for any operation sequence, the set of NodeIds ever created is exactly the set of ids minted by create operations.
5. **Convergence**: for two replicas, `Ops(A) == Ops(B)` (as sets) ⇒ `State(A) == State(B)`, independent of delivery order.
6. **Unique ids**: no two create operations produce the same NodeId.
7. **Name validity**: every live non-root node's name is a valid name as in 1.2.
- **[decision-proposal]** `(parent, name)` uniqueness is **not** a state invariant. Concurrent creates/renames may legitimately produce two live siblings with the same name; forbidding it would require coordination or silently dropping intent. Uniqueness is a **projection-time** concern (1.5) plus a reported structural conflict.
- **[decision-proposal]** Cycle-creating concurrent moves are resolved in the state (not at projection), e.g. by Kleppmann-style undo/redo ordering where the later move (in the deterministic op order) that would create a cycle is ignored. Exact rule deferred to section 2/3 and research Issue #2.

### 1.4 Deletion / tombstones
- **[decision-proposal]** Delete does not erase a node; it marks it as a tombstone (`deleted = true`, kept with its last parent/name/content). A tombstoned node is not live and is not projected. Descendants of a tombstoned directory are not live either (liveness = node not tombstoned and all ancestors not tombstoned).
- **[decision-proposal]** Invariants 2, 3, 7 apply to live nodes; a tombstoned node's record must still satisfy 3 (acyclic) so restore is always well-defined.
- **[open question]** Alternative: model delete as move-to-`TRASH` (as in Kleppmann 2021). Decide after #2.
- **[open question]** Concurrent edit-vs-delete: does an edit revive the node or is it surfaced as a conflict? Section 3.
- **[open question]** Tombstone garbage collection (requires causal stability). Section 5.

### 1.5 Filesystem projection
- **[decision-proposal]** Projection is a pure, deterministic function `project(State) -> Map<Path, Entry>`: walk live nodes from `ROOT`; path of a node = path of parent + `/` + name. `Root` maps to the working-tree root.
- **[decision-proposal]** Name collision (two live siblings with the same name): the sibling with the smallest NodeId (order in 1.1) gets the plain name; others get a deterministic disambiguated name `name~<short-id>` (short-id derived from NodeId, e.g. replica prefix + counter), and a structural conflict is recorded for the user. No intent is dropped; the projection is identical on all replicas.
- **[decision-proposal]** A path is never identity: renaming a node changes its projected path but not its NodeId; importing filesystem changes back must map paths to NodeIds via the last projection, not by path equality.
- **[open question]** Case-insensitive / Unicode-normalizing filesystems (macOS, Windows): collisions under normalization should use the same rule; exact normalization (NFC?) TBD.
- **[open question]** Disambiguation suffix format and whether it can itself collide with a user name (must be resolved by iterating until unique, deterministically).
