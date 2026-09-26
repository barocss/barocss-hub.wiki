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
- **[decision-proposal]** **Merge** `V1 ⊔ V2 = V1 ∪ V2`. It is causally closed: if `o ∈ V1 ∪ V2`, then `o` is in some `Vi`, which is closed, so `deps(o) ⊆ Vi ⊆ V1 ∪ V2`. Its frontier is `F(V1 ⊔ V2) = max≺(F(V1) ∪ F(V2))` (drop any listed op that is below another listed op). Merging never creates an op: a merge is not recorded in the log. The next op authored on the merged version has `deps = F(V1 ⊔ V2)`; this is the only git "merge commit" analogue in the op model. Per [D-004](Decisions#d-004-user-facing-commits-a-commit-is-a-named-checkpoint), a user-facing commit is a checkpoint (3.4), not an op or a merge record.
- **[decision-proposal]** **Common ancestor** `V1 ⊓ V2 = V1 ∩ V2` is also causally closed (both are closed), and is the greatest common ancestor. It is the natural "what both sides already have" point for sync (section 4) and for showing a diff since the fork. Versions form a distributive lattice under ⊆, with ⊔ as join and ⊓ as meet.
- Merging versions needs no conflict resolution step at this level: all conflict handling is already in the deterministic fold (2.3–2.5), so the merged state is simply `State(V1 ∪ V2)`.

### 3.3 State, conflicts and projection as functions of a version
- **[decision-proposal]** `State(V) = fold(apply, S0, sort(V by <))` (2.3), `Conflicts(V)` = the derived conflict set of 2.4/2.5 evaluated on `V`, and `Projection(V) = project(State(V))` (1.5). They are defined only for causally closed `V`, so every rule that inspects "the state just before op `o`" sees all of `o`'s deps.
- **[decision-proposal]** Version-level convergence: `F(VA) = F(VB) ⇒ VA = VB ⇒ State(VA) = State(VB) ∧ Conflicts(VA) = Conflicts(VB) ∧ Projection(VA) = Projection(VB)`. This is the Architecture invariant `Ops(A)==Ops(B) ⇒ State(A)==State(B)` restated: two replicas with the same frontier show the same tree, the same conflicts and the same working tree, regardless of delivery order (2.6 #3).
- The converse does not hold: different versions may have equal states (e.g. a move followed by a move back). Version equality is history equality, not content equality.
- **[decision-proposal]** Any past version can be reconstructed from the log by down-closure of its frontier and re-folding. Checkout of an old version is therefore a pure computation; it does not need stored snapshots (a stored state cache is an optimization with the same spec).

### 3.4 Checkpoints and commits
- **[decided]** (user decisions 2026-09-26; [D-004](Decisions#d-004-user-facing-commits-a-commit-is-a-named-checkpoint), [D-005](Decisions#d-005-version-ids-frontier-based-short-ids)) **A commit is a checkpoint with a message, not an atomic transaction.** The user commits by creating a checkpoint on the current frontier; ops keep replicating live between commits, and a commit does not make a group of ops atomic. **Frontier-based short ids are shown to users** (like git short SHAs) alongside checkpoint messages, using the v0 encoding and resolution below. D-004's field "name/message" is the field `message` (code: `crates/hub-core/src/checkpoint.rs`, #13).
- **[decision-proposal]** A **checkpoint** is an immutable label `{message, frontier, author, note?}` that refers to a version. It is metadata beside the op log, not an op: it never changes `State`, and adding or removing it never changes any version. Two checkpoints with the same frontier refer to the same version. (Analogue: a git tag pointing at a commit; here every version is a "commit" by construction.)
- **[decision-proposal]** A checkpoint is valid only if every OpId in its frontier is resolvable; a replica that lacks some of those ops treats it as pending until sync delivers them.
- **[decision-proposal]** *As implemented (#13, `crates/hub-core/src/checkpoint.rs`).* `Checkpoint { message, frontier, author: ReplicaId, note: Option }`; `frontier` is always stored canonical (`F(V)`, sorted by `<`), built from a version or from any resolvable id set (absorbed by down-closure; an unresolvable id is `Missing`, i.e. pending). The local list is insertion-ordered and allows duplicate messages and several labels per version. Property-tested: adding checkpoints leaves the op set, `State`, `Conflicts` and `Projection` unchanged, and `downclose(frontier)` returns the labelled version.
- **[decision-proposal]** *Version id encoding v0 (#13).* `id(V) = SHA-256("barocss-hub/version/v0\n" ‖ u64_be(|F|) ‖ for f in F(V) in < order: u64_be(f.counter) ‖ u128_be(f.replica))`. Defined for any frontier size, including genesis (`|F| = 0`). Shown as lowercase hex; the default short id is the first 8 digits. Replica- and delivery-order-independent because `F(V)` is.
- **[decision-proposal]** *Short-id resolution (#13).* A prefix resolves against a **version index**, not all versions (the version set of a store is exponential): genesis, the principal version `downclose({o})` of every op, plus explicitly added versions (checkpoints, heads, merge results). Prefix: 4 to 64 hex digits, case-insensitive; otherwise invalid. Result: unique match, not found, or ambiguous with the sorted list of matching full ids. Display lengthens the short id past 8 digits until it is unique in the index (git-style). An unindexed version must be named by its full id or a checkpoint.
- **[decided]** ([D-006](Decisions#d-006-checkpoint-visibility-private-by-default)) **Checkpoints are private by default.** A new checkpoint is visible only on the replica that created it until the user explicitly publishes it.
- **[decided]** ([D-007](Decisions#d-007-checkpoint-immutability-movable-refs-are-separate)) **Checkpoints are immutable**: never removed, renamed or re-targeted. Anything movable is a ref (§3.8), a separate concept.
- **[decision-proposal]** *Publish state (#15).* Each checkpoint has a local visibility `private | published`. `publish(c)` moves it `private → published`; there is no inverse. Publishing does not change the record `{message, frontier, author, note}` (immutable, [D-007](Decisions#d-007-checkpoint-immutability-movable-refs-are-separate)); it only adds the record to the replicated published set (§4.6). Rationale for monotonic: once a record has been sent, a peer may have relayed it, so "unpublish" could not be enforced without tombstones, and D-007 already rules out removal. Publishing an already-published checkpoint is a no-op (idempotent). A checkpoint received from a peer is published by definition. Only a checkpoint whose frontier is resolvable locally (not pending) can be published.
- Code gap (not a contradiction): `Checkpoint` at develop (`crates/hub-core/src/checkpoint.rs`, field `message`) has no visibility field; the visibility is local state beside the record and is future work.
- **[resolved]** How checkpoint labels replicate: only published checkpoints, as a grow-only set (§4.6); same message on different frontiers is allowed. Movable names are refs (§3.8).
- **[resolved]** Multi-op short-id encoding (a frontier can hold several OpIds): resolved by the version id encoding v0 above (#13).

### 3.5 Testable properties
1. **Closure**: every replica's applied op set is causally closed after every step of any delivery order (with buffering, 2.1).
2. **Frontier determines version**: for any version `V`, `downclose(F(V)) = V`; and `F(V1) = F(V2) ⇔ V1 = V2`. Property: random histories, compare sets.
3. **Frontier is an antichain**: no two ops in `F(V)` are causally related; the canonical list is sorted by `<` and has no duplicates.
4. **Merge laws**: `⊔` is commutative, associative and idempotent on versions, `V ⊔ ∅ = V`, and `V1 ⊔ V2` is causally closed. Same for `⊓`, plus absorption `V1 ⊔ (V1 ⊓ V2) = V1`.
5. **Merge frontier**: `F(V1 ⊔ V2) = max≺(F(V1) ∪ F(V2))` (computed from the frontiers alone equals the frontier of the union).
6. **Comparison consistent with inclusion**: `compare(V1, V2)` returns equal/ancestor/descendant/concurrent exactly as `V1 = V2`, `V1 ⊊ V2`, `V1 ⊋ V2`, neither; the frontier test, the vector test (`VV` pointwise ≤) and the set test agree. `V1` is an ancestor of `V1 ⊔ V2` or equal to it.
7. **Version vector determines version**: `VV(V1) = VV(V2) ⇔ V1 = V2` for causally closed sets (depends on each replica's ops forming a causal chain, 2.6 #7).
8. **Version-level convergence**: equal frontiers ⇒ equal `State`, `Conflicts` and `Projection`, for any two delivery orders (restates 2.6 #3).
9. **Checkpoints are inert**: adding any checkpoint, publishing it, or moving any ref (§3.8) leaves every `State(V)` and every version unchanged.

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

### 3.7 Out of scope for v0 (open questions for the sync model, section 4; addressed in §4 as noted)
- **[open question]** Wire format and canonical op encoding (needed for the digest in 3.1).
- **[addressed in §4.2–4.4]** Sync protocol: exchanging frontiers / version vectors, computing `V_remote \ V_local` from `⊓`, and buffering of ops with missing deps.
- **[open question]** Garbage collection and log compaction (needs causal stability: ops below every known replica's frontier); how old versions stay reconstructible (3.3) after compaction, e.g. via stored snapshots at checkpoints.
- **[addressed in §4.6, §3.8, §4.11; E-1/E-2 decided, D-006/D-007]** Replication and conflict rules for checkpoint labels (3.4) and refs.
- **[open question]** Shallow/partial clones: a version whose down-closure is not fully present locally.

### 3.8 Refs (movable named pointers; [D-007](Decisions#d-007-checkpoint-immutability-movable-refs-are-separate)) (#15)
- **[decided]** ([D-007](Decisions#d-007-checkpoint-immutability-movable-refs-are-separate)) Refs are a separate concept from checkpoints. Checkpoints stay immutable; a ref is the thing that moves (like a git branch).
- **[decision-proposal]** **Identity**: a ref is identified by `(scope, name)`. `scope ∈ {local, published}`. A local ref exists only on one replica and never replicates; a published ref replicates to peers (§4.11). `name` is a non-empty UTF-8 string; no two refs of the same scope share a name on a replica. The local and published namespaces are separate (collision handling is escalated, E-8).
- **[decision-proposal]** **Target**: a version, stored as a canonical frontier `F(V)` (3.1). Pointing a ref "at a checkpoint" means copying that checkpoint's frontier; the ref does not hold the checkpoint record, so it stays valid whatever happens to checkpoints. Reasons: a frontier is already the version name (3.1), ids need no extra indirection, and D-005 short ids work unchanged. A target must be causally closed after down-closure; a received ref whose target is unresolvable is **pending** (like checkpoints, 3.4) and is shown at its last resolvable value or not at all.
- **[decision-proposal]** **Moves**: a ref changes only through a **move record** `Move { scope, name, target: [OpId], stamp: (Lamport, ReplicaId), supersedes: [stamp] }`. `stamp.Lamport = 1 + max(counter of every op in the local store, Lamport of every move record known locally)` and `ReplicaId` = the author, so stamps are unique and a move is ordered after every move and op its author has seen. `supersedes` = the stamps of the current **heads** of that ref known to the author (see §4.11). Creating a ref is its first move (`supersedes = []`). A ref's move records form a grow-only set; the ref's value is a pure function of that set (§4.11). A move never creates an op, never changes any version, `State`, `Conflicts` or `Projection` (3.5 #9), and never changes a checkpoint.
- **[decision-proposal]** A move may point anywhere: forward (descendant), backward (ancestor) or to a concurrent version. "Fast-forward only" is not enforced in v0 (a product choice, E-7).
- **[decision-proposal]** **Default scope**: a newly created ref is **local**, consistent with [D-006](Decisions#d-006-checkpoint-visibility-private-by-default); `publish(ref)` is monotonic like checkpoint publish: it copies all local move records of that name into the published move set, from then on moves of the published ref replicate. This follows D-006 by analogy; whether it should be the default is also escalated (E-5), since D-006 decides checkpoints only.
- **[open question]** Ref deletion: not defined in v0 (E-4). Without it, a published ref exists forever (its move set is grow-only).

## 4 Sync model
Inputs: §1–§3, [D-004](Decisions#d-004-user-facing-commits-a-commit-is-a-named-checkpoint), [D-005](Decisions#d-005-version-ids-frontier-based-short-ids), Issue #14, code on develop `ca593fb` (`tree::Replica`, `version.rs`, `checkpoint.rs`). Labels as above. Notation: `V_A` = the applied (causally closed) op set of replica A; `F_A = F(V_A)`; `K ⊆ V` means "known"; pending (buffered) ops are **not** part of `V_A`.

### 4.1 Goal and invariant
- **[decision-proposal]** A **sync session** between A and B is complete when both hold `V_A ⊔ V_B = V_A ∪ V_B` (3.2) as their applied op set, i.e. both report the frontier `max≺(F_A ∪ F_B)`. By 3.3 they then show the same `State`, `Conflicts`, `Projection` and version id (3.4).
- **[decision-proposal]** Sync only ever *adds* ops: `V_A` before ⊆ `V_A` after. No op is lost; duplicates are no-ops (2.6 #6), so an op received twice has effect once. Sync never authors ops and never creates merge records (3.2).
- **[decision-proposal]** Sync is transport-agnostic and one-directional per half: "pull from B" makes `V_A := V_A ∪ V_B`. A full sync is pull in both directions; the two halves are independent and may run concurrently or in either order.

### 4.2 Messages (abstract; fields only, no wire encoding)
- **[decision-proposal]**
  - `Have { frontier: [OpId], vv_hint: Option<VersionVector> }` — the requester's `F_A` (authoritative) and optionally `VV(V_A)` (hint only).
  - `Ops { ops: [Op], sender_frontier: [OpId], done: bool }` — a batch of ops sorted by `<`; may be split over several messages; `sender_frontier` = `F_B` at the start of the answer.
  - `Need { ids: [OpId] }` — ids the requester lacks (e.g. deps of buffered ops, or entries of `sender_frontier` still missing after a batch).
  - `Checkpoints { records: [Checkpoint] }` — published checkpoints only, see 4.6.
  - `RefMoves { moves: [Move] }` — move records of published refs, see 4.11.
- Pull from B: A → `Have`; B → `Ops…(done)`; A applies; if some id of `sender_frontier` is not in `V_A` (possible only if B's log grew or the answer was truncated), A sends `Need` or a fresh `Have` (4.4). Then `Checkpoints` and `RefMoves` in either direction.

### 4.3 Delta computation (frontier authoritative, VV a hint)
- **[decision-proposal]** B computes the **known-to-A set** `K = downclose(F_A ∩ V_B)` — only frontier ids B can resolve. Because `V_A` is causally closed, `K ⊆ V_A`. B sends `Δ = V_B \ K` in `<` order. Then `V_A ∪ Δ ⊇ V_B`, so one answer always suffices for completeness.
- `Δ` may contain ops A already has (when some of A's frontier ops are unknown to B, their down-closure cannot be subtracted). This is only redundancy, removed by idempotence. **[open question]** Reducing it: a multi-round ancestor search (A lists older ids, like git's `have` negotiation), or a digest per version (3.1), once the wire format exists.
- **[decision-proposal]** `Δ` is causally closed *relative to* `V_A`: every dep of an op in `Δ` is in `K ⊆ V_A` or earlier in `Δ` (since `<` extends `≺`, 2.1). So A never has to buffer ops from a single well-behaved sender.
- **[decision-proposal]** **Stale or wrong VV hint (2.6 #7).** The `vv_hint` must never be used to *exclude* ops from `Δ` beyond `K`. It may only be used for estimates (expected delta size, progress bars, a fast "possibly up to date" pre-check that is then confirmed by the frontier). Reason: a hint that is *lower* than the truth (stale, from an earlier session) only causes redundant sends, but a hint that is *higher* or does not determine the version (a peer whose ops violate the own-chain rule, 2.6 #7, where `VV[r] = c` does not imply all of `r`'s ops `≤ c` are present, or a buggy peer) would make B skip ops A lacks, i.e. op loss. `version::from_vv` / `compare_vv` are meaningful only when `own_chain_ok` holds (3.1), which a peer cannot prove.
  - **[open question]** An optimization that uses the VV to exclude ops when both peers attest own-chain validity (e.g. after a digest check). Not in v0.

### 4.4 Partial and interrupted sync
- **[decision-proposal]** The receiver applies ops one at a time in arrival order through the causal buffer (2.1; code: `Replica::receive`, which dedups by id and holds ops with missing deps in `pending`). Its applied set is causally closed after every step (3.5 #1), so an interruption at any point leaves A at a **valid version**: `V_A_old ∪ P` where `P` is a `<`-prefix of `Δ` (closed by 4.3) plus whatever buffered ops became ready.
- **[decision-proposal]** A advertises only its applied frontier, never pending ops. Buffered ops may be kept or dropped after an interruption; either way correctness is unaffected because they are not part of `V_A`.
- **[decision-proposal]** Resume = start a new session with the current `Have`. No session state is needed: `K` is recomputed from the new frontier, so already-delivered ops are skipped (or resent redundantly) and nothing is missed. Persisting an op to the store before acknowledging it is the durability boundary; the exact unit (per op / per batch) is an implementation choice.
- **[decision-proposal]** Ops arriving from several peers or relayed out of order are buffered until their deps arrive; A sends `Need { ids }` for missing deps of buffered ops. **[open question]** Buffer bound and eviction policy for ops whose deps never arrive.

### 4.5 Validation hooks: reject vs buffer vs record
| Check | Where | Result | Why |
|---|---|---|---|
| Malformed / undecodable message or op | on receive | **reject** (drop, report peer) | no op identity to reason about; wire format is out of scope |
| Unknown deps | on receive | **buffer** in `pending` (2.1), request with `Need` | causal delivery |
| Duplicate id, same payload | on receive | **no-op** (2.6 #6) | idempotence |
| Duplicate id, different payload (violates 2.6 #1) | on receive | local measure only: keep the first, reject the newcomer; flag peer | **[open question]** equivocation; not convergent in v0, see note below |
| Lamport violation `d ∈ deps(o)` but not `d < o` (2.6 #2) | when `o` leaves the buffer (deps present) | **reject** `o` **[decision-proposal]** | `<` would not extend `≺`; every replica computes the same verdict from `o` and its deps alone |
| Own-chain violation (2.6 #7) | — | **accept** | 2.6 #7 decision: VV is only a hint |
| Semantically invalid op (2.2: reserved ids, unknown node, bad name, File parent, …) | at evaluation | **accept into the log**, no-op + `invalid-op` conflict | must be deterministic on every replica; rejecting would make replicas diverge depending on which ones saw it |
| Cycle move | at evaluation | accept; `cycle` conflict (2.4) | depends on position in `<` |
- **[decision-proposal]** Rejection is allowed only for checks that depend on the op and its deps alone (context-free), so all honest replicas reject the same ops. Descendants of a rejected op stay permanently pending (their deps can never be satisfied) and are never applied.
- **[decided]** ([D-008](Decisions#d-008-rejected-ops-are-surfaced-naming-the-peer)) Rejected ops and their stuck descendants produce a **visible warning naming the peer**.
- **[decision-proposal]** *Warning contents (#15).* One warning per (peer, rejected op): `RejectWarning { peer: peer identity the op was received from (transport-level; ReplicaId of the op author shown too if decodable), rejected: OpId (absent for a malformed message with no decodable id), reason: malformed | lamport-violation | equivocation, detail: short text (e.g. the dep `d` with `d ≮ o`, or both payload digests), stuck: [OpId] = pending ops with the rejected op in their deps* (grows as more such ops arrive), first_seen: local time }`. Reason `equivocation` uses the keep-first local measure above; the warning names the peer that sent the second payload.
- **[decision-proposal]** The warning is **local**: it is not an op, not a checkpoint or ref, not part of any version, and not replicated. Each replica derives its own warnings from what it received (another replica may never see the bad op). It does not block sync with that peer (option c of E-3 was not chosen); other ops from that peer keep applying. Stuck descendants are kept out of `V_A` and are not advertised (4.4). Dismissing a warning is a local UI action and does not re-admit the op.
- **[open question]** Retention of stuck ops and warnings (bounded with the buffer, 4.4).
- **[open question]** Equivocation (the same OpId sent with different payloads) cannot be resolved convergently in v0. Keep-first is order-dependent: replicas that received different payloads first end with the same frontier and version id but different State, which breaks the context-free rule above. Keep-first is therefore only a local measure, not a convergence guarantee. The offending peer is flagged and surfaced as a visible warning naming the peer ([D-008](Decisions#d-008-rejected-ops-are-surfaced-naming-the-peer)). Detection requires a content digest per op/version (3.1, 4.10); without one, a replica that never sees both payloads cannot detect equivocation at all. A convergent resolution is future work.
- Note (code gap, not a contradiction): `Replica::receive` at `ca593fb` dedups by id without comparing payloads and does not check Lamport consistency; implementing the two rejects above is future work.
- **[open question]** Authentication and authorization (who may send which ops, signed ops, per-path permissions) are out of scope for v0.

### 4.6 Checkpoint replication
- **[decided]** ([D-006](Decisions#d-006-checkpoint-visibility-private-by-default)) Only **published** checkpoints (3.4) replicate; a private checkpoint is never sent, listed in `Checkpoints`, or relayed.
- **[decision-proposal]** Published checkpoints replicate **separately from the op log**, as a **grow-only set** of immutable records, exchanged after ops in the same session (`Checkpoints` message). The set union is commutative, associative and idempotent, so it converges like ops do, and it never touches any version (3.5 #9). A record's identity is the whole record `{message, frontier, author, note}` (a content hash once a wire format exists); duplicates collapse.
- **[decision-proposal]** Messages are **not unique keys**: two checkpoints with the same message on different frontiers both survive (this matches the local list at `ca593fb`, which allows duplicate messages and several labels per version). No last-writer-wins on names in v0; LWW would need a clock for labels and silently drops one user's label, conflicting with "never silently drop concurrent intent" (Architecture).
- **[decision-proposal]** A sender sends only checkpoints whose frontier is in its own `V` (so after the op half, the receiver can resolve them); a received checkpoint whose frontier is not resolvable is kept **pending** (3.4) until sync delivers the ops, and is not shown as a valid version label.
- **[decision-proposal]** A replica that receives a record it also holds as private marks its own copy published (identical record = same identity). The published set on a replica is `own published ∪ received`; publishing is monotonic, so the set only grows.
- Alternatives considered: (a) checkpoints as ops in the log — gives causal order and history for labels but makes metadata part of versions, contradicting "adding a checkpoint never changes any version" (3.4, D-004); (b) LWW map name → frontier — now covered by refs (3.8, 4.11), not checkpoints ([D-007](Decisions#d-007-checkpoint-immutability-movable-refs-are-separate)).
- E-1, E-2 are decided ([D-006](Decisions#d-006-checkpoint-visibility-private-by-default), [D-007](Decisions#d-007-checkpoint-immutability-movable-refs-are-separate)); see 4.9.

### 4.7 Testable properties
Properties 1-10 assume no equivocation (4.5); with equivocating peers, v0 guarantees only same op-id set and frontier, not same State.
1. **Sync reaches the join**: for random histories, after `sync(A,B)` both applied sets equal `V_A ∪ V_B` and both frontiers equal `max≺(F_A ∪ F_B)`.
2. **Monotone, no loss**: every op in `V_A` before sync is in `V_A` after; every op in `V_B` is in `V_A` after a complete pull.
3. **Idempotent**: `sync(A,B); sync(A,B)` = `sync(A,B)`; the second session applies zero new ops.
4. **Commutative / order-independent**: `sync(A,B)` = `sync(B,A)`; for three replicas, any sequence of pairwise syncs that connects all of them (and is then closed with enough rounds) ends at `V_A ∪ V_B ∪ V_C` on all, with the same frontier and version id.
5. **Delta closure**: every `<`-prefix of `Δ` united with `V_A` is causally closed (so the receiver never buffers from one honest sender).
6. **Interruption safety**: cutting the op stream after any `k` ops leaves A at a causally closed version `⊆ V_A ∪ V_B`; a subsequent full sync reaches property 1.
7. **Stale/wrong VV hint never loses ops**: for any `vv_hint` (random, stale, too high, or taken from a store violating 2.6 #7), the resulting `V_A` equals property 1's result. (Generator: histories with deliberate own-chain violations, as in test `own_chain_violation_is_detected`.)
8. **Duplicates and reordering**: delivering `Δ` duplicated and shuffled through the buffer yields the same `V_A` and `pending_len() = 0` at the end.
9. **Semantically invalid ops replicate**: an op that is `invalid-op` (2.2) arrives on every replica and produces the same `invalid-op` conflict everywhere.
10. **Checkpoint convergence**: after checkpoint exchange, both replicas hold the same *published* checkpoint set (union); pending status depends only on the local op set; checkpoint exchange changes no version.
11. **Private never leaks**: for any history and any sync schedule (including relays through third replicas), a checkpoint or ref that its author never published never appears on any other replica.
12. **Publish is idempotent and monotonic**: `publish(c); publish(c)` = `publish(c)`; no operation returns a published checkpoint or ref to private, and a replica's published set never shrinks.
13. **Ref convergence**: for random concurrent moves of one published ref on n replicas and any sync order, after all move sets are exchanged every replica computes the same value (target) and the same head set / `ref-move` conflict.
14. **Refs are inert**: creating, moving or publishing a ref leaves the op set, every version, `State`, `Conflicts` and `Projection` unchanged (extends 3.5 #9).
15. **Ref targets are versions**: every non-pending ref value down-closes to a causally closed op set present locally; a pending ref never shows an unresolvable target.
16. **No silent drop of ref moves**: every move record is in the move set on every replica after exchange; a move that loses the LWW pick is either superseded by a later move whose author saw it, or appears in the ref's `ref-move` conflict heads.
17. **Stamp order extends causality**: if move `m2`'s author knew move `m1` (or `m1 ∈ supersedes(m2)`), then `stamp(m1) < stamp(m2)`.
18. **Warnings are local**: a `RejectWarning` never appears in any message; syncing with a replica that has warnings changes neither side's warnings.

### 4.8 Worked example (continues 3.6; replica ids A=1, B=2, C=3)
Start: `V_A = {a1,a2}` F `[(2,A)]`; `V_B = {a1,b1}` F `[(2,B)]`; `V_C = {a1,a2,c1}` F `[(3,C)]`.

**Order 1: A↔B, then B↔C, then C↔A.**
- A↔B (the two halves run concurrently), pull A←B: A sends `Have{[(2,A)], vv_hint=(2,0,0)}`. `(2,A) ∉ V_B`, so `K = ∅` and `Δ = [a1, b1]`; `a1` is a duplicate no-op at A. Pull B←A: `K = ∅`, `Δ = [a1, a2]`. Now `V_A = V_B = {a1,a2,b1}`, F `[(2,A),(2,B)]` (short id `aadfb58d`).
- B↔C, pull C←B: C's frontier `[(3,C)]` unknown to B, `K = ∅`, `Δ = [a1,a2,b1]` (a1, a2 redundant). Pull B←C (halves run sequentially): B sends `Have{[(2,A),(2,B)]}`; C now holds both, `K = {a1,a2,b1}`, `Δ = [c1]`. Both: `{a1,a2,b1,c1}`, F `[(2,B),(3,C)]`.
- C↔A: pull A←C: `K = downclose({(2,A),(2,B)}) = {a1,a2,b1}`, `Δ = [c1]`. Pull C←A: `K = V_A`, `Δ = ∅`.

**Order 2: B↔C, then A↔C (A↔B not needed).**
- B↔C: pull C←B: `K = ∅`, `Δ = [a1,b1]` → C `{a1,a2,b1,c1}`; pull B←C: B sends `Have{[(2,B)]}`; C now holds `b1`, `K = {a1,b1}`, `Δ = [a2, c1]`. (Had the halves run concurrently, C might not yet resolve `(2,B)`: `K = ∅`, `Δ = [a1,a2,c1]`, same result with one redundant op.) Both: `{a1,a2,b1,c1}`.
- A↔C: pull A←C: `K = downclose({(2,A)}) = {a1,a2}`, `Δ = [b1, c1]`; pull C←A: `Δ = ∅`.

**Result (both orders):** every replica holds `{a1,a2,b1,c1}`, frontier `[(2,B),(3,C)]`, VV `(2,2,3)`, projection `/q/f`, `/q/g`, no conflicts (3.6), version id `ac652fa3bae659478269f983eb34f25b5ba1b4f3d6e169d773147e4c4fea5003`, short id **`ac652fa3`** (encoding v0, 3.4; computed with a Python encoder of the formula; that encoder reproduces the `GOLDEN_ONE` vector from `tests/checkpoint.rs`).

**Stale hint variant:** in Order 2, A sends `vv_hint = (1,0,0)` from an old session instead of `(2,0,0)`. B/C ignore it for exclusion; `K` comes from the frontier `[(2,A)]`, so `Δ` is unchanged. A deliberately *too high* hint `(2,2,3)` would, if trusted, make C send nothing and A would miss `b1`, `c1` — which is why 4.3 forbids hint-based exclusion.

**Interruption variant:** in Order 2, pull A←C is cut after `b1`. `V_A = {a1,a2,b1}` (closed; F `[(2,A),(2,B)]`). Resume: new `Have{[(2,A),(2,B)]}`, `K = {a1,a2,b1}`, `Δ = [c1]`. Same result.

**Checkpoints:** if B labelled `[(2,B)]` "draft" and C labelled `[(3,C)]` "draft" and both **published** them, after sync all replicas hold both records (same message, two versions); neither is dropped (4.6). Had C not published its label, only B's would appear on A and B.

**Concurrent ref move (two replicas, #15).** Replicas A=1, B=2 only, ops as in 3.6 without C: `a1=(1,A)`, then concurrently `a2=(2,A)` at A and `b1=(2,B)` at B.
1. After `a1` synced, A creates ref `main` → `[(1,A)]`: move `m0 = {published, main, [(1,A)], stamp (2,A), supersedes []}` (Lamport = 1 + max(1) = 2), and publishes it; B receives `m0`. Heads `{m0}`, value `[(1,A)]` on both.
2. Concurrently (no sync): A authors `a2`, then moves `main` → `[(2,A)]`: `mA`, stamp `(3,A)` (1 + max(op counter 2, move 2)), supersedes `[(2,A)]`. B authors `b1`, then moves `main` → `[(2,B)]`: `mB`, stamp `(3,B)`, supersedes `[(2,A)]`.
3. Sync A↔B (ops, then `RefMoves`). Both hold ops `{a1,a2,b1}` and moves `{m0, mA, mB}`. Superseded: `m0`. Heads: `{mA, mB}`. Value: the head with the greatest stamp; `(3,A) < (3,B)` (equal Lamport, replica 1 < 2), so `main = [(2,B)]` on **both** replicas regardless of which side received first. Both derive the conflict `ref-move(main, heads [mA → [(2,A)], mB → [(2,B)]])`; A's move is not lost, it is visible as the losing head. State is unchanged by all of this: each replica still shows `State({a1,a2,b1})`.
4. Resolution: A moves `main` → the merge `[(2,A),(2,B)]`: `mR`, stamp `(4,A)`, supersedes `[(3,A),(3,B)]`. After sync, heads `{mR}`, no conflict, `main = [(2,A),(2,B)]` (short id `aadfb58d`, 4.8) on both.
Variant: if B had synced `mA` before moving, `mB` would supersede `(3,A)`, get stamp `(4,B)`, and there would be a single head (no conflict): a sequential move, not a concurrent one.

### 4.9 Escalations
Decided (user, 2026-09-26; no longer open):
- **[decided] E-1** → [D-006](Decisions#d-006-checkpoint-visibility-private-by-default): option (b), checkpoints are private by default with an explicit publish (3.4, 4.6).
- **[decided] E-2** → [D-007](Decisions#d-007-checkpoint-immutability-movable-refs-are-separate): option (c), checkpoints are immutable; movable named refs are a separate concept (3.8, 4.11).
- **[decided] E-3** → [D-008](Decisions#d-008-rejected-ops-are-surfaced-naming-the-peer): option (b), visible warning naming the peer (4.5).

Open (new product choices from #15; not decided here):
- **[escalation] E-4 Can a ref be deleted?** (a) Never (simplest; stale names accumulate). (b) Delete as a special move `target = none` under the same LWW rule (a concurrent move can resurrect it, or lose to it, by stamp; convergent; name can be reused later). (c) Tombstone that permanently retires the name (2P-set; no resurrection, but a name can never be reused and a concurrent move is always overridden). Tradeoff: tidiness vs. surprise resurrection vs. permanent name loss.
- **[escalation] E-5 Are new refs local or published by default?** (a) Local, explicit publish (the §3.8 proposal, mirrors D-006; extra step, "my branch isn't on my other device"). (b) Published by default (git-remote-like sharing; WIP branch names leak, and a published ref cannot be withdrawn). (c) Per-repo setting (flexible; more state/UI).
- **[escalation] E-6 How is a `ref-move` conflict shown?** (a) Only as the LWW value, conflict visible on request. (b) Visible marker on the ref listing both heads until someone moves the ref again (the §4.11 data supports it). (c) Block further moves until resolved. Tradeoff: noise vs. awareness vs. friction. The data model keeps the heads in every option, so this is UI only.
- **[escalation] E-7 Are ref moves restricted?** (a) Any target (§3.8 proposal). (b) Fast-forward only for published refs, others need a "force" flag (git-like safety; a concurrent version can then only be reached by moving to a merge). (c) Per-ref protection setting.
- **[escalation] E-8 Local and published ref with the same name.** (a) Separate namespaces, shown qualified (e.g. `main` vs `published/main`, git-like). (b) Publishing a local ref of the same name as an existing published ref is a move of the published ref. (c) Refuse publish on collision.

### 4.10 Out of scope for v0 (open questions for later sections)
- **[open question]** Wire format and canonical op encoding; per-version integrity digest (3.1).
- **[open question]** Transport (HTTP, git remote helper, p2p), discovery, concurrency of sessions.
- **[open question]** GC / log compaction and causal stability (3.7).
- **[open question]** Partial / shallow clones (sync of a subtree or of history after a checkpoint).
- **[open question]** Access control, authentication, signed ops (4.5).
- **[open question]** Delta redundancy reduction (4.3) and buffer bounds (4.4).

### 4.11 Ref replication (#15)
- **[decision-proposal]** Only published refs replicate ([D-006](Decisions#d-006-checkpoint-visibility-private-by-default) applied by analogy, E-5). For each published ref name, replicas exchange the **grow-only set of move records** (`RefMoves`, 4.2), after ops, in the same session as checkpoints. Union is commutative, associative, idempotent, so every replica with the same move set has the same input. A sender sends only moves whose target is in its own `V`; a received move with an unresolvable target is kept and treated as pending for value selection (below) until the ops arrive.
- **[decision-proposal]** **Concurrent-move rule: LWW by stamp over the heads, with a derived conflict record.** For ref `n` with resolvable move set `M`:
  - `heads(M) = { m ∈ M | no m' ∈ M with stamp(m) ∈ supersedes(m') }`;
  - `value(n) = target(m*)` where `m*` = the head with the greatest `stamp` (Lamport first, then ReplicaId; unique because stamps are unique);
  - if `|heads| > 1`, the replica derives a `ref-move` conflict `{ ref: n, heads: [(stamp, author, target)] }` sorted by stamp. It is derived state (like 2.4 conflicts), so it is identical on every replica with the same `M`, and it disappears when a later move supersedes all heads.
  All of this is a pure function of `M`, hence deterministic and convergent (4.7 #13).
- **[decision-proposal]** A pending move (target unresolvable) is excluded entirely from `M`, both for superseding and for the value, so the value is a function of resolvable state only. Once all ops arrive (4.7 #1) every replica has the same `M`.
- Why this rule (justification): it gives one usable value per ref at all times (a checkout target always exists), it is convergent without coordination, and it satisfies Architecture's "never silently drop concurrent intent" because the losing move stays in the set and is surfaced through the conflict heads (as [D-007](Decisions#d-007-checkpoint-immutability-movable-refs-are-separate)'s escalation text anticipated: "concurrent moves pick one winner and must surface a conflict"). The Lamport part makes a move authored after seeing another one win over it (4.7 #17), so the common sequential case behaves like "last move wins".
- Alternatives considered:
  - (a) **Plain LWW by (Lamport, replica), no conflict record**: simplest, but silently discards a concurrent move; rejected per Architecture.
  - (b) **Multi-value register (all heads, no winner)**: never hides intent, but a ref has no single target until a user resolves it, so "checkout main" becomes ambiguous; the chosen rule keeps these heads anyway, so (b) is (chosen rule minus the pick).
  - (c) **Auto-merge the heads' targets (`⊔` of versions, 3.2)**: always a single, lossless value, but it points the ref at a version nobody chose, and backward moves (resets) would be undone by merging; surprising.
  - (d) **Moves as ops in the op log**: gets causal order for free, but makes ref moves part of versions, contradicting 3.5 #9 and D-004's "metadata beside the log".
  - (e) **Wall-clock LWW**: not deterministic under clock skew; rejected.
- Consistency: stamps use the same (Counter, ReplicaId) tie-break as the op order `<` (2.1); ref values are frontiers, so D-005 short ids and version ids (3.4) apply unchanged; equivocation caveats of 4.5 apply to targets (a target frontier names the same ids everywhere, but with an equivocating peer not necessarily the same State).
