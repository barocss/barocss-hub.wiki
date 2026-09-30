# barocss-hub
A CRDT-native source-control system: edit → operation → synchronize → converge.

Pages: [[Vision]] · [[Architecture]] · [[Repository-Semantics]] · [[Decisions]] · [[Factory-Operations]] · [[Migration-Path]]

Validation command: `cargo test --workspace`

- [[Performance]]: scale benchmark results and bottlenecks (#27)
- [[CLI-JSON]]: `--json` output schema 1 for tools and the VS Code extension (#37)
- [[Remote-Sync]]: Repository-Semantics §5, remote transport (SSH first) and wire protocol v1 (#42)
