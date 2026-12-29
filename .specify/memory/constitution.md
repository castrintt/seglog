# CellGraph Constitution

> Versão: 1.0.0 | Status: Aprovada | Fase: SDD (pré-implementação)

## 1. Propósito e Governança
- Esta constituição é vinculativa para todas as especificações, planos, tarefas e implementações do **CellGraph**.
- Em caso de conflito entre documentação, testes ou código, prevalece esta constituição.
- O motor é a fonte única de verdade para parsing, grafo de dependências e recálculo.
- **Zero dependências de runtime:** o pacote `core` é 100% *headless* e não pode depender de bibliotecas externas de parsing, grafos, datas ou estado (apenas APIs nativas de JavaScript/TypeScript, compatíveis com Node.js e browser).

## 2. Regras de Tipagem (TypeScript Strict Mode)
- `tsconfig.json` obrigatório com `strict: true`, `noImplicitAny: true`, `strictNullChecks: true`, `noUncheckedIndexedAccess: true` e `alwaysStrict: true`.
- Proibido o uso de `any` no `core`.
- `tsc --noEmit` deve retornar exit code `0` em todo gate de CI/validação.
- **Tipos discriminados obrigatórios para a AST:**
  - `BinaryOperator = '+' | '-' | '*' | '/'`
  - `UnaryOperator = '+' | '-'`
  - `AstNode`: `NUMBER | CELL_REF | BINARY | UNARY` (campos `readonly`).
- **Tipos discriminados obrigatórios para erros de célula:**
  - `CellErrorCode = '#CYCLE!' | '#DIV/0!' | '#NAME?' | '#VALUE!'`
  - `CellError` com `cyclePath` (`#CYCLE!`), `cell` (`#DIV/0!`), `cell` + `token` (`#NAME?`), `cell` + `reason` (`#VALUE!`).

## 3. Proibição Estrita de Recálculo Completo
- É **terminantemente proibido** recalcular a planilha inteira após qualquer mutação.
- Toda mutação deve:
  1. Atualizar apenas as arestas incidentes à(s) célula(s) modificada(s).
  2. Identificar estritamente o subgrafo *dirty* (alcançável via `dependents`).
  3. Avaliar o subgrafo *dirty* em ordem topológica, preservando intactos os valores de todas as células fora desse subgrafo.
- Complexidade alvo por mutação local: `O(V_d + E_d)`, onde `V_d` e `E_d` são vértices e arestas do subgrafo *dirty* (não `O(N_total)`).

## 4. Testes Property-Based Obrigatórios
- Stack: **Vitest + `fast-check`** (`devDependencies` apenas).
- Propriedades garantidas:
  1. **Aciclicidade:** nenhuma operação deixa ciclos silenciosos sem marcação explícita de `#CYCLE!`.
  2. **Simetria do grafo:** `u ∈ precedents(v) ⇔ v ∈ dependents(u)`.
  3. **Ordem topológica:** nenhum nó *dirty* é avaliado antes de seus *precedents* também *dirty*.
  4. **Minimalidade do recálculo:** células não alcançáveis a partir da mutação nunca são reavaliadas.
  5. **Consistência de `undo/redo`:** `redo(undo(s))` e `undo(apply(s, op))` restauram exatamente valores, erros e topologia do DAG.

## 5. Princípios de Engenharia
- **Pureza do Lexer/Parser:** mesmas entradas sempre produzem a mesma AST ou o mesmo erro, sem efeitos colaterais.
- **Erros como valores de primeira classe:** erros de célula (`CellError`) não lançam exceções no fluxo normal e se propagam deterministicamente aos dependentes.
- **Segurança contra DoS de parsing:** impor limite explícito de profundidade de recursão/aninhamento.

## 6. Proof Gates & Scale
1. **Byte-Level Fault-Injection Recovery:** Kill or truncate a write at every individual byte offset of a record (header, CRC32, and payload) and prove 100% deterministic recovery to the exact last valid prefix, with zero corruption.
2. **Sparse Index Scale & Lookup:** Populate a multi-segment log with 1,000,000+ records and prove that binary searches in the sparse `.index` resolve any logical offset in < 1ms (p99) with strictly bounded memory (without loading the full log into RAM).
3. **Throughput:** Sustain >= 50,000 records/sec sequential write throughput (256B-1KB payloads) in buffered mode, plus deterministic batched fsync benchmarks.
4. **Safe Readers Under Rotation:** Prove that concurrent readers remain consistent and error-free during active segment rotation.
