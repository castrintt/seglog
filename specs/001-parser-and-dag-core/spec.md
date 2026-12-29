# Feature Spec: 001 — Parser and DAG Core

> Status: Aprovada | Fase: SDD (sem implementação) | Dependência: `.specify/memory/constitution.md`

## 1. Escopo v1
1. Coordenadas de célula em notação `A1` (case-insensitive na entrada, normalizada para maiúscula, limites configuráveis com padrão `XFD1048576`).
2. Lexer e Recursive Descent Parser para expressões aritméticas v1.
3. Grafo Direcionado Acíclico (DAG) de dependências mantendo **ambos** os mapas (`precedents` e `dependents`).
4. Detecção de ciclos diretos/indiretos com marcação `#CYCLE!` e recuperação automática quando o ciclo é quebrado.
5. Avaliador incremental em ordem topológica (Kahn iterativo restrito ao subgrafo *dirty*).

Fora de escopo na v1: ranges (`A1:B10`), funções (`SUM`, `IF`, etc.), strings/booleanos e `undo/redo` (M3/M4).

## 2. Gramática Formal (EBNF — v1)

Espaços em branco (` `, `\t`, `\r`, `\n`) são ignorados pelo lexer.

```ebnf
formula     = [ "=" ], expression, EOF ;

expression  = term, { ( "+" | "-" ), term } ;
term        = unary, { ( "*" | "/" ), unary } ;
unary       = ( "+" | "-" ), unary
            | primary ;
primary     = NUMBER
            | CELL_REF
            | "(", expression, ")" ;

NUMBER      = digit, { digit }, [ ".", digit, { digit } ] ;
CELL_REF    = letter, { letter }, non_zero_digit, { digit } ;

letter         = "A" | ... | "Z" | "a" | ... | "z" ;
digit          = "0" | non_zero_digit ;
non_zero_digit = "1" | ... | "9" ;
```

### Precedência e Associatividade
| Nível | Operadores | Associatividade |
| --- | --- | --- |
| 1 (maior) | `( ... )` | — |
| 2 | unário `+`, `-` | direita (`--5` = `5`) |
| 3 | `*`, `/` | esquerda |
| 4 (menor) | `+`, `-` | esquerda |

## 3. Estrutura do DAG de Dependências
Seja `B1 = =A1 + 1`:
- **`precedents(B1)`** = `{ A1 }` — células das quais `B1` **lê** valores (*upstream*).
- **`dependents(A1)`** = `{ B1 }` — células que **dependem** de `A1` (*downstream*).
- **Invariante de simetria:** `u ∈ precedents(v) ⇔ v ∈ dependents(u)`.
- **Atualização incremental de arestas:** ao editar `v`, removem-se apenas as arestas antigas em `precedents(v)` e adicionam-se apenas as novas, em `O(deg_in_old(v) + deg_in_new(v))`.

### Detecção de Ciclos e Recuperação
- **Ciclo direto:** `A1 = =A1` ou `A1 = =A1 + 1` → `A1` recebe `#CYCLE!`.
- **Ciclo indireto:** `A1 = =B1`, `B1 = =C1`, `C1 = =A1` → todas as células do ciclo e dependentes *downstream* recebem `#CYCLE!`.
- **Recuperação:** a fórmula que cria o ciclo é aceita e as arestas permanecem no DAG. Ao quebrar o ciclo (ex.: `C1 = 10`), o recálculo incremental percorre o subgrafo afetado em ordem topológica, limpando `#CYCLE!` e restaurando os valores corretos.

## 4. Critérios de Aceitação Mensuráveis
1. 100% das expressões válidas pela EBNF produzem AST determinística respeitando precedência, associatividade e parênteses aninhados.
2. Lookup de célula em estrutura hash: `O(1)` médio; ordenação topológica/ciclo no subgrafo *dirty*: `O(V_d + E_d)`.
3. Em componentes desconexos (`A1..A100` e `Z1..Z100`), mutar `A1` gera **0 reavaliações** em `Z1..Z100`.
4. 0% de falhas de detecção em ciclos diretos, indiretos (tamanho 2..N) e múltiplos ciclos disjuntos via `fast-check`.
5. Diamante (`A1 -> {B1, C1} -> D1`): ao mutar `A1`, `D1` é avaliada exatamente **1 vez**.

## 5. Cenários de Borda
| Cenário | Entrada Exemplo | Comportamento Esperado |
| --- | --- | --- |
| Divisão por zero / não-finito | `=10 / 0` | `#DIV/0!`, propagado para dependentes |
| Token desconhecido / inválido | `=1 + foo`, `=1 @ 2`, `=1.` | `#NAME?` |
| Parênteses não fechados / vazios | `=(1 + 2`, `=()` | `#VALUE!` (nunca `#CYCLE!`) |
| Parênteses aninhados | `=((2 + 3) * (4 - 1))` | `15` |
| Espaços em branco | `"  =  ( A1 +  2 ) * 3 "` | Mesmo resultado de `"=(A1+2)*3"` |
| Célula vazia referenciada | `B1 = =A1 + 5` (`A1` vazia) | `5` (`null` → `0` em contexto aritmético) |
| Case-insensitivity | `=a1 + A1` (`A1=3`) | `6` (normalizado para `A1`) |
| Sobrescrita de fórmula por literal | `B1` de `=A1*2` para `42` | `B1=42`, aresta `A1 -> B1` removida |
| Auto-referência | `A1 = =A1 + 1` | `#CYCLE!` |
| Diamante | `A1 -> {B1, C1} -> D1` | `D1` recalculada 1 vez por mutação |
| Operador unário | `=-A1`, `=+-5`, `=-(2+3)` | `-A1`, `-5`, `-5` |
| `-0` | `=-0` ou `=0 * -5` | Normalizado para `0` |
| Erro em operando | `B1 = #DIV/0!`, `C1 = =B1 + 1` | `C1` propaga `#DIV/0!` |

## 6. Proof Gates & Scale
1. **Byte-Level Fault-Injection Recovery:** Kill or truncate a write at every individual byte offset of a record (header, CRC32, and payload) and prove 100% deterministic recovery to the exact last valid prefix, with zero corruption.
2. **Sparse Index Scale & Lookup:** Populate a multi-segment log with 1,000,000+ records and prove that binary searches in the sparse `.index` resolve any logical offset in < 1ms (p99) with strictly bounded memory (without loading the full log into RAM).
3. **Throughput:** Sustain >= 50,000 records/sec sequential write throughput (256B-1KB payloads) in buffered mode, plus deterministic batched fsync benchmarks.
4. **Safe Readers Under Rotation:** Prove that concurrent readers remain consistent and error-free during active segment rotation.
