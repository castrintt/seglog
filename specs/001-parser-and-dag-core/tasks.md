# Tasks: 001 — Parser and DAG Core

> **Estado atual:** Nenhuma task de implementação iniciada (apenas SDD e esqueleto vazio).

- [ ] **T1 — Scaffold de infraestrutura (já preparado como esqueleto vazio)**
  - `Depends On:` none
  - `Allowed Paths:` `package.json`, `tsconfig.json`, `vitest.config.ts`, `.gitignore`, `src/index.ts`, `tests/smoke.test.ts`
  - `Acceptance:` `npm run typecheck`, `npm run build` e `npm test` (smoke test) passam com zero `dependencies`.

- [ ] **T2 — Tipos centrais e utilitários `CellKey`**
  - `Depends On:` T1
  - `Allowed Paths:` `src/types/**`, `src/utils/**`, `tests/cellKey.test.ts`
  - `Contract:` `CellKey` branded, `AstNode` e `CellError` discriminados (zero `any`), `DagState` com `precedents` + `dependents`, `CellDelta`, conversão base-26 (`A=1`, `Z=26`, `AA=27`, `XFD=16384`), validação sem zeros à esquerda, `normalizeZero`.
  - `Acceptance:` `typecheck` limpo + testes unitários e roundtrip `fast-check`.

- [ ] **T3 — Lexer, Recursive Descent Parser e helpers da AST**
  - `Depends On:` T2
  - `Allowed Paths:` `src/parser/**`, `src/ast/**`, `tests/parser.test.ts`
  - `Contract:` `tokenize`, `parseFormula` conforme EBNF v1 (limite de profundidade `256`), `#VALUE!` para erros de sintaxe (nunca `#CYCLE!`), `#NAME?` para tokens/refs inválidos, `collectDependencies`.
  - `Acceptance:` Precedência/associatividade, parênteses aninhados, espaços, case-insensitivity e erros de sintaxe validados.

- [ ] **T4 — Dependency DAG, Kahn incremental e ciclos**
  - `Depends On:` T2, T3
  - `Allowed Paths:` `src/dag/**`, `tests/dag.test.ts`
  - `Contract:` Atualização incremental de `precedents` + `dependents`, ordenação topológica via Kahn restrita ao subgrafo *dirty* (`O(V_d + E_d)`), detecção de ciclos diretos/indiretos (`#CYCLE!`), preservação de arestas para recuperação ao quebrar o ciclo.
  - `Acceptance:` Simetria do grafo, diamante, ciclos diretos/indiretos e recuperação validados com `fast-check`.

- [ ] **T5 — Fachada `CellGraph`, avaliador incremental e provas property-based**
  - `Depends On:` T4
  - `Allowed Paths:` `src/engine/**`, `src/index.ts`, `tests/engine.test.ts`
  - `Contract:` Avaliação incremental estritamente no subgrafo *dirty*, propagação de `CellError`, `/0` e não-finitos → `#DIV/0!`, `-0` → `0`, célula vazia → `0`, retorno de `CellDelta`.
  - `Acceptance:` 0 reavaliações em componentes desconexos, `D1` avaliada 1 vez no diamante, cobertura de todos os cenários de borda.

## Escopo e Prioridade de Sessão
- **Fora de escopo:** Multi-node replication (Raft/ISR). SegLog is a single-node storage engine.
- **Priority — First ~8 hours (Core):** Binary framing + CRC32, sequential writer/reader, segment rotation, sparse index (`.index`), byte-by-byte crash recovery, and safe concurrent reads during rotation.
- **Later sessions:** Topics, consumer groups, offset commits, heartbeats (with injectable clock), backpressure, DLQ, and chaos testing.
