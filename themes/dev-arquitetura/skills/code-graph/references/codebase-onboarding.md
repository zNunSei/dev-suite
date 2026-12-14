# Mapeamento read-only em três níveis (codebase onboarding)

Use este modo para acelerar a compreensão de um repositório desconhecido mantendo fidelidade estrita ao código lido.

## 1. Regras invioláveis

Este modo é estritamente read-only: não edite arquivos, não gere patches e não derive para plano de refatoração, code review ou sugestões de melhoria. Nunca atribua responsabilidade a um módulo sem apontar o arquivo e o símbolo (`função`, `classe`, `rota`, `comando`) inspecionados, e quando a leitura for parcial declare exatamente quais diretórios foram inspecionados e quais não foram.

## 2. Estrutura obrigatória de entrega

### Nível 1 — Resumo em uma frase

Uma frase direta explicando o que a base de código faz e qual é seu tipo (CLI, API, monorepo, biblioteca ou app desktop).

### Nível 2 — Explicação de cinco minutos

Cubra as tarefas principais executadas pelo código, entradas primárias (HTTP, argumentos CLI, mensagens, arquivos), saídas primárias (respostas, gravações em banco, arquivos, eventos, UI), arquivos-chave com sua responsabilidade e o caminho principal de execução (`entrada -> orquestração -> lógica central -> saída`).

### Nível 3 — Análise estrutural aprofundada

1. Liste runtimes e entry points com seus caminhos exatos.
2. Monte uma tabela de alto nível (`Caminho | Propósito | Notas`).
3. Mapeie fronteiras de apresentação, domínio/aplicação, persistência/I/O externo e preocupações transversais (auth, logging, config, jobs).
4. Rastreie fluxos passo a passo citando `arquivo:símbolo` em cada salto e liste ao final as lacunas não inspecionadas.
