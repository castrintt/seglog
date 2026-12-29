# Feature 001: Segmented Log Storage

> Status: Draft (SDD) | Projeto: **SegLog** | Escopo: Single-node disk-backed append-only log engine

## 1. Objective
Specify the core storage engine for **SegLog**: a single-node, disk-backed segmented append-only log written in strict TypeScript with zero runtime dependencies and no underlying database.

## 2. In Scope (First ~8h Core)
1. **Binary Framing & CRC32**
   - Fixed-size header containing record magic/version (optional or fixed layout), logical offset/relative offset, payload length, and CRC32 checksum.
   - Strict validation on decode; reject truncated frames and CRC32 mismatches.
2. **Writer & Reader**
   - Sequential append-only writer supporting buffered mode and configurable batched `fsync`.
   - Sequential and random logical-offset reader.
3. **Segment Management (`.log`)**
   - Segments named by zero-padded base offset (e.g., `00000000000000000000.log`).
   - Deterministic segment lookup by logical offset.
4. **Sparse Index (`.index`)**
   - Paired sparse index per segment mapping relative offset to physical byte position.
   - Fixed-width binary entries supporting binary search without loading `.log` into RAM.
   - Configurable index sampling interval (bytes or records).
5. **Byte-Level Crash Recovery**
   - Scan tail segment(s) on startup, validate framing and CRC32 record by record.
   - Truncate the segment file strictly to the exact last valid byte offset.
   - Rebuild or truncate paired `.index` entries beyond the recovered valid prefix.
6. **Safe Segment Rotation**
   - Rotate to a new active segment when the current segment reaches max byte size.
   - Keep sealed segments readable so concurrent readers never observe partial/torn reads or `ENOENT`/descriptor errors during rotation.

## 3. Later Milestones (Post-Core)
- Topics (multiple independent logs)
- Consumer groups & offset commits
- Heartbeats & rebalance lifecycle
- Backpressure & producer/consumer flow control
- Dead-letter queues (DLQ)
- Chaos testing

## 4. Explicitly Out of Scope
- Multi-node replication, Raft/Paxos, consensus, and distributed clustering.
- Any external or embedded database underneath.

## 5. Acceptance Criteria (Proof Gates)
1. **Byte-Level Fault-Injection Recovery:** Killing or truncating a write at **every individual byte offset** of a record (header, CRC32, and payload) produces 100% deterministic recovery to the exact last valid prefix, with zero corruption.
2. **Sparse Index Scale & Lookup:** With **1,000,000+ records** across multiple segments, binary search in the sparse `.index` resolves any logical offset in **< 1ms (p99)** with strictly bounded memory (never loading the full log into RAM).
3. **Throughput:** Sequential writes with 256B–1KB payloads sustain **>= 50,000 records/sec** in buffered mode, accompanied by deterministic batched `fsync` benchmarks.
4. **Safe Readers Under Rotation:** Concurrent readers executing during active segment rotation remain consistent and error-free.
