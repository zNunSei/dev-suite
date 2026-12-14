# Validação de contratos de API e orçamento de performance

Checklist prático para validar endpoints e desempenho antes de liberar software para usuários reais.

## 1. Matriz mínima de testes por endpoint

Para cada rota exposta, valide automaticamente: caminho feliz (payload e tipos corretos), falha de autenticação sem token ou token inválido (`401`/`403`), falha de autorização cruzada entre usuários/tenants (`403`), erro de validação com entrada malformada (`400`/`422`), recurso inexistente (`404`), limite de taxa em rajada (`429`) e regressão de contrato OpenAPI/JSON. Nunca use credenciais fixas no código dos testes; leia de ambiente seguro ou *fixtures* isoladas.

## 2. Orçamentos objetivos de performance

1. Backend: latência `P95 < 200 ms` e taxa de erro `< 0,1%` sob carga nominal, testando também degradação controlada sob pico (ex.: 5x–10x tráfego esperado com timeout e *rate limiting*).
2. Frontend (Core Web Vitals no percentil 75 em campo/mobile): `LCP <= 2,5 s`, `INP <= 200 ms` e `CLS <= 0,1`.
3. Toda otimização exige baseline medido antes da mudança e comparação controlada depois, sem aceitar regressões silenciosas.
