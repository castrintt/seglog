# Implementation Plan: 001-segmented-log-storage

> Status: Draft (SDD) | Projeto: **SegLog** | Regra: Zero código de implementação nesta fase

## 1. Module Layout (Planned)
```text
src/
  framing/      # Record encode/decode, fixed header layout, CRC32 checksum
  segment/      # Segment (.log) I/O, lifecycle, size-based rotation
  index/        # Sparse index (.index) writer, binary search lookup, rebuild
  recovery/     # Startup scan, validation, deterministic tail truncation
  log/          # Unified SegLog facade (append, read, rotate, close, flush)
  errors.ts     # Discriminated error types
  index.ts      # Public exports
```

## 2. Priority Phases
### Phase A — Core Storage (~8h Priority)
1. **Framing & CRC32**
   - Define fixed-width binary frame layout (`offset`, `length`, `crc32`, `payload`).
   - Implement pure CRC32 calculation and strict frame parser.
2. **Writer & Reader**
   - Buffered sequential writer with explicit `flush()` and configurable batched `fsync` policy.
   - Offset-based reader that reads exact frame bytes and validates CRC32.
3. **Segments & Rotation**
   - Segment file naming by zero-padded base offset.
   - Active segment size tracking and atomic rotation to a new segment.
   - Reference/handle discipline so concurrent readers finish safely on sealed segments.
4. **Sparse Index**
   - Fixed-width index entries `(relativeOffset, position)`.
   - Sampling interval control and binary search resolver.
   - Index truncation/rebuild tied to recovered segment state.
5. **Byte-Level Crash Recovery**
   - Recovery routine validating frames sequentially from the last valid checkpoint (or start of active segment).
   - Truncate `.log` and `.index` to exact valid prefix on any truncation/CRC mismatch.

### Phase B — Proof Gates & Benchmarks
1. Fault-injection test truncating at every byte offset of a record (`0..recordByteLength - 1`).
2. Scale test populating 1,000,000+ records across multiple segments and measuring p99 lookup latency (< 1ms) and RSS/heap bounds.
3. Throughput benchmark (256B–1KB payloads): buffered mode (>= 50,000 records/sec) + batched `fsync` benchmarks.
4. Concurrency test running active readers while triggering repeated segment rotations.

### Phase C — Future Milestones (Out of First 8h)
- Topics, consumer groups, heartbeats, backpressure, DLQ, and chaos tests.
- Multi-node replication remains explicitly **out of scope**.

## 3. Verification Strategy
- `npm run typecheck` (`tsc --noEmit` strict)
- `npm run build`
- `npm test` (Vitest unit, property-based with `fast-check`, fault-injection, and concurrency tests)
- Standalone benchmark script for Gate 2 & Gate 3 reproducible numbers
