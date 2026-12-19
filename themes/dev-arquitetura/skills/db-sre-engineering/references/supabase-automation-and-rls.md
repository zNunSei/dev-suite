# Supabase — RLS Comercial, Anti-Escalação e Automação Server-Side

Padrões idempotentes e seguros para Postgres/Supabase em produção multiusuário.

## 1. RLS Default-Deny & Anti-Privilege-Escalation

- **Nunca deixar políticas `{public}`** em tabelas de produção: usar sempre `TO authenticated` com `USING` e `WITH CHECK` explícitos.
- **Trava RBAC no banco (não apenas no frontend):** Em tabelas de usuários/perfis, criar trigger `BEFORE INSERT OR UPDATE` que:
  1. No auto-cadastro (`INSERT` por usuário não-admin), força `NEW.status = 'Pendente'`, `NEW.cargo_id = NULL` e `NEW.permissoes = '{}'::jsonb`.
  2. No `UPDATE`, bloqueia qualquer alteração de `cargo_id`, `status` ou `permissoes` se o ator não possuir permissão administrativa validada no servidor.
- **Audit Logs estritamente append-only:** Proibir `UPDATE`/`DELETE` via RLS e usar trigger `BEFORE INSERT` para sobrescrever `user_id`/`user_email` a partir de `auth.uid()` (nunca confiar na identidade enviada pelo cliente).
- **Funções `SECURITY DEFINER`:** Sempre definir `SET search_path = ''` e executar `REVOKE ALL ON FUNCTION ... FROM PUBLIC, anon;` explicitamente (o default do Postgres concede `EXECUTE` a `PUBLIC`, expondo a RPC a `anon`).
- **Integridade transacional:** Baixas de estoque/cautelas/vendas devem ocorrer em RPC com `SELECT ... FOR UPDATE` + constraints `CHECK (qtd >= 0)` para eliminar condições de corrida.

## 2. Notificações Automáticas (`pg_net` + `pg_cron` + Vault + Edge Function)

- **Schema de extensões:** Instalar `pg_net` explicitamente com:
  ```sql
  CREATE EXTENSION IF NOT EXISTS pg_net WITH SCHEMA extensions;
  ```
  Instalar em `public` gera alerta `extension_in_public` no Supabase Security Advisor.
- **Autenticação interna sem segredo hardcoded:**
  1. Armazenar um segredo randômico no Postgres Vault (`vault.create_secret(...)`).
  2. Criar função `verify_<app>_cron_secret(TEXT)` com `SECURITY DEFINER`, `SET search_path = ''`, revogada de `PUBLIC, anon, authenticated` (executável apenas via `service_role` dentro da Edge Function).
  3. A Edge Function (`verify_jwt: false`) aceita **ou** `x-cron-secret` válido no Vault (triggers `pg_net` / `pg_cron`) **ou** JWT de usuário Admin validado via `supabase.auth.getUser()` + checagem de papel no banco (disparo manual/teste no painel).
- **Envio de e-mail em Edge Functions (Deno):** Portas SMTP diretas (25/465/587) são bloqueadas em runtimes Edge — usar APIs HTTPS REST (**Brevo** `/v3/smtp/email` ou **Resend** `/emails`).
- **Normalização defensiva de `EMAIL_FROM`:** Remover aspas/espaços externos e extrair o endereço puro via regex antes de montar `{ name, email }`, evitando `HTTP 400 valid sender email required` quando secrets contêm aspas ou formato sem `< >`.
- **Deduplicação idempotente de lembretes:** Registrar cada disparo em tabela de log com `UNIQUE (entidade, entidade_id, gatilho)` e RLS de leitura somente para admins (escritas apenas via `service_role`), garantindo re-execução segura de jobs `pg_cron` sem spam duplicado.
