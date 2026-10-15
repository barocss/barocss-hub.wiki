# barocss-hub
A CRDT-native source-control system: edit → operation → synchronize → converge.

Pages: [[Vision]] · [[Architecture]] · [[Repository-Semantics]] · [[Decisions]] · [[Factory-Operations]] · [[Migration-Path]]

Validation command: `cargo test --workspace`

- [[Performance]]: scale benchmark results and bottlenecks (#27)
- [[CLI-JSON]]: `--json` output schema 1 for tools and the VS Code extension (#37)
- [[Online-First]]: Repository-Semantics §6, direction B (D-048): authoritative server, thin clients, live write path, API for agents (#47)
- [[Remote-Sync]]: Repository-Semantics §5, remote transport (SSH first) and wire protocol v1 (#42)
- [[Text-CRDT]]: Repository-Semantics §7, text content CRDT (FugueMax, line-level first; #48)
