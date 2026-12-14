# Arquitetura segura por padrão e higiene de segredos

Use estas regras ao projetar autenticação, autorização, criptografia e gerenciamento de credenciais em qualquer software novo.

## 1. Criptografia e validação de entrada

1. Em trânsito, exija TLS 1.3 (ou HTTPS estrito com HSTS); em repouso, use algoritmos consolidados como AES-256-GCM com nonce único por mensagem ou criptografia gerenciada por KMS.
2. Para senhas, use exclusivamente Argon2id (ou bcrypt com custo adequado), nunca SHA-256/MD5 puro; nunca crie primitivas próprias de criptografia ou geração de aleatoriedade (use `secrets` / `crypto.randomBytes` / CSPRNG do sistema).
3. Valide e sanitize toda entrada externa em cada fronteira de confiança (cliente, API, fila e banco) usando queries parametrizadas e lista positiva (*allowlist*).

## 2. Controle de acesso e falha segura

1. Adote *default deny* em rotas, CORS, CSP e permissões; verifique posse e autorização do recurso em toda operação de leitura/escrita para bloquear IDOR e BOLA, sem confiar em papéis editáveis pelo cliente (ex.: `user_metadata`).
2. Nunca crie fallbacks inseguros como `os.getenv("JWT_SECRET", "secret")`; se uma credencial obrigatória faltar, o serviço deve recusar iniciar.
3. Mensagens de erro ao usuário jamais devem expor stack traces, caminhos internos, esquemas SQL ou versões de runtime.

## 3. Ciclo de vida de segredos e resposta a vazamentos

Mantenha credenciais em cofre/gerenciador (Vault, Cloud KMS, SOPS+Age ou variáveis exclusivas de servidor), preferindo tokens curtos com menor privilégio por serviço em vez de chaves globais permanentes. Nunca coloque segredos ou chaves `service_role` em bundles frontend ou prefixos públicos (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `EXPO_PUBLIC_`). Caso uma credencial entre em commit ou log, trate-a como queimada imediatamente: rotacione na origem do provedor primeiro, remova do código e limpe o histórico.
