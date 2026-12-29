# bsim

Deterministic simulator for distributed systems written in [Blood](https://github.com/anomalyco/blood) (`v0.0.25`).

It runs simulated Raft and WAL storage clusters in a single thread with injected network faults, disk crashes, and clock drift. Same seed, same execution—verified by a BLAKE3 trace hash and enforced at compile time (`caps: []`).

## Requirements

- Blood `0.0.25`
- LLVM (`clang` and `lld`; on Windows, `clang.exe`, `lld-link.exe`, and MSVC SDK)

## Build and Test

```bash
blood pkg fetch
blood check
blood lint
blood test

cd bsim-cli && blood build --release -o bsim
```

## CLI

```bash
# Run all 8 mutation tests
./bsim-cli/bsim mutants --seed 1 --trials 300

# Run a scenario and write a counterexample on failure (raft | raft-fig8 | wal)
./bsim-cli/bsim run raft --mutant m3 --seed 1 --trials 300 --max-steps 70 --out m3.bsim.json

# Replay a counterexample 100 times and check that every run produces the same hash
./bsim-cli/bsim replay m3.bsim.json --repeat 100

# Render a standalone HTML timeline
./bsim-cli/bsim report m3.bsim.json --out report.html
```

Exit codes: `0` pass, `1` bug found or replay mismatch, `2` bad arguments, `3` I/O or invalid trace file.

## Mutants

| Flag | Scenario | Bug |
|---|---|---|
| `m1` | `raft` | Missing directory fsync on vote file |
| `m2` | `raft-fig8` | Committing entries from older terms (5-node Figure 8) |
| `m3` | `raft` | Local read without quorum check |
| `m4` | `raft` | Applying an older snapshot |
| `m4b` | `raft` | Replying to write before majority replication |
| `m5` | `wal` | Missing directory fsync after checkpoint rename |
| `m6` | `wal` | Missing CRC32C check on recovery |
| `m7` | `wal` | Retrying fsync after EIO |

## Structure

- `bsim-core/` — discrete-event engine, virtual clock, per-node disk, partitions, HTML report
- `bsim-raft/` — Raft, ReadIndex, snapshots, safety checks, KV linearizability
- `bsim-wal/` — CRC32C WAL, atomic checkpoints, crash-cut sweep
- `bsim-cli/` — CLI entry point

## License

[MIT](./LICENSE)
