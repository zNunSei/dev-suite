# Design de Diagramas Técnicos e Fluxos

Guia enxuto para gerar diagramas legíveis em Mermaid, SVG ou Excalidraw (baseado em `cathrynlavery/diagram-design`, `excalidraw-diagram-generator` e `diagramming-processes`).

## 1. Escolha do tipo certo

- **Fluxo de decisão ou processo:** `flowchart LR` (poucas etapas) ou `flowchart TD` (muitas etapas/ramificações).
- **Interação temporal entre serviços/agentes:** `sequenceDiagram`.
- **Ciclo de vida / transições:** `stateDiagram-v2`.
- **Modelo de dados:** `erDiagram`.
- **Dependências / arquitetura em camadas:** `graph LR` com subgraphs por fronteira de confiança ou domínio.

## 2. Regras de legibilidade

- **Limite de densidade:** mantenha entre 6 e 14 nós por diagrama; acima disso, quebre em visão geral + diagramas de detalhe.
- **Uma direção dominante:** evite misturar setas cruzando em todas as direções.
- **Rótulos curtos e verbos ativos:** prefira "Valida JWT" a "Etapa de validação do token JWT do usuário".
- **Legenda explícita para fronteiras:** identifique claramente o que é externo, síncrono, assíncrono ou persistido.
- **Contraste e acessibilidade:** não dependa apenas de cor para diferenciar estados — use texto, formato de nó ou linha tracejada.

## 3. Checklist rápido antes de entregar

- Todos os caminhos de decisão têm saída rotulada (`Sim`/`Não`, `OK`/`Erro`).
- Nomes de serviços e tabelas batem exatamente com o código/documentação real.
- Em Mermaid, envolva rótulos com parênteses ou colchetes entre aspas duplas para evitar erro de parse.
