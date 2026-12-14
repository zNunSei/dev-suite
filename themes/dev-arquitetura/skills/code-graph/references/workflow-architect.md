# Arquitetura de workflows e árvores de fluxo

Use este modo antes de implementar sistemas complexos ou ao mapear fluxos implícitos já existentes no código, pensando em árvores e contratos antes de escrever código.

## 1. Descoberta de fluxos implícitos

Inspecione rotas/endpoints (cada entrada exposta inicia um fluxo), workers e jobs agendados, migrations de banco (ciclos de vida de entidades), arquivos de orquestração/IaC e configurações de ambiente. Para cada fluxo encontrado, documente o que dispara, o caminho feliz, todas as ramificações, o que ocorre em falha ou timeout e quem limpa o estado parcial.

## 2. Registro de workflows em quatro visões

| Visão | Colunas | Regra |
|---|---|---|
| 1. Por workflow | Workflow, Spec, Status, Gatilho, Ator principal | Status: `Approved`, `Review`, `Draft`, `Missing`, `Deprecated` |
| 2. Por componente | Componente, Arquivo(s), Workflows em que participa | Liga código aos fluxos que o atravessam |
| 3. Por jornada | Jornada (Cliente, Operador, Sistema), Workflows, Entrada | Conecta experiência ao backend |
| 4. Por estado | Entidade, Estados válidos, Transições permitidas e bloqueadas | Evita estados inválidos em runtime |

Marque imediatamente como `Missing` qualquer fluxo presente no código sem especificação documentada.

## 3. Especificação mínima por fluxo

Cada fluxo especificado precisa definir contrato de entrada e saída, condições de ramificação, timeouts, estratégia de retry e idempotência, caminho de recuperação em falha e estados observáveis para verificação em QA.
