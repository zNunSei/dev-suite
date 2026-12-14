# Otimização de banco de dados, migrações seguras e recuperação

Aplique estas regras ao projetar ou alterar bancos PostgreSQL, MySQL ou SQLite em produção.

## 1. Indexação e performance de queries

1. Sempre rode `EXPLAIN` (ou `EXPLAIN QUERY PLAN` no SQLite / `EXPLAIN ANALYZE` no PostgreSQL) antes de propor índices ou reescritas.
2. Elimine consultas N+1 substituindo loops por `JOIN`, `IN` em lote ou agregações únicas, e projete índices compostos seguindo a ordem seletividade/filtro + ordenação (`WHERE ... ORDER BY ...`).
3. Em SQLite concorrente, ative `PRAGMA journal_mode=WAL` e `PRAGMA busy_timeout=5000`, evitando transações longas que bloqueiam leitores ou escritores.

## 2. Migrações sem indisponibilidade (expand-and-contract)

1. Nunca renomeie ou apague uma coluna em uso na mesma entrega do código novo; adicione a nova estrutura, faça dual-write ou backfill em lotes limitados, altere as leituras e só depois remova a coluna antiga.
2. Orce os bloqueios de cada DDL: defina `lock_timeout` curto (ex.: `2s`–`5s`), crie índices de forma não bloqueante (`CREATE INDEX CONCURRENTLY` no PostgreSQL) e mantenha backfills fora de transações com bloqueio exclusivo.
3. Proteja a camada de conexões com pooler (PgBouncer/equivalente) e limites explícitos por serviço para evitar exaustão de conexões.

## 3. Backups testados, RPO e RTO

Um backup nunca testado é apenas um arquivo, não um plano de recuperação. Defina metas explícitas de RPO (perda máxima tolerável de dados) e RTO (tempo máximo de indisponibilidade), automatize testes periódicos de restauração em instância descartável validando contagem de registros e checksums, e verifique atraso de réplicas antes de qualquer promoção em failover.
