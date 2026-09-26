# Repository-Semantics
Order: 1 repository model, 2 operation model, 3 version model, 4 sync model. (The concurrency matrix is covered by the §2.7 scenario table, not a separate section.)
Labels: **[decision-proposal]** = proposed, refinable with evidence; **[open question]** = unresolved.

## 1 Repository model

### 1.1 NodeId
- **[decision-proposal]** `NodeId = (Counter, ReplicaId)` (same tuple order as OpId, 2.1; changed by #7). `ReplicaId` is a 128-bit random id generated once per replica (device/process lineage); `Counter` is a u64 that the replica increments monotonically for every id it mints (Lamport-style, never reused, persisted before use).
- **[decision-proposal]** Uniqueness without coordination: two replicas never share a ReplicaId (collision probability ~2^-64 at 2^32 replicas, accepted); within a replica the counter is strictly increasing. Hence ids are globally unique without a server.
- **[decision-proposal]** NodeIds are totally ordered by `(Counter, ReplicaId)` lexicographically; this order is used only for deterministic tie-breaking, never as meaning.
- **[decision-proposal]** The root has a reserved well-known id `ROOT = (0, ReplicaId::ZERO)`, identical on all replicas. `TRASH = (1, ReplicaId::ZERO)` is reserved likewise (see 1.4). Tuples are written `(Counter, ReplicaId)` everywhere (#7). `ReplicaId::ZERO` is reserved and never generated, so reserved ids cannot collide with minted ones.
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
4. **Identity stability**: for every node `n` present in states S and S' where S' = apply(S, op) and op is a move/delete/set-content, `kind_S'(n) == kind_S(n)`, and the node set of S' equals that of S (only a **valid** create adds a node; no op removes one). The node set of any state equals `{ROOT, TRASH} ∪ {op.id | op ∈ Ops, op is a valid Create}`; a Create rejected as invalid (2.2) is a no-op and adds no node (#7). Test: random op sequences, check after each step.
5. **Convergence**: for two replicas, `Ops(A) == Ops(B)` (as sets) ⇒ `State(A) == State(B)`, independent of delivery order.
6. **Name validity**: every live non-root node's name is a valid name as in 1.2.
- **[decision-proposal]** `(parent, name)` uniqueness is **not** a state invariant. Concurrent creates/renames may legitimately produce two live siblings with the same name; forbidding it would require coordination or silently dropping intent. Uniqueness is a **projection-time** concern (1.5) plus a reported structural conflict.
- **[decision-proposal]** Cycle-creating concurrent moves are resolved in the state (not at projection); exact rule in 2.4. (The former invariant "unique ids" is about operations, not state, and now lives in 2.6.)

### 1.4 Deletion / TRASH
- **[decision-proposal]** (changed by #4, supersedes the earlier tombstone-flag proposal) Delete is `move(node, parent = TRASH)`. The node record is kept with its last name and content; only its parent changes. Liveness = the node's ancestor chain reaches `ROOT` (not `TRASH`). Descendants of a trashed directory are therefore not live either, without touching them.
- Why TRASH over a `deleted` flag: (a) one operation type (move) covers create/rename/reparent/delete, so one conflict rule (2.4) covers every structural race instead of two interacting rules (flag vs parent); (b) it is the representation proven convergent by Kleppmann et al. 2021 and used by Loro (Discussion #6); (c) restore is just a move out of TRASH and needs no extra state; (d) acyclicity (invariant 3) holds for trashed records automatically. Cost: move-vs-delete becomes a move-vs-move race whose outcome is a product decision (2.5).
- **[open question]** Concurrent edit-vs-delete: does an edit revive the node or is it surfaced as a conflict? Current rule (stated here; §2.3 only defines content as the greatest SetContent / CRDT merge, with no liveness effect): a `SetContent` on a trashed node is applied to the record, does not make it live, and records no conflict. Move-vs-delete is decided separately in §2.5. (#12)
- **[open question]** Garbage collection of TRASH subtrees and the op log (requires causal stability). Section 4 (sync model).

### 1.5 Filesystem projection
- **[decision-proposal]** Projection is a pure, deterministic function `project(State) -> Map<Path, Entry>`: walk live nodes from `ROOT`; path of a node = path of parent + `/` + name. `Root` maps to the working-tree root.
- **[decision-proposal]** Name collision (two live siblings with the same name): the sibling with the smallest NodeId (order in 1.1) gets the plain name; others get a deterministic disambiguated name `name~<short-id>` (short-id format: see the #9 suffix-format entry below), and a structural conflict is recorded for the user. No intent is dropped; the projection is identical on all replicas.
- **[decision-proposal]** A path is never identity: renaming a node changes its projected path but not its NodeId; importing filesystem changes back must map paths to NodeIds via the last projection, not by path equality.
- **[decided]** (user decision 2026-09-26; [D-003](Decisions#d-003-name-comparison-byte-exact); recorded by #10) **Name comparison is byte-exact.** Collision groups in projection are formed by exact byte equality of names: no case folding, no Unicode normalization. Names that differ only in case or normalization are distinct siblings with distinct paths. Clashes on case-insensitive or normalizing filesystems (macOS, Windows) are handled at checkout time, per OS, in a future checkout Issue, not by `project`. (Code: `projection::project` groups by `name` as bytes.)
- **[decision-proposal]** (#9) Suffix format: short id = `<counter>-<low 32 bits of replica, 8 hex>`, suffixed name `name~<short-id>`. Plain names of every collision-group winner are reserved first; each loser (ascending NodeId) tries `name~<short-id>`, then `name~<counter>-<full 32-hex replica>`, then that with `.1`, `.2`, ... until unused among its siblings; every assigned name is reserved before the next loser. Two losers sharing a short id therefore get distinct paths (test `issue10_losers_sharing_short_id_get_distinct_paths`).
- **[decided]** (user decision 2026-09-26; [D-002](Decisions#d-002-suffix-instability-user-chosen-names-win); recorded by #10) **User-chosen names always win; suffix instability is accepted.** If a sibling (e.g. created later) takes a name equal to an existing `name~<short-id>`, that sibling gets the plain name and the suffixed node falls back to the long form, so its projected path changes. Names matching the suffix pattern are not rejected. Projection stays a pure function of the state, so this is deterministic on all replicas; it is a path change, not an identity change (paths are never identity, above). (Tests `suffix_never_collides_with_user_name`, `issue10_later_sibling_takes_suffixed_name`.)

## 2 Operation model
Inputs: §1, Discussion #6 (research #2). Labels as above.

### 2.1 Operation envelope
- **[decision-proposal]** `Op = {id: OpId, deps: Set<OpId>, payload}`. `OpId = (Counter, ReplicaId)` from the replica's single Lamport clock (1.1): before minting, `Counter = 1 + max(own last counter, max counter of all ops in deps)`. The author replica is `id.ReplicaId`.
- **[decision-proposal]** `deps` = the current causal frontier (heads) of the author's op DAG at creation time. A version vector `Map<ReplicaId, Counter>` is a derived summary for sync (section 4), not part of the op.
- **[decision-proposal]** Total order `<` on ops: by `(Counter, ReplicaId)` lexicographically. It extends causal order (if a ∈ deps*(b) then a < b) because of the Lamport rule. This order is the only tie-breaker; it carries no meaning.
- **[decision-proposal]** An op is applied only after all its deps are present (causal delivery); ops received early are buffered.

### 2.2 Op types
| Payload | Fields | Meaning |
|---|---|---|
| `Create` | `kind ∈ {Directory, File(Bytes|Text)}`, `parent`, `name` | new node with `NodeId = op.id` |
| `Move` | `node`, `new_parent`, `new_name` | covers rename (same parent), reparent, and restore from TRASH |
| `Delete` | `node` | exactly `Move{node, TRASH, current name}`; kept as a distinct payload so intent is visible in history (apply treats it as a Move; 2.5) |
| `SetContent` | `node`, `content_op` | `Bytes`: whole-value replace; `Text`: an op of the chosen sequence CRDT (granularity **[open question]**, see 1.2) |
- **[decision-proposal]** Ops that target `ROOT` or `TRASH` as the node (moving, deleting, or creating a node whose id is reserved), Creates of kind `Root`, moves with `new_parent` a `File`, invalid names, and ops referencing unknown nodes are rejected at authoring time. Using `TRASH` (or a trashed directory) as the *parent* of a Create or Move is not in this list; it is allowed (see below). If one still arrives (buggy/malicious peer), it is a **no-op recorded as an invalid-op conflict**, deterministically on every replica.
- **[decision-proposal]** (#7, one label per case) `invalid-op` covers ops that are invalid against the state at the op's position in the total order `<` (reserved ids, a parent that does not exist or is a `File`, bad name, unknown node, a Create whose id already exists). Validity is judged against that state, not against the author's view, so every replica reaches the same verdict (#10). A move that would form a cycle is **never** labelled invalid-op, even if a buggy peer logged it against its own authoring check: whether it forms a cycle depends on the state at its position in `<`, so it goes through the 2.4 ancestor check and, if skipped, is recorded with label `cycle`.
- **[decision-proposal]** (#7) Plain `Move{node, TRASH, name}` is **allowed** and means exactly the same as `Delete{node}` (with the given name kept on the record); implementations may normalize it to Delete. `Move{node, d, name}` where `d` is a trashed directory is **allowed**: the node's parent becomes `d`, so the node (and its subtree) is not live, exactly as if it had been in `d` when `d` was deleted. It is not a conflict by itself. User-facing tools do not offer it (trashed nodes are not projected), but it arises through the API and concurrently (row 7, row 11). Only `ROOT` and `TRASH` themselves may not be moved.
- **[decision-proposal]** (#8) `Delete{node}` of a node that does not exist (at its position in `<`) is statically invalid (`invalid-op`), like any op referencing an unknown node. An invalid op is a no-op and is **never** a `loser` in a `cycle` or `same-node-move` conflict, and is not counted as an applied Move/Delete when choosing a winner (2.4). Its only record is its `invalid-op` conflict. (Code: `Work::apply`, Delete branch returns `Outcome::Invalid` for an unknown node; `evaluate` only considers `Outcome::Applied` ops for winners/losers; test `invalid_op_is_noop_and_recorded`, and `no_silent_drop` skips invalid ops.)
- **[decision-proposal]** (#8) `Create` with `parent = TRASH` or `parent` = a trashed directory is **allowed** (TRASH is a `Directory`, 1.3 #1). The node is created (it counts in the node set, 1.3 #4) but is not live and not projected, exactly as if it had been created live and then moved into the trash; restoring it is an ordinary move out. It is not a conflict. This arises concurrently (a create under `d` concurrent with a delete of `d`) and through the API; user-facing tools do not offer it. (Code: `Work::apply` Create branch validates only `parent_ok`, i.e. parent kind is `Root`/`Directory`, not liveness.)

### 2.3 Apply semantics
- **[decision-proposal]** State is a pure function of the op *set*: `State(Ops) = fold(apply, S0, sort(Ops by <))` where `S0 = {ROOT, TRASH}`. Implementations may apply incrementally using Kleppmann undo-do-redo: on receiving op `o` with later ops `L` already applied, undo `L` (in reverse), apply `o`, redo `L`. Result must equal the sorted fold (this is the testable spec; undo-redo is an optimization).
- Structural ops (Create/Move/Delete) are applied by the tree rule in 2.4. `SetContent` never changes structure; `Bytes` content = value of the greatest (by `<`) SetContent on that node; `Text` content = CRDT merge of all its ops (order-independent by the CRDT's own guarantee).
- Every rule below is deterministic given the op set, so every replica computes the same state *and* the same conflict set.

### 2.4 Concurrent move rule (cycles, same-node races)
- **[decision-proposal]** Kleppmann rule: when applying a Move of `n` under `p` in `<` order, if `n == p` or `n` is an ancestor of `p` in the current state, the move is **skipped** (state unchanged). Since ops are applied in the total order, the move that is later in `<` and would close the cycle is the one skipped.
- **[decision-proposal]** Concurrent moves of the same node (two or more): all are applied in `<` order, so the greatest non-skipped one determines the final parent/name (LWW by op order). This is the **winner**.
- **[decision-proposal]** *Record losing move as conflict* (extension over Kleppmann 2021, which drops silently): a skipped cycle-forming move, and a move overwritten by a **concurrent** (not causally later) move of the same node, each produce a `StructuralConflict{kind, winner: OpId, loser: OpId, node}` in the derived conflict set.
- **[decision-proposal]** (#7, 3+ moves) For a node `n`, let `W` be the winner (the greatest non-skipped Move/Delete of `n` in `<`). Every other non-skipped Move/Delete `m` of `n` that has **no causally later** Move/Delete of `n` (no `m'` of `n` with `m ∈ deps*(m')`) is a loser and gets exactly one conflict `{kind: same-node-move, winner: W, loser: m, node: n}`. So k mutually concurrent moves yield k-1 conflicts, all naming the same winner (not a chain A→B→C). A skipped cycle-forming move gets only its `cycle` conflict and is not a same-node loser (its winner: see the cycle-winner rule below). Hence "exactly one conflict per loser" (2.6 #5) holds for any number of concurrent moves. The losing op stays in the log; the user can re-issue it. Conflicts are derived state (a function of the op set), so all replicas report the same ones. A move overwritten by a causally later move is normal editing, not a conflict.
- **[decision-proposal]** (#8) Cycle conflict winner: when the Move of `n` under `p` is skipped, the existing path `p → … → n` (following parents) is what blocks it. `winner` = the greatest (by `<`) op among those that last set a parent edge on that path (each node on the path from `p` up to, excluding, `n`; a Create counts as setting its node's edge). For a self-move (`n == p`) there is no edge, so `winner` = the skipped op itself. (Code: `Work::apply`, `Outcome::Skipped { winner }` computed from `setter` along the path; test `row1_concurrent_cycle`.)
- **[decision-proposal]** (#8, `revived` trigger, order-independent) A `revived{node: x, delete: D, move: M}` conflict is recorded iff all hold: (a) `D = Delete{d}` and `M = Move{x, …}` with `x ≠ d`; (b) D and M are **both Applied** (valid and not cycle-skipped); (c) D ∥ M (concurrent: neither in the other's `deps*`); (d) D is the winner for `d`, i.e. the greatest Applied Move/Delete of `d`; (e) in the state just before `min(D, M)` in the sorted fold, `x` exists and `d` is a strict ancestor of `x`; (f) `x` is live in the final state. It depends only on the op set, not on delivery. (Code: `evaluate`, revived loop; tests `row5_delete_vs_move_descendant_revived_both_orders`, `revived_not_for_causal_restore` (fails c), `revived_not_when_delete_is_overridden` (fails d), `revived_not_when_x_stays_in_trash` (fails f).)
- **[decision-proposal]** (#8) In v0, conflicts are derived by re-evaluating the **full op log** with the sorted fold (`evaluate`), not maintained incrementally; the incremental undo-do-redo replica (`Replica::integrate`) maintains only the state and must agree with `evaluate`. Incremental conflict maintenance is a later optimization with the same spec.
- Name collisions produced by concurrent create/rename are not resolved here; see 1.5.

### 2.5 Move vs delete (decided: Option A)
Scenario: A deletes directory `d` (Move to TRASH); concurrently B moves `d` (or a descendant `x` of `d`) elsewhere.
- **[decided]** (user decision 2026-09-26; source: [[Decisions]] entry D-001 (wiki a3c8d31), and the decision comment on #4; applied by #7) **Option A — move revives, conflict recorded.** Delete is treated exactly as a Move (1.4, 2.2). The greatest op in `<` wins (2.4): if B's move is later, `d` is live at B's target; if A's delete is later, `d` is in TRASH. The overwritten op is recorded as a `same-node-move` conflict (2.4), so the deleter sees that the delete did not stick. Moving a descendant `x` out of a concurrently deleted `d` keeps `x` live (its own parent is not trash) and A's delete of `d` still takes effect; so the delete's intent stays visible, a `revived{node: x, delete: A, move: B}` conflict is recorded. It is informational: A is not a loser, so 2.6 #5 is unaffected.
  - Why: single rule, formally proven (Kleppmann et al. 2021), no special cases, implementable on Loro/Kleppmann engines as-is; no reorganization work is lost.
  - Accepted cost: the outcome depends on Lamport order, which users do not see, and a deleted node can reappear. The recorded conflict mitigates the surprise.
- **Rejected: Option B — delete wins.** A Move concurrent with a Delete of `n` (or of an ancestor) would be skipped if it brought `n` out of the trashed subtree; only a causally later move (explicit restore) revives.
  - Rejected because: B's reorganization is undone from B's perspective; it needs a concurrency check (`deps*`) on top of the Kleppmann rule, so the convergence proof no longer applies directly; the descendant case needs an extra ancestor-at-delete-time rule. Its advantage (clock-independent, predictable deletes, reportedly Loro's behaviour, unverified #6) did not outweigh this.
- The node is never erased, so the losing intent is recoverable from the log. `Delete` stays a distinct payload for history and UI intent only; apply treats it as a Move.

### 2.6 Invariants on operations (testable)
1. **Unique ids** (moved from §1.3): no two ops share an OpId; hence no two Creates produce the same NodeId. Property: over random multi-replica histories, OpIds are pairwise distinct.
2. **Lamport consistency**: for every op `b` and `a ∈ deps(b)`: `a < b`.
3. **Permutation convergence**: for any op set `Ops` and any two causally-consistent delivery orders π1, π2 (with or without incremental undo-redo), `State(π1) == State(π2)` and `Conflicts(π1) == Conflicts(π2)`. Hence `Ops(A) == Ops(B) ⇒ State(A) == State(B)`.
4. **Tree invariants preserved**: after applying every prefix of the sorted op list, §1.3 invariants 1–6 hold.
5. **No silent drop** (reworded by #8): for every structural op that is not invalid: a skipped cycle move loses exactly one conflict (its `cycle` conflict), even when a causally later move of the node exists; otherwise the op either takes effect in the final state or is overwritten by a causally later Applied op (zero losses), or appears as `loser` in exactly one `same-node-move` conflict. Invalid ops are never losers (only `invalid-op`, 2.2). Holds for any number of concurrent moves of one node (2.4). `revived` conflicts (2.5) have no loser and do not count toward per-loser conflicts. (Test: `no_silent_drop` inside property `shuffled_duplicated_delivery_converges`.)
6. **Idempotence**: applying an already-present op is a no-op.
7. **Own-chain deps** (#11): an author's `deps` always include its own previous op (directly or transitively), so each replica's ops form a causal chain. Follows from 2.1 (`deps` = the author's current frontier). §3.1 (version vector determines the version) and §3.5 #7 rely on it. Property: for every op `b` by replica `r` with a previous op `a` by `r`, `a ∈ deps*(b)`. **[decision-proposal]** (#12) An op that violates this is **not** rejected and is not an invalid-op: the version vector is only a hint (a sync summary), while the frontier / op set stays the authoritative version identity. With such an op present, `VV` may fail to determine the version (§3.1, §3.5 #7). (Code: `version::own_chain_ok` detects violations; `Version::from_vv` and `compare_vv` are meaningful only when it holds; test `own_chain_violation_is_detected`; generator check `p2_6_7_generator_own_chain_deps`.)

### 2.7 Worked scenarios (replicas A, B, C; initial tree `/a/`, `/b/`, `/a/x` unless stated; ops concurrent; assume A's op < B's op < C's op in `<`)
| # | A | B | Converged state | Conflict recorded |
|---|---|---|---|---|
| 1 | move `a` under `b` | move `b` under `a` | `/b/a/x`; B's move skipped (would form cycle) | cycle: winner A, loser B |
| 2 | move `x` to `/b/x` | move `x` to `/x` | `/x` (B later wins) | same-node move: winner B, loser A |
| 3 | rename `x`→`y` | set-content `x` | `/a/y` with B's content | none (independent fields) |
| 4 | create `/a/n` | create `/a/n` | two nodes; projected `/a/n` (smaller id, A's) and `/a/n~<B-short-id>` | name collision (1.5) |
| 5 | delete `a` | move `x` to `/b/x` | `/b/x` live, `a` in TRASH (Option A) | revived: node `x`, delete A, move B (informational, no loser) |
| 6 | delete `a` | move `a` under `b` | `/b/a/x` live (B later; Option A) | same-node-move: winner B, loser A |
| 7 | move `a` under `b` | delete `b` | `a`,`x` trashed with `b` (not live); no conflict under either option since nothing moves out of trash | none |
| 8 | move `a` under `b`, then (causally after) try to move `b` under `a` | — | second move rejected at authoring as a cycle (2.2); never enters the log; `/b/a/x` | none |
| 9 | delete `a` | (later, causally after seeing it) move `a` to `/` | `/a/x` live: explicit restore | none |
| 10 | move `x` to `/b/x`; B: move `x` to `/x`; C: move `x` to `/b/z` (all three concurrent) | (see A) | `/b/z` (C greatest wins) | same-node-move: winner C, loser A; winner C, loser B (2 conflicts, one per loser) |
| 11 | delete `b` | (causally after seeing it) move `x` into trashed `b` | `b`, `x` in TRASH subtree, not live; `/a/` live | none (move into trashed dir is allowed, 2.2) |
Row 8 shows cycle skips in 2.4 only arise from concurrency. Rows 5, 6, 9 cover move-vs-delete; row 1 covers cycles; rows 1, 2, 6, 10 show losing moves recorded as conflicts; row 10 covers 3+ concurrent moves; rows 7, 11 cover moves into a trashed directory.

## 3 Version model
Inputs: §1, §2, Architecture, Discussion #6, Issue #11. Labels as above. Notation: `deps*(o)` = transitive deps of `o`; `a ≺ b` iff `a ∈ deps*(b)` (causal order); `<` = the total order of 2.1 (extends `≺`).

### 3.1 Version identity
- **[decision-proposal]** A **version** is a *causally closed* op set `V`: `o ∈ V ⇒ deps(o) ⊆ V`. The empty set is the **genesis** version (state `S0`, 2.3). Only causally closed sets are versions; a replica's applied op set is always one, because ops are applied only after their deps (2.1).
- **[decision-proposal]** A version is **named by its frontier** `F(V) = {o ∈ V | no o' ∈ V with o ≺ o'}` (its maximal ops), written canonically as the list of OpIds sorted by `<`. `F(∅) = {}`. The frontier uniquely determines the version: `V = F(V) ∪ ⋃_{f ∈ F(V)} deps*(f)` (down-closure), since every op in a finite causally closed set is below some maximal op.
- Why frontier, not content hash, as the identity:
  - *Deterministic across replicas*: it depends only on the op set and OpIds, not on any byte encoding, so no canonical serialization (wire format, out of scope) is needed yet.
  - *Cheap*: size = number of concurrent heads (usually 1 to a few), updated in O(|deps|) per op; comparison needs only membership tests (3.2). A hash would need to be recomputed per version and cannot answer ancestor/concurrent questions by itself.
  - *Same shape as `deps`*: an op's `deps` is exactly the frontier of the author's version at authoring time (2.1), so "the version an op was made against" is already named this way.
  - Cost / limitation: a frontier names a version only relative to an op store that can resolve its OpIds; it does not detect a peer that reuses an OpId for different payloads (violating 2.6 #1).
- **[open question]** Optional integrity digest per version (e.g. hash over the canonical encoding of the op set, or a Merkle-DAG hash where each op hashes its payload and its deps' hashes). Useful against buggy/malicious peers and for fast sync equality checks. Depends on the wire format; decide with the sync model (section 4).
- **[decision-proposal]** Derived **version vector** `VV(V): ReplicaId → Counter`, `VV(V)[r] = max{c | (c, r) ∈ V}` (absent = 0). Because each op's deps include the author's current frontier, a replica's own ops form a causal chain; so a causally closed `V` contains, for each replica `r`, exactly the ops of `r` with `Counter ≤ VV(V)[r]`. Hence `VV` also determines `V` (given the store). It is a summary for sync, not the identity: its size grows with the number of replicas ever seen, while the frontier stays small. (Counters of one replica are not contiguous because of the Lamport rule, so `VV[r] = c` does not mean `c` ops.)

### 3.2 Comparison and merge
- **[decision-proposal]** Comparison is op-set inclusion. For versions `V1`, `V2`:
  - `equal` iff `V1 = V2` iff `F(V1) = F(V2)`;
  - `V1` is an **ancestor** of `V2` iff `V1 ⊊ V2` iff every `f ∈ F(V1)` is in `V2` and `F(V1) ≠ F(V2)`; `descendant` is the converse;
  - **concurrent** otherwise (neither contains the other).
  Equivalent test on vectors (under §2.6 #7): `V1 ⊆ V2` iff `VV(V1) ≤ VV(V2)` pointwise.
- **[decision-proposal]** **Merge** `V1 ⊔ V2 = V1 ∪ V2`. It is causally closed: if `o ∈ V1 ∪ V2`, then `o` is in some `Vi`, which is closed, so `deps(o) ⊆ Vi ⊆ V1 ∪ V2`. Its frontier is `F(V1 ⊔ V2) = max≺(F(V1) ∪ F(V2))` (drop any listed op that is below another listed op). Merging never creates an op: a merge is not recorded in the log. The next op authored on the merged version has `deps = F(V1 ⊔ V2)`, which is the git "merge commit" analogue.
- **[decision-proposal]** **Common ancestor** `V1 ⊓ V2 = V1 ∩ V2` is also causally closed (both are closed), and is the greatest common ancestor. It is the natural "what both sides already have" point for sync (section 4) and for showing a diff since the fork. Versions form a distributive lattice under ⊆, with ⊔ as join and ⊓ as meet.
- Merging versions needs no conflict resolution step at this level: all conflict handling is already in the deterministic fold (2.3–2.5), so the merged state is simply `State(V1 ∪ V2)`.

### 3.3 State, conflicts and projection as functions of a version
- **[decision-proposal]** `State(V) = fold(apply, S0, sort(V by <))` (2.3), `Conflicts(V)` = the derived conflict set of 2.4/2.5 evaluated on `V`, and `Projection(V) = project(State(V))` (1.5). They are defined only for causally closed `V`, so every rule that inspects "the state just before op `o`" sees all of `o`'s deps.
- **[decision-proposal]** Version-level convergence: `F(VA) = F(VB) ⇒ VA = VB ⇒ State(VA) = State(VB) ∧ Conflicts(VA) = Conflicts(VB) ∧ Projection(VA) = Projection(VB)`. This is the Architecture invariant `Ops(A)==Ops(B) ⇒ State(A)==State(B)` restated: two replicas with the same frontier show the same tree, the same conflicts and the same working tree, regardless of delivery order (2.6 #3).
- The converse does not hold: different versions may have equal states (e.g. a move followed by a move back). Version equality is history equality, not content equality.
- **[decision-proposal]** Any past version can be reconstructed from the log by down-closure of its frontier and re-folding. Checkout of an old version is therefore a pure computation; it does not need stored snapshots (a stored state cache is an optimization with the same spec).

### 3.4 Checkpoints and commits
- **[decision-proposal]** A **checkpoint** is an immutable label `{name, frontier, author, note?}` that refers to a version. It is metadata beside the op log, not an op: it never changes `State`, and adding or removing it never changes any version. Two checkpoints with the same frontier refer to the same version. (Analogue: a git tag pointing at a commit; here every version is a "commit" by construction.)
- **[decision-proposal]** A checkpoint is valid only if every OpId in its frontier is resolvable; a replica that lacks some of those ops treats it as pending until sync delivers them.
- **[decision-proposal]** *As implemented (#13, `crates/hub-core/src/checkpoint.rs`).* `Checkpoint { message, frontier, author: ReplicaId, note: Option }`; `frontier` is always stored canonical (`F(V)`, sorted by `<`), built from a version or from any resolvable id set (absorbed by down-closure; an unresolvable id is `Missing`, i.e. pending). The local list is insertion-ordered and allows duplicate messages and several labels per version. Property-tested: adding checkpoints leaves the op set, `State`, `Conflicts` and `Projection` unchanged, and `downclose(frontier)` returns the labelled version.
- **[decision-proposal]** *Version id encoding v0 (#13).* `id(V) = SHA-256("barocss-hub/version/v0\n" ‖ u64_be(|F|) ‖ for f in F(V) in < order: u64_be(f.counter) ‖ u128_be(f.replica))`. Defined for any frontier size, including genesis (`|F| = 0`). Shown as lowercase hex; the default short id is the first 8 digits. Replica- and delivery-order-independent because `F(V)` is.
- **[decision-proposal]** *Short-id resolution (#13).* A prefix resolves against a **version index**, not all versions (the version set of a store is exponential): genesis, the principal version `downclose({o})` of every op, plus explicitly added versions (checkpoints, heads, merge results). Prefix: 4 to 64 hex digits, case-insensitive; otherwise invalid. Result: unique match, not found, or ambiguous with the sorted list of matching full ids. Display lengthens the short id past 8 digits until it is unique in the index (git-style). An unindexed version must be named by its full id or a checkpoint.
- **[open question]** How checkpoint labels themselves replicate (a separate grow-only set, a LWW map from name to frontier, or ops in the log) and what happens when two replicas assign the same name to different frontiers. Belongs with the sync model.
- **[escalation]** Does the user see explicit "commits" (named groupings of ops), or only a continuous history with optional checkpoints? Options:
  - (A) *No user commits*: every op is history; users may create checkpoints (tags) on demand. Tradeoffs: simplest, matches the CRDT model and real-time editing, nothing to forget to commit; but history is fine-grained and noisy, and there is no natural unit for review, messages or revert.
  - (B) *Commits as checkpoints with a message*: the user "commits" by creating a checkpoint on the current frontier. Ops keep syncing continuously between commits. Tradeoffs: familiar git-like log with messages at little semantic cost (a checkpoint is metadata); but a commit does not group ops atomically, so other replicas may see and build on half-finished work, and "revert a commit" must be defined as inverse ops over the ops between two frontiers.
  - (C) *Commits as atomic transactions*: ops authored between "begin" and "commit" are published together and applied all-or-nothing (the Architecture pipeline's `Transaction` stage). Tradeoffs: clean units for review/revert and no half-finished states on peers; but it delays sharing (less real-time), needs a rule for concurrent transactions that partially conflict, and adds a buffering state per replica.
  Planner-side note (not a decision): A or B keep §2 unchanged; C adds a grouping concept to the op envelope.
- **[escalation]** Are version identities (frontiers / OpIds) shown to users (e.g. as short ids like git SHAs), or hidden behind checkpoint names and timestamps? Options: (A) show a short derived id: precise and copy-pasteable, but a frontier can have several OpIds, so the short form needs a defined encoding (and possibly the digest of 3.1); (B) hide them and show only checkpoints / relative times: friendlier, but users cannot refer to an arbitrary unlabelled version. Does not affect semantics.

### 3.5 Testable properties
1. **Closure**: every replica's applied op set is causally closed after every step of any delivery order (with buffering, 2.1).
2. **Frontier determines version**: for any version `V`, `downclose(F(V)) = V`; and `F(V1) = F(V2) ⇔ V1 = V2`. Property: random histories, compare sets.
3. **Frontier is an antichain**: no two ops in `F(V)` are causally related; the canonical list is sorted by `<` and has no duplicates.
4. **Merge laws**: `⊔` is commutative, associative and idempotent on versions, `V ⊔ ∅ = V`, and `V1 ⊔ V2` is causally closed. Same for `⊓`, plus absorption `V1 ⊔ (V1 ⊓ V2) = V1`.
5. **Merge frontier**: `F(V1 ⊔ V2) = max≺(F(V1) ∪ F(V2))` (computed from the frontiers alone equals the frontier of the union).
6. **Comparison consistent with inclusion**: `compare(V1, V2)` returns equal/ancestor/descendant/concurrent exactly as `V1 = V2`, `V1 ⊊ V2`, `V1 ⊋ V2`, neither; the frontier test, the vector test (`VV` pointwise ≤) and the set test agree. `V1` is an ancestor of `V1 ⊔ V2` or equal to it.
7. **Version vector determines version**: `VV(V1) = VV(V2) ⇔ V1 = V2` for causally closed sets (depends on each replica's ops forming a causal chain, 2.6 #7).
8. **Version-level convergence**: equal frontiers ⇒ equal `State`, `Conflicts` and `Projection`, for any two delivery orders (restates 2.6 #3).
9. **Checkpoints are inert**: adding or removing any checkpoint leaves every `State(V)` and every version unchanged.

### 3.6 Worked example (replicas A, B, C; ids written `(Counter, Replica)`)
Ops:
- `a1 = (1,A)` Create dir `/p`, deps `{}`.
- A sends `a1` to B and C. Then, concurrently:
  - A: `a2 = (2,A)` Move `p` → rename `/q`, deps `{a1}`.
  - B: `b1 = (2,B)` Create file `/p/f`, deps `{a1}`.
- C receives `a2` (not `b1`): `c1 = (3,C)` Create file `/q/g`, deps `{a2}`.

| Replica | Op set | Frontier | VV (A,B,C) | Projection |
|---|---|---|---|---|
| A | {a1, a2} | [(2,A)] | (2,0,0) | `/q/` |
| B | {a1, b1} | [(2,B)] | (1,2,0) | `/p/f` |
| C | {a1, a2, c1} | [(3,C)] | (2,0,3) | `/q/g` |

Comparisons: A's version is an **ancestor** of C's (`(2,A) ∈ V_C`). A vs B and B vs C are **concurrent**. Common ancestor of B and C: `{a1}`, frontier `[(1,A)]`.

Merge B ⊔ C: op set `{a1, a2, b1, c1}` (closed: each op's deps are inside). Frontier = `max≺([(2,B)] ∪ [(3,C)])` = `[(2,B), (3,C)]` (neither is below the other). VV `(2,2,3)`. State = fold in `<` order `a1 < a2 < b1 < c1`: `/q/f` and `/q/g` (B's file follows its parent's rename, since `f`'s parent is the NodeId `(1,A)`, not the path). No conflicts. Then merging A in changes nothing (`V_A ⊆ V_B ⊔ V_C`), so all three replicas reach frontier `[(2,B), (3,C)]` and projection `/q/f`, `/q/g`.
If B now authors `b2 = (4,B)` (e.g. edits `/q/f`), its deps are `[(2,B), (3,C)]`, and the frontier collapses to `[(4,B)]`.

### 3.7 Out of scope for v0 (open questions for the sync model, section 4)
- **[open question]** Wire format and canonical op encoding (needed for the digest in 3.1).
- **[open question]** Sync protocol: exchanging frontiers / version vectors, computing `V_remote \ V_local` from `⊓`, and buffering of ops with missing deps.
- **[open question]** Garbage collection and log compaction (needs causal stability: ops below every known replica's frontier); how old versions stay reconstructible (3.3) after compaction, e.g. via stored snapshots at checkpoints.
- **[open question]** Replication and conflict rules for checkpoint labels (3.4).
- **[open question]** Shallow/partial clones: a version whose down-closure is not fully present locally.
