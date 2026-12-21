---
name: db-sre-engineering
description: >-
  Otimização e confiabilidade de bancos de dados (índices, EXPLAIN, anti-N+1, migrações expand-and-contract,
  backups com restauração testada, RPO/RTO e pooling) combinada com SRE (SLOs, error budgets, Golden Signals
  e resposta a incidentes).
---

# Banco de dados e engenharia de confiabilidade (`db-sre-engineering`)

Guia operacional para manter dados íntegros, queries rápidas, migrações sem indisponibilidade e serviços observáveis em produção.

## Referências sob demanda

Consulte apenas o módulo necessário para a tarefa atual:
1. Otimização SQL, migrações seguras e backup/recovery: [`references/database-and-migrations.md`](references/database-and-migrations.md).
2. SLOs, observabilidade, rollouts e incidentes: [`references/sre-and-incidents.md`](references/sre-and-incidents.md).
3. Supabase RLS comercial, anti-escalação e automação (`pg_net`/`pg_cron`/Vault): [`references/supabase-automation-and-rls.md`](references/supabase-automation-and-rls.md).
4. Supabase e Postgres performance, índices, Supavisor pooling e Edge Functions: [`references/supabase-postgres-best-practices.md`](references/supabase-postgres-best-practices.md).

## Regras essenciais

1. Nunca aprove uma estratégia de backup sem restauração automatizada e testada contra metas explícitas de RPO e RTO.
2. Toda alteração de schema em produção deve seguir padrão *expand-and-contract* com `lock_timeout` curto, backfills em lotes e plano de rollback compatível com escritas ativas.
3. Toda otimização de query começa com `EXPLAIN` / `EXPLAIN ANALYZE` e eliminação de padrões N+1 em vez de suposição.

## Integração automática (Handoffs)

- **Proteção de dados e LGPD**: encaminhar requisitos de criptografia, controle de acesso e exclusão de PII para `software-data-protection`.
- **Implementação cirúrgica**: aplicar `code-minimalist` nas correções de queries e migrações, validando o commit com `git-hygiene`.
