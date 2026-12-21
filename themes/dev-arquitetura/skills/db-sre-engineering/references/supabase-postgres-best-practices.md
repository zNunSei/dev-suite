# Supabase & Postgres — Boas Práticas de Performance e Arquitetura

Complementa [`database-and-migrations.md`](database-and-migrations.md) e [`supabase-automation-and-rls.md`](supabase-automation-and-rls.md) com padrões específicos de Postgres gerenciado e `supabase-js` (baseado em `supabase/agent-skills`).

## 1. Indexação e otimização de queries

- **Sempre indexe foreign keys:** Postgres não cria índice automático em colunas `REFERENCES`. Sem índice, `JOIN`s e `DELETE` em cascata fazem *sequential scan*.
- **Escolha o tipo certo de índice:**
  - `B-tree` (padrão): igualdade e faixas (`=`, `<`, `>`, `ORDER BY`).
  - `GIN`: colunas `jsonb`, arrays e *full-text search* (`to_tsvector`).
  - `BRIN`: tabelas grandes append-only ordenadas por data (`created_at`), com fração do tamanho de um B-tree.
  - **Índices parciais (`WHERE`):** ideais para filas/status ativos (`WHERE status = 'pendente'`), reduzindo custo de escrita e memória.
- **Paginação por cursor (keyset):** substitua `OFFSET` alto por filtro determinístico (`WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT $3`).
- **RLS performático:**
  - Envolva `auth.uid()` em subselect (`(SELECT auth.uid())`) dentro de políticas `USING`/`WITH CHECK` para o planejador avaliar uma vez por query em vez de uma vez por linha.
  - Crie índice na coluna comparada com `auth.uid()` (ex.: `user_id`, `tenant_id`).
- **Diagnóstico obrigatório:** rode `EXPLAIN (ANALYZE, BUFFERS)` em queries lentas e verifique `Seq Scan` inesperado, `Buffers: read` elevado e estimativas distantes (`rows=` vs real).

## 2. Pooling de conexões (Supavisor)

- **Transaction mode (porta `6543`):** padrão para apps serverless, Edge Functions e bursts curtos. Não use `PREPARE` nem estado de sessão (`SET LOCAL` apenas dentro de transação).
- **Session mode (porta `5432` / direto):** use apenas para migrações, `pg_dump`, `LISTEN/NOTIFY` ou conexões persistentes de longa duração.
- **Supabase Data API (PostgREST):** sempre selecione colunas explícitas (`.select('id, nome, status')`) em vez de `*` para reduzir payload e evitar vazar campos sensíveis ou pesados.

## 3. Fluxo seguro de Schema & Edge Functions

- **Migrações versionadas:** mantenha todas as alterações em `supabase/migrations/` com timestamp ordenado; evite editar schema manualmente em produção.
- **Edge Functions (Deno):**
  - Valide entrada e autenticação antes de executar mutações.
  - Nunca exponha `SUPABASE_SERVICE_ROLE_KEY` em código cliente (`VITE_*`, `NEXT_PUBLIC_*`).
  - No Windows, execute deploys da raiz do repositório com `npx.cmd supabase functions deploy`.
- **Checklist pré-produção:** revise o Supabase Security & Performance Advisor (tabelas sem RLS, funções `SECURITY DEFINER` sem `search_path = ''`, extensões em `public` e FKs sem índice).
