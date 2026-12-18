# Dev Suite (`dev-suite`)

Suíte modular de engenharia de software para o Google Antigravity, organizada em três plugins temáticos sob `themes/` para carregamento sob demanda na interface de plugins.

## Módulos temáticos (`themes/`)

| Módulo (`plugin.json`) | Nome exibido na UI | Skills incluídas | Foco principal |
|---|---|---|---|
| `dev-arquitetura` | `Dev — Arquitetura, Rust & Banco de Dados` | `code-graph`, `rust-engineer`, `db-sre-engineering` | Grafo AST (Graphify, Codebase Archaeologist, Onboarding, Workflows), diagnóstico Rust/Windows via RTK, otimização SQL, migrações zero-downtime e SRE |
| `dev-frontend` | `Dev — Frontend, Design & UI/UX` | `design-suite`, `nano-banana-parallax` | Design systems (`DESIGN.md`, `SITE.md`), Astryx, Taste, Transitions, React Bits, parallax interativo, auditoria estática (`impeccable`), Finish Gate PASS/HOLD e simulação CRO por persona |
| `dev-seguranca-dados` | `Dev — Segurança, Proteção de Dados & QA` | `security-audit`, `software-data-protection`, `reverse-engineer-anything` | Auditoria de vulnerabilidades (OWASP, AI/LLM e apps vibe-coded), proteção proativa de software e dados (criptografia, segredos, PII/LGPD, contratos de API, P95) e engenharia reversa |

## Instalação

### Como submódulo do `agent-toolkit` (recomendado)

```powershell
git clone --recurse-submodules https://github.com/zNunSei/agent-toolkit.git C:\Agentes\agent-toolkit
cd C:\Agentes\agent-toolkit
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

O `setup.ps1` registra `plugins/dev-suite/themes/` em `~/.gemini/config/plugins.json`; a ativação ou desativação por sessão ocorre na UI do Antigravity (salva em `~/.gemini/config/config.json`).

### Uso independente

Clone `https://github.com/zNunSei/dev-suite.git` e registre os diretórios de `themes/` em `~/.gemini/config/plugins.json`.

## Licença

Distribuído sob as licenças MIT e Apache-2.0, preservando as licenças originais dos módulos de terceiros integrados (`code-graph`/Graphify e `reverse-engineer-anything`).
