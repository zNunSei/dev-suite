# React — Performance e Padrões de Composição

Guia técnico enxuto para aplicações React 18/19, Vite e Next.js (baseado em `vercel-labs/agent-skills`). Complementa os pilares visuais e de movimento de `design-suite`.

## 1. Eliminação de waterfalls

- **Paralelize I/O independente:** substitua `await` sequenciais por `Promise.all([...])` quando uma requisição não depender do resultado da outra.
- **Adie `await` até o ramo que precisa do dado:** evite bloquear o retorno de uma função com um `await` só usado em um `if` opcional.
- **Fetching no servidor/loader:** em apps com Server Components ou loaders de rota, inicie promises cedo e passe apenas dados serializáveis necessários ao cliente.
- **Prevenção de duplo envio:** mantenha estado explícito (`Idle` → `Loading` → `Success/Error`) e desabilite submissão durante mutações em andamento.

## 2. Bundle size e carregamento

- **Evite barrel imports pesados:** prefira importações diretas de ícones e utilitários quando o bundler não garantir *tree-shaking* agressivo.
- **Lazy load de módulos pesados:** use `React.lazy` + `Suspense` (ou dynamic `import()`) para modais complexos, editores, mapas e bibliotecas de gráficos fora da dobra inicial.
- **Prefetch intencional:** carregue chunks de rotas prováveis em `onMouseEnter`/`onFocus` apenas quando melhorar percepção de velocidade sem desperdiçar banda.

## 3. Re-renders e estado

- **Derive estado durante o render:** nunca use `useEffect` para sincronizar um valor que pode ser calculado diretamente a partir de `props` ou `state`.
- **Empurre estado para baixo:** mantenha estado efêmero (input, hover, modal local) no componente folha mais próximo para evitar re-renderizar árvores inteiras.
- **Refs para valores mutáveis sem UI:** use `useRef` para timers, flags de cancelamento e instâncias imperativas em vez de `useState`.
- **Memoização com critério:** aplique `React.memo`/`useMemo`/`useCallback` onde há profiling ou custo real (listas grandes, cálculos pesados, props passadas a filhos memoizados), sem espalhar por padrão.
- **Chaves estáveis em listas:** use IDs únicos e nunca índices de array em listas que podem reordenar, filtrar ou remover itens.

## 4. Composição em vez de explosão de props

- **Compound components:** em vez de `<Card hasHeader headerIcon showFooter footerAlign="right" />`, exponha subcomponentes composáveis (`<Card><Card.Header>...</Card.Header><Card.Footer>...</Card.Footer></Card>`).
- **Prefira `children` e slots explícitos:** permite que o consumidor altere layout sem inflar a API do componente com flags booleanas.
- **Separe variantes explícitas:** quando dois modos têm fluxos muito distintos (ex.: criação vs edição complexa), prefira dois componentes pequenos compartilhando helpers puros.
- **Contratos mínimos de props:** passe apenas os campos que o componente lê; em React 19, receba `ref` como prop comum sem `forwardRef`.
