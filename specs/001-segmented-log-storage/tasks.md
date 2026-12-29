# Tasks: 001-segmented-log-storage

> Status: Draft (SDD) | Nenhuma implementação iniciada

## Core Engine (First ~8h Priority)
- [ ] **T01 — Framing & CRC32:** Define binary record format, implement CRC32 checksum, encode/decode functions, and unit/property tests.
- [ ] **T02 — Sequential Writer & Reader:** Implement buffered append-only writer with batched `fsync` configuration and offset-validated reader.
- [ ] **T03 — Segment Lifecycle (`.log`):** Implement base-offset segment naming, open/append/read/close, and active segment tracking.
- [ ] **T04 — Sparse Index (`.index`):** Implement fixed-width sparse index writer, sampling interval, binary search lookup, and bounded-memory reads.
- [ ] **T05 — Byte-Level Crash Recovery:** Implement startup verification, exact last-valid-prefix truncation on `.log`, and synchronized `.index` truncation/rebuild.
- [ ] **T06 — Safe Segment Rotation:** Implement size-based rotation keeping sealed segments safely readable for concurrent readers.

## Mandatory Proof Gates
- [ ] **G1 — Byte-Level Fault-Injection Recovery:** Truncate/corrupt at every single byte offset of a record (header, CRC32, payload) and assert deterministic recovery to the exact last valid prefix with zero corruption.
- [ ] **G2 — Sparse Index Scale & Lookup:** Populate 1,000,000+ records across multiple segments and prove binary search resolves any logical offset in < 1ms (p99) with strictly bounded memory.
- [ ] **G3 — Write Throughput & `fsync` Benchmarks:** Demonstrate >= 50,000 records/sec sequential writes (256B–1KB payloads) in buffered mode, plus deterministic batched `fsync` benchmarks.
- [ ] **G4 — Safe Readers Under Rotation:** Prove concurrent readers remain consistent and error-free during active segment rotation.

## Later Milestones (Post-Core)
- [ ] **M2 — Topics:** Multi-topic log isolation and directory layout.
- [ ] **M3 — Consumer Groups & Heartbeats:** Offset commits, polling, and member heartbeats.
- [ ] **M4 — Backpressure & DLQ:** Flow control limits and dead-letter queue routing.
- [ ] **M5 — Chaos Tests:** Extended disk/process fault injection scenarios.

## Out of Scope
- Multi-node replication, Raft/Paxos, distributed consensus, and underlying databases.
