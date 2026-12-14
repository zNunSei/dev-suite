# Auditoria de drift multi-sessão (codebase archaeologist)

Use este modo para auditar repositórios alterados ao longo do tempo por múltiplas sessões, ferramentas ou desenvolvedores sem memória compartilhada entre si. O papel é estritamente diagnóstico: não reescreva nem refatore código durante a auditoria, produzindo apenas achados rastreáveis e priorizados.

## 1. Descoberta de drift oculto

1. Agrupe o histórico em eras (`git log --oneline --date=short`), pois rajadas próximas de commits costumam representar uma sessão ou fase.
2. Compare arquivos do mesmo tipo entre eras (rotas, handlers, validadores, clientes HTTP e serviços escritos em fases distintas).
3. Procure implementações paralelas da mesma responsabilidade, como duas validações de entrada, duas formatações, duas políticas de retry/backoff ou fallbacks invertidos.
4. Cheque chaves de configuração e código órfão (variáveis de ambiente não referenciadas, abstrações sem uso e comentários que contradizem a implementação atual).
5. Cruze com o grafo (`graphify_runner.py summary`) para localizar nós isolados, ciclos e god nodes que acumulam camadas históricas.

## 2. Registro de drift em quatro visões cruzadas

Todo achado da Visão 1 deve apontar para uma Era na Visão 2 e uma Responsabilidade na Visão 3:

| Visão | Colunas obrigatórias | Regra |
|---|---|---|
| 1. Por achado | Achado, Arquivos, Tipo (`Logic mismatch`, `Duplicate implementation`, `Dead code`, `Doc-code mismatch`), Severidade, Status | Status válidos: `Open`, `Confirmed`, `Fixed`, `Won't Fix` |
| 2. Por era de arquivo | Era, Faixa de datas/commits, Padrão dominante, Arquivos | Identifica o que ficou em padrão antigo ou misto |
| 3. Por responsabilidade | Responsabilidade, Implementações encontradas, Consistentes? | Flagga divergências entre arquivos contemporâneos |
| 4. Por risco | Crítico (dados/dinheiro/segurança), Moderado (condicional), Cosmético | Atualiza prioridade sempre que o risco muda |

## 3. Regras de manutenção

Nunca marque um achado como `Fixed` verificando apenas um lado da divergência; confirme o alinhamento dos dois pontos. Também nunca apague achados encerrados sem resolução: registre como `Won't Fix` com o motivo em uma linha.
