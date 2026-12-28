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

## Scripts
```bash
npm run typecheck
npm run lint
npm run build
npm test
```
