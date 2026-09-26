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
