# Engenharia de privacidade, LGPD e ciclo de vida de dados pessoais

Uma política de privacidade é apenas uma promessa; este guia garante que o código realmente a cumpra em bancos, logs, caches e backups.

## 1. Inventário, minimização e base legal

1. Mapeie onde cada dado pessoal (PII) nasce, trafega e é armazenado (tabelas principais, índices de busca, filas, caches, analytics e logs).
2. Aplique minimização de dados na entrada da API: rejeite ou descarte campos extras que não tenham finalidade explícita e base legal documentada (LGPD/GDPR — contrato, obrigação legal, legítimo interesse avaliado ou consentimento granular).
3. Faça a camada de execução honrar preferências de consentimento: se o usuário desativou telemetria ou marketing, bloqueie o envio na origem em vez de apenas gravar uma flag ignorada.

## 2. Proteção técnica e retenção

Use pseudonimização ou tokenização ao enviar dados para ambientes analíticos, configure prazos de retenção com limpeza automática (TTL/expurgo agendado) e nunca registre e-mails, CPFs, tokens ou payloads privados completos em logs de aplicação.

## 3. Direito de acesso e exclusão verificável (DSAR)

Construa fluxos reproduzíveis de exportação e exclusão (ou anonimização irreversível) que alcancem todos os serviços, réplicas, caches e buckets dependentes, emitindo trilha de auditoria que comprove o apagamento sem manter o dado original no registro de auditoria. Para operações de alto risco, avalie impacto (DPIA/RIPD) antes do lançamento e prepare resposta a incidentes dentro da janela regulatória (72 horas no padrão GDPR/ANPD).
