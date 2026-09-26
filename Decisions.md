# Decisions
Format: D-NNN title / context / decision / evidence / date.

## D-001 Move vs Delete: move revives
- **Context:** A node is deleted on one replica while it is concurrently moved on another (#4, Repository-Semantics §2.5).
- **Decision:** Option A. The concurrent move revives the node out of TRASH, and a conflict is recorded so the delete's intent stays visible. A delete that causally follows the move still wins, as usual.
- **Evidence:** The Kleppmann et al. move-op convergence proof carries over (Discussion #6). Option B (delete wins) loses that proof. A also fits "never silently discard concurrent intent".
- **Decided by:** human (2026-09-26), on the Planner's recommendation.
