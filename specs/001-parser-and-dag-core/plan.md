# Implementation Plan: 001 — Parser and DAG Core

> Status: Aprovado | Fase: SDD (aguardando início da Task 1 em sessão futura)

## Decisões Arquiteturais Travadas (ADRs)
1. **Coordenadas internas:** `CellKey` string branded (`A-Z` + inteiro `>= 1`, normalizada para maiúscula, sem zeros à esquerda), com limites configuráveis (padrão `XFD1048576` = 16384 × 1048576).
2. **Ordenação topológica:** **Kahn iterativo** restrito ao subgrafo *dirty* (`O(V_d + E_d)`), sem risco de *stack overflow*. Ciclo detectado quando `processados < dirty.size`.
3. **Armazenamento de arestas:** **ambos** os mapas `precedents` e `dependents` (`Map<CellKey, Set<CellKey>>`), garantindo atualização de arestas em `O(deg_in)` e invariante de simetria.
4. **Semântica de ciclo:** aceitar a fórmula e manter as arestas no DAG; marcar nós do ciclo e dependentes *downstream* com `#CYCLE!`; recuperar automaticamente quando o ciclo for quebrado.
5. **Semântica numérica IEEE-754:** divisão por zero e resultados não-finitos (`Infinity`, `-Infinity`, `NaN`) mapeiam para `#DIV/0!`; `-0` é normalizado para `0`.
6. **Literais numéricos v1:** estritamente `\d+(\.\d+)?` (sem leading dot `.5` nem notação científica `1e5` na v1).
7. **Fronteira para `undo/redo` (M4):** modelo de **Command/Delta log** (`CellDelta`: `cell`, `prevRaw`, `nextRaw`) em vez de snapshot completo da planilha.

## Estratégia de Camadas e Módulos (a criar na implementação)
- `src/types/` — tipos discriminados (`CellKey`, `CellCoords`, `CellBounds`, `AstNode`, `CellError`, `CellValue`, `DagState`, `CellDelta`).
- `src/utils/` — utilitários puros de coordenadas (`cellKey.ts`) e normalização numérica.
- `src/parser/` — `lexer.ts` e `parser.ts` (limite de profundidade 256).
- `src/ast/` — helpers puros sobre a AST (`collectDependencies`).
- `src/dag/` — gerenciamento de `precedents`/`dependents`, Kahn iterativo no subgrafo *dirty*, detecção e recuperação de ciclos.
- `src/engine/` — fachada `CellGraph`, avaliador incremental, propagação de erros e registro de deltas.
- `tests/` — testes unitários determinísticos e testes *property-based* (`fast-check`).

## Escopo e Prioridade de Sessão
- **Fora de escopo:** Multi-node replication (Raft/ISR). SegLog is a single-node storage engine.
- **Priority — First ~8 hours (Core):** Binary framing + CRC32, sequential writer/reader, segment rotation, sparse index (`.index`), byte-by-byte crash recovery, and safe concurrent reads during rotation.
- **Later sessions:** Topics, consumer groups, offset commits, heartbeats (with injectable clock), backpressure, DLQ, and chaos testing.
