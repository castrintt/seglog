# SegLog

A single-node, disk-backed segmented append-only log engine built in strict TypeScript — with zero runtime dependencies and no database underneath.

> **Status:** Fase SDD e esqueleto vazio (nenhuma lógica de implementação iniciada).

## Scope & Architecture
SegLog stores ordered immutable records directly on the filesystem across rolling segment files (`.log`) paired with sparse offset indexes (`.index`):
1. **Binary Framing & CRC32:** Fixed-length header, payload length, CRC32 checksum, and payload bytes per record.
2. **Sequential Writer & Reader:** Append-only buffered writes, configurable batched `fsync`, and offset-based reads.
3. **Segmented Storage:** Deterministic segment naming by base offset and safe size/time-based rotation.
4. **Sparse Index (`.index`):** Fixed-width entries sampled at byte/record intervals with binary search for `O(log N)` logical offset lookup in bounded memory.
5. **Byte-Level Crash Recovery:** Startup scanner validating framing + CRC32 and truncating partial/corrupted tails to the exact last valid prefix.

**Explicitly Out of Scope:** Multi-node replication, consensus (Raft/Paxos), distributed clustering, and external databases.

## Priority Roadmap
### First ~8h (Core Engine — Feature 001)
- Binary record framing + CRC32 integrity verification
- Append-only writer and sequential/random-offset reader
- Segment lifecycle (`.log`) and sparse index (`.index`)
- Byte-level crash recovery (deterministic truncation to last valid prefix)
- Safe segment rotation with concurrent readers

### Later Milestones
- Topics and multi-stream isolation
- Consumer groups, offset commits, and heartbeats
- Backpressure and flow control
- Dead-letter queues (DLQ)
- Chaos testing and extended fault injection

## SDD Documentation
- [Constitution](.specify/memory/constitution.md)
- [Feature 001 Spec](specs/001-segmented-log-storage/spec.md)
- [Feature 001 Plan](specs/001-segmented-log-storage/plan.md)
- [Feature 001 Tasks](specs/001-segmented-log-storage/tasks.md)

## Tech Stack
- **Runtime:** Node.js + TypeScript (Strict Mode, zero runtime dependencies)
- **Testing:** Vitest + `fast-check` (`devDependencies` only)
- **License:** MIT

## Proof Gates & Scale
1. **Byte-Level Fault-Injection Recovery:** Kill or truncate a write at every individual byte offset of a record (header, CRC32, and payload) and prove 100% deterministic recovery to the exact last valid prefix, with zero corruption.
2. **Sparse Index Scale & Lookup:** Populate a multi-segment log with 1,000,000+ records and prove that binary searches in the sparse `.index` resolve any logical offset in < 1ms (p99) with strictly bounded memory (without loading the full log into RAM).
3. **Throughput:** Sustain >= 50,000 records/sec sequential write throughput (256B–1KB payloads) in buffered mode, plus deterministic batched `fsync` benchmarks.
4. **Safe Readers Under Rotation:** Prove that concurrent readers remain consistent and error-free during active segment rotation.

## Scripts
```bash
npm run typecheck
npm run lint
npm run build
npm test
```
