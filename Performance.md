# Performance

Status: **measurement** (Issue #27, 2026-09-28, develop d86ae3d, bench commit 77cb0dc on `hub/issue-27`), then **bottleneck #1 fixed** by Issue #28 (commit 59ff675 on `hub/issue-28`; see "After #28" below), then **bottleneck #2 fixed** by Issue #29 (commit da03f14 on `hub/issue-29`; see "After #29" below). The targets are the Planner defaults from #27 and the user has not confirmed them yet. Cells marked `~` are partial observations and cells marked `(extrapolated)` were not run.

## After #29: group-commit durability (2026-09-29)
One barrier per batch instead of one `F_FULLFSYNC` per blob, file and op; same durability contract ([[Repository-Semantics]] Appendix A.1). No on-disk format change. Same machine, release, `caffeinate -i`, per-command timeout 600 s. "Before" is develop fd8138f (#28 merged) rerun in the same session. "After" is `hub/issue-29` da03f14. Wall time in seconds.

| Case | Before | After | Speedup |
|---|---|---|---|
| 1k files: first record | 22.81 | 0.40 | 57x |
| 1k files: sync into empty repo | 23.37 | 0.40 | 58x |
| 1k files: checkout into empty dir | 6.32 | 0.35 | 18x |
| 10k files: first record | 222.68 | 3.71 | 60x |
| 10k files: sync into empty repo | 228.05 | 3.54 | 64x |
| 10k files: checkout into empty dir | 64.61 | 3.07 | 21x |
| 100k ops: sync into empty repo | 595.65 (just under the 600 s cap) | **5.21** | 114x |
| 100k ops: checkout into empty dir | 31.56 | 1.95 | 16x |
| 100k ops: bench build (5k files, then records) | 644 | 27 | 24x |

- **D-026 "sync after 1 week offline <= 1 min"**: 100k-op sync into an empty repo is 5.2 s, so it now meets the target at this size. 1M ops was not run.
- status/record at 100k ops read 0.9 s before and 1.1-1.2 s after. #29 does not touch those paths (no fsync on status), so this is run-to-run noise or replay cost, and it sits at the edge of the 1 s target. Bottleneck #1(c) (snapshot) is the remaining lever.
- Peak RSS is unchanged except 100k-op sync (604 → 580 MB).
- Linux has not been measured: per-file `fsync` there already includes a cache flush, so the gain will be smaller.

## After #28: O(n^2) evaluate/replay removed (2026-09-28)
Algorithm change only; observable semantics unchanged (equivalence proptest against the pre-#28 oracle, 1024 cases; golden vectors unchanged) and no on-disk format change. Same machine, release, `caffeinate -i`, per-command timeout 600 s. "Before" is develop 19d198f rerun in the same session (RSS reads higher than in the #27 table below; same binary, so the difference is run-to-run and memory-pressure noise).

What changed (`hub-core`):
- `tree::Causality`: per-op version vectors (pointwise max over deps, exact for any op set). A VV answer "a is before b" is trusted only for replicas whose own chain (§2.6 #7) holds, checked while building; for a replica that violates it, an exact pruned walk of the deps DAG is used. Replaces the materialized `causal_past` in `evaluate` and in the D-014 view refresh.
- `evaluate` no longer clones the whole state before every Move/Delete: the pre-delete parent is read during the fold, and the `Revived` ancestry check runs in a second fold only when a concurrent delete/move pair exists.
- `Replica::receive_all`: the view is refreshed once per batch (open replay, record, sync persist), and pending ops use a ready index instead of a scan per op (also in `SyncReplica`).

Wall s / peak RSS MB:

| command | 1k before | 1k after | 3k before | 3k after | 10k before | 10k after | 10k speedup / RSS |
|---|---|---|---|---|---|---|---|
| first record | 21.8 / 132 | 24.0 / 12 | 66.5 / 1137 | 70.1 / 35 | 250.9 / 5942 | 215.8 / 106 | fsync-bound |
| status (clean) | 0.14 / 135 | 0.04 / 12 | 1.30 / 1144 | 0.11 / 30 | **19.4 / 8281** | **0.26 / 98** | **75x / 84x** |
| status (1 edit) | 0.14 / 135 | 0.03 / 11 | 1.30 / 1145 | 0.06 / 30 | 19.0 / 10359 | 0.20 / 96 | 97x / 108x |
| record (1 edit) | 0.18 / 135 | 0.07 / 13 | 1.35 / 1147 | 0.12 / 35 | 18.8 / 10772 | 0.29 / 116 | 66x / 93x |
| log | 0.06 / 8 | 0.02 / 8 | 0.42 / 18 | 0.03 / 19 | 6.2 / 60 | 0.11 / 62 | 56x |
| sync into empty repo | 19.2 / 20 | 22.6 / 19 | 72.9 / 51 | 68.9 / 51 | 252.4 / 165 | 217.5 / 141 | fsync-bound |
| checkout into empty dir | 5.7 / 135 | 6.3 / 14 | 19.2 / 1145 | 18.3 / 35 | 88.0 / 8851 | 72.5 / 103 | fsync-bound, RSS 86x |

Scaling of `status (clean)` after #28: 0.04 → 0.11 → 0.26 s for 1k → 3k → 10k files (x3 and x3.3 files give x2.8 and x2.4 time): about linear. Before it was x9.3 and x15 (quadratic).

Ops axis (5k files, 256 B):

| command | 10,050 ops before | 10,050 ops after | 100,051 ops after |
|---|---|---|---|
| status (clean) | 3.98 / 3152 | 0.13 / 45 | **0.83 / 354** |
| status (1 edit) | 3.99 / 3152 | 0.08 / 41 | 0.84 / 353 |
| record (1 edit) | 4.09 / 3156 | 0.16 / 53 | 0.72 / 323 |
| log | 1.32 / 28 | 0.06 / 29 | 2.76 / 248 |
| sync into empty repo | 120.0 / 71 | 122.2 / 69 | **TIMEOUT > 600 s** (fsync-bound) |
| checkout into empty dir | 31.5 / 3153 | 32.3 / 46 | 31.9 / 338 (of the partial clone; not meaningful) |

The 100k-op log was built in 509 s (18 record rounds of 5k edits, slowest round 29 s; before #28 one such round took ~4-6 min at ~60k ops). 1M ops not run.

**Now dominant: bottleneck #2 (one `F_FULLFSYNC` per blob and per op).** First record, sync and checkout did not change (they were fsync-bound already; only their RSS dropped); sync of 100k ops times out. Not fixed here (separate Issue). Remaining CPU note: `evaluate`'s `Revived` pass still pairs each winning delete with each applied move (O(deletes x moves) cheap VV tests), and `log` at 100k ops (2.8 s) still replays; snapshots (1c) are separate.

## Machine
MacBook Pro `Mac15,11`, Apple M3 Max, 14 cores, 36 GB RAM, internal SSD (Apple Fabric), macOS 15.6.1, APFS, rustc 1.87.0, release build. Runs used `caffeinate -i`. Other factory sessions were active, so expect some I/O contention. The status-at-10k profile ran at the same time as a sync (under a shared lock).

## Targets (Planner default)
100k files, 10 GB, single files up to 1 GB; 1M ops; 100 replicas and 20 concurrent editors; `status` and `record` <= 1 s; sync after a week offline <= 1 min.

## Results (wall time s / peak RSS MB)

| command | 1k files (~2k ops) | 10k files (~20k ops) | 100k files | target | pass |
|---|---|---|---|---|---|
| init | 0.34 / 2 | 0.06 / 2 | 0.12 / 2 | - | ok |
| first record | 22.6 / 132 | 253.7 / 3825 | **TIMEOUT >300 s** | - | FAIL |
| status (clean) | 0.16 / 134 | **20.1 / 4187** | not run | <= 1 s | 1k ok, 10k FAIL |
| status (1 edit) | 0.14 / 134 | **19.8 / 6048** | not run | <= 1 s | 10k FAIL |
| record (1 edit) | 0.19 / 135 | **20.1 / 6280** | not run | <= 1 s | 10k FAIL |
| log | 0.06 / 7 | 6.4 / 57 | not run | - | 10k slow |
| sync into empty repo | 22.4 / 17 | 246.0 / 162 | not run | - | FAIL |
| checkout into empty dir | 6.5 / 135 | 80.6 / 3796 | not run | - | FAIL |

Ops axis (5k files, 256 B each, edits that dedup the blobs so only the op log grows):

| command | 10,050 ops | ~55-65k ops (`~` partial) | 100k ops | 1M ops |
|---|---|---|---|---|
| status (clean) | 5.5 / 1868 | - | not reached | not run |
| status (1 edit) | 4.8 / 2816 | - | | |
| record (1 edit) | 4.7 / 3156 | ~ one 5k-edit record round took about 4-6 min (from `ps` etime; partial observation) | **not reached**: axis stopped | extrapolated unusable |
| log | 1.6 / 29 | | | |
| sync into empty repo | 110.1 / 65 | | | |
| checkout into empty dir | 41.6 / 1941 | | | |

Sync of a delta (A and B share a 1k-file base, B makes K ops offline):

| K | sync | checkout after | target |
|---|---|---|---|
| 10 | 0.39 / 16 | 0.27 / 136 | ok |
| 1,000 | 5.96 / 22 | 7.46 / 293 | ok (<= 60 s) |
| 100,000 | not run (extrapolated: >= 100k fsyncs, about 10 min, plus O(n^2) replay) | | FAIL (extrapolated) |

Blobs (reduced to 150 MB, see scope cuts):

| shape | record | status | sync into empty | checkout |
|---|---|---|---|---|
| 1 x 150 MB | 0.92 / 152 | 0.37 / 152 | 1.87 / 452 | 0.50 / 152 |
| 150 x 1 MB | 3.66 / 18 | 0.02 / 6 | 5.33 / 447 | 1.55 / 157 |

Whole blobs are held in memory. RSS is about 1x the blob size for record and checkout, and about 3x for sync. Extrapolating, a single 1 GB file would need about 1 GB of RSS for record and about 3 GB for sync, with a wall time of about 6-12 s.

Watch idle (`--poll 100`, 30 s, 1k files): **9.9 % of one core**, 9.9 ms CPU per poll, RSS 29 MB. The poll walk is O(files). 10k files would be roughly 100 % of a core (extrapolated; not run).

Scenario runner (100-file base, 2 offline record rounds per replica, then sync passes until heads agree):

| run | passes | syncs | total sync | slowest sync | converged (head + tree) |
|---|---|---|---|---|---|
| R=2 ring | 1 | 2 | 0.75 s | 0.57 s | yes |
| R=2 star | 1 | 1 | 0.66 s | 0.59 s | yes |
| R=10 ring | 2 | 20 | 30.9 s | 2.71 s | yes (with conflicts) |
| R=10 star | 2 | 18 | 28.4 s | 2.64 s | yes (with conflicts) |
| R=50 | not run | | | | extrapolated from the 10k-file results |

Every run that was executed converged: the head ids matched and the checked-out tree hashes were identical.

## Scope cuts (user decision on 2026-09-28, relayed by the Mentor)
Once the bottlenecks were clear, the runs were cut to fit the time budget. The ops axis stopped during the 100k build (the run was killed while building) and 1M was not run. 100k files stopped at the record TIMEOUT. The delta runs used a 1k-file base and K <= 1000. Blobs were reduced to 150 MB instead of 1 GB. Watch was sampled for 30 s at 1k files only. Scenarios ran R = 2 and 10 only.

## Profiles (macOS `sample`, release binary)
- **first record, 1k files**: 70 % of samples are in `fcntl` (`F_FULLFSYNC` from `File::sync_all`) inside `Blobs::put`, which does a temp-file fsync plus a directory fsync per blob. Most of the rest is `open` and `rename`. `sync` and `checkout` show the same pattern: `Blobs::put`, `sync::persist` and `wd::apply` spend 60-70 % of their time in `fcntl`. There is also one `append_record` fsync per op.
- **status, 10k files**: `Replica::receive` self time is about 60 % and `causal_past` about 30 %, with BTree inserts and malloc making up the rest (profile taken while a sync held the shared lock).
- **status, 3k files (#27 Review rerun)**: `causal_past` is about 45-50 % of samples and is reached from **`tree::evaluate`** (the conflict derivation that status, record and sync run on every call), not only from `refresh_view`; `Replica::receive` is about 15 % (per-op `refresh_view`, whose fast-path check is itself an O(n) log scan).

## Bottlenecks, ranked

1. **Evaluate and open-time replay are O(n^2) in time and memory** (**fixed by #28**, see above). The primary O(n^2) memory source is **`tree::evaluate`'s `causal_past`** (the conflict derivation run by status, record and sync): it materializes a transitive predecessor set per op, Σ i = n^2/2 entries on a linear history (4-6 GB at 20k ops). Secondly, open replays the whole op log op by op (`Replica::receive`), calling `refresh_view` after every op; its fast-path check scans the whole log (O(n) per op), and it rebuilds `causal_past` too when some SetContent targets a non-live node. The pending scan was cheap during in-order replay. This is why status and record took 20 s at 10k files, and why 100k files and 1M ops were unreachable.
   Fixes: (a) batch `receive` so that it integrates everything and refreshes the view once per command; (b) replace the materialized `causal_past` with version vectors or Lamport and replica frontiers for concurrency tests, or compute it only for the ops that D-014 revive needs; (c) persist a snapshot or checkpointed projected state plus an index so that open does not replay history. Estimated impact: (a)+(b) take status at 10k from 20 s to under 1 s and memory from GB to tens of MB; (c) makes open O(recent ops).
2. **One durable `F_FULLFSYNC` per blob and per op** (**fixed by #29**, see above) (`blobs.rs` put: file plus directory fsync; `store.rs` `append_record`; `wd.rs` apply). The cost is about 10 ms per file, so first record, sync and checkout run at about 45 files/s, which is 250 s for 10k files and an estimated 40 min for 100k. Fix: group commit. Write all blobs and ops of a command, then fsync once (one blob-dir fsync and one log fsync per command), or use packfiles. The crash-safety invariants stay intact if the log fsync still comes after the blob fsyncs. Estimated impact: 10-100x on record, sync and checkout of many files.
3. **The watch poll walks the whole tree** (`watch.rs` `fingerprint`), which costs 10 % of a core at 1k files and grows linearly. Fixes: FSEvents or inotify (the `notify` crate, already weighed in the #25 module doc) with the poll kept as a fallback, and/or a longer default poll. Estimated impact: idle CPU close to 0.
4. **Whole-blob in-memory handling in sync** (RSS about 3x the blob size). Fix: stream blobs (copy file to file with a hashing reader). This matters for the 1 GB single-file target.
5. **`log` replays too** (6.4 s at 10k files). It only needs checkpoints, and would be fixed together with 1(c).

## Rerun
See `crates/hub-bench/README.md` on the branch: `cargo build --release`, then for example `caffeinate -i timeout -s KILL 1500 target/release/hub-bench files --root <dir> --n 1000,10000 --timeout 600`. The cases are `files`, `ops`, `delta`, `blobs`, `watch` and `scenario`. The bench is a separate binary with `test = false`, so it never runs under `cargo test`.
