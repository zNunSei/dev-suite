# Confiabilidade de sistemas e resposta a incidentes (SRE)

Use este guia para definir metas objetivas de disponibilidade, observabilidade e resposta operacional sem improviso.

## 1. SLOs e orçamentos de erro

1. Defina SLIs ligados à experiência do usuário (ex.: proporção de respostas `< 500` e latência `P95`/`P99` dentro do limite em janela móvel de 30 dias).
2. Use o orçamento de erro (*error budget*) para decidir prioridade: enquanto houver orçamento disponível, priorize entregas; quando o orçamento queimar rápido, pause novas features e ataque confiabilidade.
3. Implante mudanças arriscadas com rollout progressivo (*canary* → percentual → geral) e caminho de rollback imediato.

## 2. Os quatro sinais dourados e observabilidade

Monitore latência (separando sucesso de erro), tráfego, taxa de erros e saturação de recursos (CPU, memória, disco, pool de conexões). Toda chamada entre serviços ou agentes deve propagar `trace_id` e logs estruturados sem vazar credenciais ou dados pessoais.

## 3. Protocolo de incidentes e post-mortem

Em incidentes P0/P1: contenha o impacto primeiro (rollback, feature flag ou *circuit breaker*), registre linha do tempo objetiva com horários e decisões tomadas, e conduza post-mortem sem caça a culpados (*blameless*), transformando a causa raiz em teste automatizado, alerta ou automação de *toil* recorrente.
