---
name: software-data-protection
description: >-
  Proteção proativa de softwares e dados desde o projeto: Privacy-by-Design e LGPD/GDPR (minimização,
  consentimento na API, pseudonimização, DSAR e exclusão verificável), criptografia padrão, controle
  de acesso fail-closed, higiene/rotação de segredos e validação de API e performance.
---

# Proteção de software e dados (`software-data-protection`)

Diretriz defensiva para construir sistemas seguros por padrão, com proteção real de dados pessoais e credenciais desde o código até o banco e os logs.

## Referências sob demanda

Consulte o módulo específico da etapa atual:
1. Privacidade em código, LGPD/GDPR e ciclo de vida de PII: [`references/privacy-lgpd-engineering.md`](references/privacy-lgpd-engineering.md).
2. Arquitetura segura, criptografia, acesso e higiene de segredos: [`references/secure-by-design-and-secrets.md`](references/secure-by-design-and-secrets.md).
3. Contratos de API e orçamento de performance: [`references/api-and-performance-qa.md`](references/api-and-performance-qa.md).

## Regras invioláveis

1. O dado mais barato e seguro de proteger é o que não é coletado: exija finalidade e base legal antes de persistir dados pessoais.
2. Nunca implemente criptografia caseira nem fallbacks inseguros para segredos (`JWT_SECRET || "dev"`); falhe fechado (*fail-closed*) e mantenha segredos fora do código e do frontend.
3. Toda chave ou senha exposta em repositório ou cliente está comprometida desde o commit e exige rotação na origem além da remoção no código.

## Integração automática (Handoffs)

- **Auditoria ofensiva e verificação**: combinar com `security-audit` ao inspecionar código existente em busca de fronteiras violadas.
- **Banco de dados e backups**: alinhar retenção, backups testados e *expand-and-contract* com `db-sre-engineering`.
- **Fechamento e commits**: validar ausência de segredos e padrões proibidos via `git-hygiene`.
