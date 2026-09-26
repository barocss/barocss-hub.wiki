# Repository-Semantics
Order: 1 repository model, 2 operation model, 3 concurrency matrix, 4 version model, 5 sync model.
Labels: **[decision-proposal]** = proposed, refinable with evidence; **[open question]** = unresolved.

## 1 Repository model

### 1.1 NodeId
- **[decision-proposal]** `NodeId = (ReplicaId, Counter)`. `ReplicaId` is a 128-bit random id generated once per replica (device/process lineage); `Counter` is a u64 that the replica increments monotonically for every id it mints (Lamport-style, never reused, persisted before use).
- **[decision-proposal]** Uniqueness without coordination: two replicas never share a ReplicaId (collision probability ~2^-64 at 2^32 replicas, accepted); within a replica the counter is strictly increasing. Hence ids are globally unique without a server.
- **[decision-proposal]** NodeIds are totally ordered by `(Counter, ReplicaId)` lexicographically; this order is used only for deterministic tie-breaking, never as meaning.
- **[decision-proposal]** The root has a reserved well-known id `ROOT = (ReplicaId::ZERO, 0)`, identical on all replicas. `TRASH = (ReplicaId::ZERO, 1)` is reserved likewise (see 1.4).
- **[decision-proposal]** (settled in 2.1) Counter is shared with operation ids: one Lamport clock per replica mints both OpIds and NodeIds; a create's NodeId equals its OpId.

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
1. **Single root**: exactly one node has kind `Root`, its id is `ROOT`, and it has no parent. `TRASH` is the only other parentless node (kind `Directory`, never live, never projected).
2. **Parent exists**: every non-root live node has exactly one parent, and that parent is a live `Root` or `Directory` node (never a `File`).
3. **Acyclic / reachability**: following `parent` from any node other than `ROOT`/`TRASH` reaches `ROOT` or `TRASH`; from any live node it reaches `ROOT` in a finite number of steps (at most the number of nodes); no node is its own ancestor.
4. **Identity stability**: for every node `n` present in states S and S' where S' = apply(S, op) and op is a move/delete/set-content, `kind_S'(n) == kind_S(n)`, and the node set of S' equals that of S (no op other than create adds a node; no op removes one). The node set of any state equals `{ROOT, TRASH} ∪ {op.id | op ∈ Ops, op is create}`. Test: random op sequences, check after each step.
5. **Convergence**: for two replicas, `Ops(A) == Ops(B)` (as sets) ⇒ `State(A) == State(B)`, independent of delivery order.
6. **Name validity**: every live non-root node's name is a valid name as in 1.2.
- **[decision-proposal]** `(parent, name)` uniqueness is **not** a state invariant. Concurrent creates/renames may legitimately produce two live siblings with the same name; forbidding it would require coordination or silently dropping intent. Uniqueness is a **projection-time** concern (1.5) plus a reported structural conflict.
- **[decision-proposal]** Cycle-creating concurrent moves are resolved in the state (not at projection); exact rule in 2.4. (The former invariant "unique ids" is about operations, not state, and now lives in 2.6.)

### 1.4 Deletion / TRASH
- **[decision-proposal]** (changed by #4, supersedes the earlier tombstone-flag proposal) Delete is `move(node, parent = TRASH)`. The node record is kept with its last name and content; only its parent changes. Liveness = the node's ancestor chain reaches `ROOT` (not `TRASH`). Descendants of a trashed directory are therefore not live either, without touching them.
- Why TRASH over a `deleted` flag: (a) one operation type (move) covers create/rename/reparent/delete, so one conflict rule (2.4) covers every structural race instead of two interacting rules (flag vs parent); (b) it is the representation proven convergent by Kleppmann et al. 2021 and used by Loro (Discussion #6); (c) restore is just a move out of TRASH and needs no extra state; (d) acyclicity (invariant 3) holds for trashed records automatically. Cost: move-vs-delete becomes a move-vs-move race whose outcome is a product decision (2.5).
- **[open question]** Concurrent edit-vs-delete: does an edit revive the node or is it surfaced as a conflict? Section 3. (Under 2.3 a set-content on a trashed node is applied to the record but does not make it live.)
- **[open question]** Garbage collection of TRASH subtrees and the op log (requires causal stability). Section 5.

### 1.5 Filesystem projection
- **[decision-proposal]** Projection is a pure, deterministic function `project(State) -> Map<Path, Entry>`: walk live nodes from `ROOT`; path of a node = path of parent + `/` + name. `Root` maps to the working-tree root.
- **[decision-proposal]** Name collision (two live siblings with the same name): the sibling with the smallest NodeId (order in 1.1) gets the plain name; others get a deterministic disambiguated name `name~<short-id>` (short-id derived from NodeId, e.g. replica prefix + counter), and a structural conflict is recorded for the user. No intent is dropped; the projection is identical on all replicas.
- **[decision-proposal]** A path is never identity: renaming a node changes its projected path but not its NodeId; importing filesystem changes back must map paths to NodeIds via the last projection, not by path equality.
- **[open question]** Case-insensitive / Unicode-normalizing filesystems (macOS, Windows): collisions under normalization should use the same rule; exact normalization (NFC?) TBD.
- **[open question]** Disambiguation suffix format and whether it can itself collide with a user name (must be resolved by iterating until unique, deterministically).

## 2 Operation model
Inputs: §1, Discussion #6 (research #2). Labels as above.

### 2.1 Operation envelope
- **[decision-proposal]** `Op = {id: OpId, deps: Set<OpId>, payload}`. `OpId = (Counter, ReplicaId)` from the replica's single Lamport clock (1.1): before minting, `Counter = 1 + max(own last counter, max counter of all ops in deps)`. The author replica is `id.ReplicaId`.
- **[decision-proposal]** `deps` = the current causal frontier (heads) of the author's op DAG at creation time. A version vector `Map<ReplicaId, Counter>` is a derived summary for sync (section 5), not part of the op.
- **[decision-proposal]** Total order `<` on ops: by `(Counter, ReplicaId)` lexicographically. It extends causal order (if a ∈ deps*(b) then a < b) because of the Lamport rule. This order is the only tie-breaker; it carries no meaning.
- **[decision-proposal]** An op is applied only after all its deps are present (causal delivery); ops received early are buffered.

### 2.2 Op types
| Payload | Fields | Meaning |
|---|---|---|
| `Create` | `kind ∈ {Directory, File(Bytes|Text)}`, `parent`, `name` | new node with `NodeId = op.id` |
| `Move` | `node`, `new_parent`, `new_name` | covers rename (same parent), reparent, and restore from TRASH |
| `Delete` | `node` | exactly `Move{node, TRASH, current name}`; kept as a distinct payload so intent is visible in history and so 2.5 option B can distinguish it |
| `SetContent` | `node`, `content_op` | `Bytes`: whole-value replace; `Text`: an op of the chosen sequence CRDT (granularity **[open question]**, see 1.2) |
- **[decision-proposal]** Moves/creates of `ROOT` or `TRASH`, moves with `new_parent` a `File`, invalid names, and ops referencing unknown nodes are rejected at authoring time. If one still arrives (buggy/malicious peer), it is a **no-op recorded as an invalid-op conflict**, deterministically on every replica.

### 2.3 Apply semantics
- **[decision-proposal]** State is a pure function of the op *set*: `State(Ops) = fold(apply, S0, sort(Ops by <))` where `S0 = {ROOT, TRASH}`. Implementations may apply incrementally using Kleppmann undo-do-redo: on receiving op `o` with later ops `L` already applied, undo `L` (in reverse), apply `o`, redo `L`. Result must equal the sorted fold (this is the testable spec; undo-redo is an optimization).
- Structural ops (Create/Move/Delete) are applied by the tree rule in 2.4. `SetContent` never changes structure; `Bytes` content = value of the greatest (by `<`) SetContent on that node; `Text` content = CRDT merge of all its ops (order-independent by the CRDT's own guarantee).
- Every rule below is deterministic given the op set, so every replica computes the same state *and* the same conflict set.

### 2.4 Concurrent move rule (cycles, same-node races)
- **[decision-proposal]** Kleppmann rule: when applying a Move of `n` under `p` in `<` order, if `n == p` or `n` is an ancestor of `p` in the current state, the move is **skipped** (state unchanged). Since ops are applied in the total order, the move that is later in `<` and would close the cycle is the one skipped.
- **[decision-proposal]** Two concurrent moves of the same node: both are applied in `<` order, so the later one determines the final parent/name (LWW by op order).
- **[decision-proposal]** *Record losing move as conflict* (extension over Kleppmann 2021, which drops silently): a skipped cycle-forming move, and a move overwritten by a **concurrent** (not causally later) move of the same node, each produce a `StructuralConflict{kind, winner: OpId, loser: OpId, node}` in the derived conflict set. The losing op stays in the log; the user can re-issue it. Conflicts are derived state (a function of the op set), so all replicas report the same ones. A move overwritten by a causally later move is normal editing, not a conflict.
- Name collisions produced by concurrent create/rename are not resolved here; see 1.5.

### 2.5 Move vs delete (product decision, unresolved)
Scenario: A deletes directory `d` (Move to TRASH); concurrently B moves `d` (or a descendant `x` of `d`) elsewhere. Both options are deterministic and convergent; Planner escalates to Mentor. **Neither is chosen here.**
- **[decision-proposal] Option A — move revives (plain LWW, Kleppmann).** Delete is treated exactly as a Move. The later op in `<` wins: if B's move is later, `d` is live at B's target; if A's delete is later, `d` is in TRASH. Moving a descendant `x` out of a concurrently deleted `d` always keeps `x` live (its own parent is not trash). The loser is recorded as a conflict (2.4).
  - Pros: single rule, formally proven, no special cases, implementable on Loro/Kleppmann engines as-is; no work is lost when someone was reorganizing a directory another deleted.
  - Cons: outcome depends on Lamport order, which users do not see (a delete may "not stick" merely because of clock values); a deleted node can reappear, surprising the deleter.
- **[decision-proposal] Option B — delete wins.** A `Move` of `n` whose op is concurrent with a `Delete` of `n` (or of an ancestor of `n` in the state at that point) is skipped if it would bring `n` out of the trashed subtree, regardless of `<` order; only a move causally after the delete (explicit restore) revives. Loser recorded as a conflict.
  - Pros: deletion intent is predictable and independent of clocks; matches reported Loro behaviour (unverified, #6) and "remove" expectations from Git-like tools.
  - Cons: B's reorganization work is silently undone from B's perspective (mitigated only by the conflict record); needs a concurrency check (is the move in deps* of the delete?) on top of the Kleppmann rule, so the convergence proof no longer applies directly and must be re-established by property tests; the descendant case (`x` moved out of deleted `d`) needs an extra ancestor-at-delete-time rule.
- Either way: the node is never erased, so the losing intent is recoverable from the log.

### 2.6 Invariants on operations (testable)
1. **Unique ids** (moved from §1.3): no two ops share an OpId; hence no two Creates produce the same NodeId. Property: over random multi-replica histories, OpIds are pairwise distinct.
2. **Lamport consistency**: for every op `b` and `a ∈ deps(b)`: `a < b`.
3. **Permutation convergence**: for any op set `Ops` and any two causally-consistent delivery orders π1, π2 (with or without incremental undo-redo), `State(π1) == State(π2)` and `Conflicts(π1) == Conflicts(π2)`. Hence `Ops(A) == Ops(B) ⇒ State(A) == State(B)`.
4. **Tree invariants preserved**: after applying every prefix of the sorted op list, §1.3 invariants 1–6 hold.
5. **No silent drop**: every structural op either takes effect in the final state, is overwritten by a causally later op, or appears as `loser` in exactly one recorded conflict.
6. **Idempotence**: applying an already-present op is a no-op.

### 2.7 Worked scenarios (replicas A, B; initial tree `/a/`, `/b/`, `/a/x` unless stated; ops concurrent; assume A's op < B's op in `<`)
| # | A | B | Converged state | Conflict recorded |
|---|---|---|---|---|
| 1 | move `a` under `b` | move `b` under `a` | `/b/a/x`; B's move skipped (would form cycle) | cycle: winner A, loser B |
| 2 | move `x` to `/b/x` | move `x` to `/x` | `/x` (B later wins) | same-node move: winner B, loser A |
| 3 | rename `x`→`y` | set-content `x` | `/a/y` with B's content | none (independent fields) |
| 4 | create `/a/n` | create `/a/n` | two nodes; projected `/a/n` (smaller id, A's) and `/a/n~<B-short-id>` | name collision (1.5) |
| 5 | delete `a` | move `x` to `/b/x` | Option A: `/b/x` live, `a` in TRASH. Option B: `x` stays trashed inside `a`; B's move skipped | A: none. B: delete-vs-move, winner A, loser B |
| 6 | delete `a` | move `a` under `b` | Option A: `/b/a/x` live (B later). Option B: `a` in TRASH | loser A (opt. A) / loser B (opt. B) |
| 7 | move `a` under `b` | delete `b` | `a`,`x` trashed with `b` (not live); no conflict under either option since nothing moves out of trash | none |
| 8 | move `a` under `b`, then (causally after) try to move `b` under `a` | — | second move rejected at authoring as a cycle (2.2); never enters the log; `/b/a/x` | none |
| 9 | delete `a` | (later, causally after seeing it) move `a` to `/` | `/a/x` live: explicit restore under both options | none |
Row 8 shows cycle skips in 2.4 only arise from concurrency. Rows 5, 6, 9 cover move-vs-delete; row 1 covers cycles; rows 1, 2, 5, 6 show losing moves recorded as conflicts.
