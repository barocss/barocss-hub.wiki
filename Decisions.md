# Decisions
Format: D-NNN title / context / decision / evidence / date.

## D-001 Move vs Delete: move revives
- **Context:** A node is deleted on one replica while it is concurrently moved on another (#4, Repository-Semantics §2.5).
- **Decision:** Option A. The concurrent move revives the node out of TRASH, and a conflict is recorded so the delete's intent stays visible. A delete that causally follows the move still wins, as usual.
- **Evidence:** The Kleppmann et al. move-op convergence proof carries over (Discussion #6). Option B (delete wins) loses that proof. A also fits "never silently discard concurrent intent".
- **Decided by:** human (2026-09-26), on the Planner's recommendation.

## D-002 Suffix instability: user-chosen names win
- **Context:** Projection disambiguates name collisions as `name~shortid` (Repository-Semantics §1.5, #8/#9). A later sibling may take a name equal to an existing suffixed form.
- **Decision:** Option A. User-chosen names always win. The suffixed node falls back to the long form. Names matching the suffix pattern are not rejected.
- **Decided by:** human (2026-09-26), in the Hub Planner session.

## D-003 Name comparison: byte-exact
- **Context:** Whether projection should treat names that differ only in case or Unicode normalization as colliding.
- **Decision:** Option A. Projection compares names byte-exact. Case and Unicode-normalization clashes are handled at checkout time, per OS, in a future checkout Issue.
- **Decided by:** human (2026-09-26), in the Hub Planner session.

## D-004 User-facing commits: a commit is a named checkpoint
- **Context:** Version model v0 (#11, Repository-Semantics §3.4 and the §3.2 "merge commit" wording). Does barocss-hub have a user-facing commit concept, and what does it mean?
- **Decision:** Option B. A commit is a checkpoint with a message: a named label `{name/message, frontier, author, note}` on a version. Ops keep replicating live, and a commit does not make op groups atomic.
- **Rejected:** A (checkpoints only, no commit concept). C (commit = atomic transaction), which would require redesigning the op model.
- **Decided by:** human (2026-09-26), in the Hub Planner session.

## D-005 Version ids: frontier-based short ids
- **Context:** How versions are identified to users (#11, §3.4).
- **Decision:** Option A. Frontier-based version ids are shown to users as short ids, like git short SHAs, alongside checkpoint names.
- **Decided by:** human (2026-09-26), in the Hub Planner session.

## D-006 Checkpoint visibility: private by default
- **Context:** Sync model (#14, escalation E-1). Do checkpoints replicate to peers automatically?
- **Decision:** Option b. Checkpoints are private by default. Sharing needs an explicit publish step.
- **Decided by:** human (2026-09-26), in the Hub Compute session.

## D-007 Checkpoint immutability; movable refs are separate
- **Context:** Sync model (#14, escalation E-2). Can checkpoints be removed or renamed?
- **Decision:** Option c. Checkpoints themselves are never removed or renamed. Movable named refs (like branches) are added as a separate concept.
- **Decided by:** human (2026-09-26), in the Hub Compute session.

## D-008 Rejected ops are surfaced, naming the peer
- **Context:** Sync model (#14, escalation E-3). What happens to ops rejected on receipt and their causally stuck descendants?
- **Decision:** Option b. Rejected ops and their stuck descendants show a visible warning naming the peer.
- **Decided by:** human (2026-09-26), in the Hub Compute session.
