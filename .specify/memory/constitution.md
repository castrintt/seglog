# SegLog Constitution

> Versão: 1.0.0 | Status: Aprovada | Fase: SDD (pré-implementação)

## 1. Propósito e Governança
- Esta constituição é vinculativa para todas as especificações, planos, tarefas e implementações do **SegLog**.
- Em caso de conflito entre documentação, testes ou código, prevalece esta constituição.
- O SegLog é um motor de log append-only segmentado em disco, **single-node**, sem nenhum banco de dados ou engine de storage externo por baixo.
- **Zero dependências de runtime:** o pacote principal usa apenas APIs nativas do Node.js e TypeScript strict.

## 2. Regras de Tipagem (TypeScript Strict Mode)
- `tsconfig.json` obrigatório com `strict: true`, `noImplicitAny: true`, `strictNullChecks: true`, `noUncheckedIndexedAccess: true` e `alwaysStrict: true`.
- Proibido o uso de `any` no código de produção.
- `tsc --noEmit` deve retornar exit code `0` em todo gate de validação.
- Erros de protocolo, corrupção e limites de segmento devem ser modelados com tipos discriminados explícitos e códigos de erro claros.

## 3. Integridade de Dados e Durabilidade
- Todo registro gravado em `.log` deve conter header de tamanho fixo, tamanho do payload, checksum **CRC32** e payload binário.
- Leituras e recuperação de crash **nunca** podem retornar registros truncados, parciais ou com CRC32 inválido.
- Em caso de tail corrompido ou escrita interrompida, a recuperação deve truncar deterministicamente o segmento até o último prefixo válido exato.
- Operações de `fsync` devem suportar modo buffered e modo batched configurável, com benchmarks determinísticos e transparentes.

## 4. Memória Limitada e Escala
- É **proibido** carregar o log inteiro em memória RAM para leitura, busca ou recuperação.
- A resolução de offsets lógicos deve usar busca binária no `.index` esparso seguida de varredura sequencial curta no segmento `.log`.
- Leitores concorrentes devem permanecer consistentes e livres de erro durante rotação ativa de segmentos.

## 5. Fora de Escopo (Explicitamente)
- Replicação multi-nó, consenso distribuído (Raft/Paxos), sharding entre máquinas e clusterização.
- Uso de bancos de dados embutidos ou externos (SQLite, RocksDB, LevelDB, etc.).

## 6. Proof Gates & Scale
1. **Byte-Level Fault-Injection Recovery:** Kill or truncate a write at every individual byte offset of a record (header, CRC32, and payload) and prove 100% deterministic recovery to the exact last valid prefix, with zero corruption.
2. **Sparse Index Scale & Lookup:** Populate a multi-segment log with 1,000,000+ records and prove that binary searches in the sparse `.index` resolve any logical offset in < 1ms (p99) with strictly bounded memory (without loading the full log into RAM).
3. **Throughput:** Sustain >= 50,000 records/sec sequential write throughput (256B–1KB payloads) in buffered mode, plus deterministic batched fsync benchmarks.
4. **Safe Readers Under Rotation:** Prove that concurrent readers remain consistent and error-free during active segment rotation.

## 7. Priorização
- **Primeiras ~8h:** framing + CRC32, writer/reader, segmentos, índice esparso, crash recovery byte-a-byte e rotação segura.
- **Fases seguintes:** topics, consumer groups, heartbeats, backpressure, DLQ e chaos tests.
