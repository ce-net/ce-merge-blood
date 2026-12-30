# `ce-merge-blood` (`cell:ce.merge@1.0.0`, `ce://merge`)

Pure Blood `0.0.26` reference engine and interactive studio implementing **`CE-PROTOCOL-MERGE-1.0`** — open multi-contributor conflict resolution, zero-squatting scoped namespace arbitration, deterministic 3-way CRDT / Merkle-DAG merges, and `CE-SCOPE-20` multi-network mesh federation bridges on `ce://`.

## Core Modules

- [docs/CE-PROTOCOL-MERGE-1.0.md](docs/CE-PROTOCOL-MERGE-1.0.md) — Open protocol specification (`MIT OR Apache-2.0`)
- [src/merge_core.blood](src/merge_core.blood) — Pure Blood `0.0.26` reference engine (zero external deps, BLAKE3 content addressing, fail-closed capability & scope enforcement)
- [src/merge_core_tests.blood](src/merge_core_tests.blood) — 12+ unit & adversarial VM tests (commutativity, idempotency, associativity, collision arbitration, conflict envelopes, `CE-SCOPE-20` firewall, attenuation, instant cascading revocation, 4 passkey locks)
- [main.blood](main.blood) — CLI self-check & deterministic receipt emitter
- [web/](web/) — Live `ce://merge` Interactive Conflict Resolution & Network Merge Studio (`TRANA-CAP-CONTENT-1.0` compliant)

## Verification (on an admitted Linux worker with Blood `0.0.26`)

```bash
blood check
blood lint
blood test --engine vm
```
