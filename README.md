# CellGraph

A headless, zero-dependency reactive spreadsheet calculation engine built in TypeScript.

> **Status:** Fase SDD e esqueleto vazio (nenhuma lógica de implementação iniciada).

## Planned Architecture
1. **Lexer & Recursive Descent Parser:** Tokenizes and parses formulas into a discriminated-union AST.
2. **Dependency DAG:** Tracks both `precedents` and `dependents` maps with `O(V_d + E_d)` cycle detection.
3. **Incremental Evaluator:** Evaluates strictly the dirty subgraph in topological order (iterative Kahn).
4. **Transaction Log:** Command/delta-based `undo()` / `redo()` (planned for M4).

## Planned Milestones
- [ ] **M1:** Coordinate system (`A1` notation), Lexer, Recursive Descent Parser, and AST.
- [ ] **M2:** Dependency DAG, cycle detection (`#CYCLE!`), and topological incremental recalculation.
- [ ] **M3:** Range references (`A1:B10`), built-in function registry, and error propagation semantics.
- [ ] **M4:** Transactional batch mutations, `undo/redo` delta log, and property-based fuzz testing (`fast-check`).

## SDD Documentation
- [Constitution](.specify/memory/constitution.md)
- [Feature 001 Spec](specs/001-parser-and-dag-core/spec.md)
- [Feature 001 Plan](specs/001-parser-and-dag-core/plan.md)
- [Feature 001 Tasks](specs/001-parser-and-dag-core/tasks.md)

## Tech Stack
- **Runtime:** TypeScript (Strict Mode, zero runtime dependencies)
- **Testing:** Vitest + `fast-check` (Property-Based Testing, `devDependencies` only)
- **License:** MIT

## Proof Gates & Scale
1. **Byte-Level Fault-Injection Recovery:** Kill or truncate a write at every individual byte offset of a record (header, CRC32, and payload) and prove 100% deterministic recovery to the exact last valid prefix, with zero corruption.
2. **Sparse Index Scale & Lookup:** Populate a multi-segment log with 1,000,000+ records and prove that binary searches in the sparse `.index` resolve any logical offset in < 1ms (p99) with strictly bounded memory (without loading the full log into RAM).
3. **Throughput:** Sustain >= 50,000 records/sec sequential write throughput (256B-1KB payloads) in buffered mode, plus deterministic batched fsync benchmarks.
4. **Safe Readers Under Rotation:** Prove that concurrent readers remain consistent and error-free during active segment rotation.

## Scripts
```bash
npm run typecheck
npm run lint
npm run build
npm test
```
