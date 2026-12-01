# Dev Agent Team

Um kit enxuto, modular e multi-LLM de **subagentes especializados** e **skills de engenharia** desenhado para times de desenvolvimento assistido por IA — construído a partir de lições reais de sistemas em produção (APIs, pipelines de dados, automações e aplicações com LLMs).

Compatível com **Claude Code (v2.1.277+), OpenAI Codex, Cursor, Windsurf, Antigravity, Gemini CLI e GitHub Copilot**:
- **`AGENTS.md`** é a fonte canônica única de orquestração e convenções — lida nativamente por todas essas ferramentas (no Claude Code, basta não manter um `CLAUDE.md` na raiz para que o `AGENTS.md` seja carregado automaticamente; você pode confirmar com `/memory`).
- **`.claude/agents/`** e **`.claude/skills/`** concentram papéis, templates e checklists em um único lugar.

---

## Por que este kit existe

A maioria dos repositórios de agentes cai em um de dois extremos: prompts genéricos demais ("você é um dev sênior") ou pacotes gigantes com 100+ personas que poluem o contexto e se sobrepõem.

Este repositório foca em **6 papéis objetivos** e **6 skills de alta alavancagem**, criadas especificamente para eliminar modos de falha recorrentes em produção:

| Modo de falha recorrente | Como este kit previne |
|---|---|
| **Discovery raso e churn de planos** (domínio presumido, regras descobertas tarde, stories contradizendo código existente) | `po-agent` + `po-discovery` (grounding obrigatório no repo, seção de Guardrails, Impacto em Stories Anteriores e Perguntas Abertas com default) |
| **Colisões entre planos e épicos disfarçados** (dois planos alterando o mesmo contrato, testes antigos quebrando sem aviso) | `planner-agent` + `dev-planning` (auditoria de colisões, quebra obrigatória em entregas ≥21 pts, spikes de medição real) |
| **Prompts monolíticos frágeis** (regras concorrentes degradando acurácia, LLM tentando substituir regras determinísticas) | `llm-engineering` + `dev-agent` + `qa-agent` (árvore determinístico-primeiro, classificadores isolados, protocolo estatístico N≥20–30) |
| **Testes e análises com "falsa confiança"** (erros engolidos virando "0 problemas", queries validadas em tabela vazia, testes circulares, HTML/regex frágil, mocks vazando para APIs pagas) | `rigorous-verification` + `qa-agent` + `reviewer-agent` (controle positivo/negativo obrigatório, higiene HTML/regex, isolamento estrito de rede) |
| **Deploys frágeis e drift operacional** (contagens memorizadas erradas, rollback quebrado, CI sem checkout, cache segurando env var antiga, docs defasados) | `safe-deploy-ops` + `reviewer-agent` (pre-flight verificado no código real, allowlists, rollback plano autocontido, pós-deploy via JSON) |
| **Segurança e privacidade entrando tarde** (auth aberta, OpenAPI exposto, dados sensíveis no Git, PII em logs, vazamento de system prompt) | `security-lgpd-guard` + `reviewer-agent` (fail-closed, corte de PII/LGPD, proteção contra prompt injection e vazamento de instruções internas) |

---

## Estrutura

```text
dev-agent-team/
├── AGENTS.md                                     # Orquestração canônica multi-LLM: PO → Planner → Dev → QA → Reviewer (+ Critic)
├── README.md                                     # Este guia
├── .gitignore                                    # Protege .env e settings locais
├── templates/
│   └── project-context-template.md               # Bloco `## Contexto do Projeto` para preencher em cada projeto
└── .claude/
    ├── agents/
    │   ├── po-agent.md                           # Product Owner: discovery com grounding, INVEST+G, guardrails e anti-churn
    │   ├── planner-agent.md                      # Tech Lead: decomposição Fibonacci, colisões, spikes e deploy checklist
    │   ├── dev-agent.md                          # Engenheiro: TDD, determinístico-primeiro, helpers compartilhados
    │   ├── qa-agent.md                           # QA & Eval: matriz de aceite, edge cases hostis, eval estatístico de LLM
    │   ├── reviewer-agent.md                     # Staff/Security Reviewer: revisão de diff em contexto limpo
    │   └── critic-agent.md                       # Crítico Cego: julgamento independente contra barra formal (sem corrigir)
    └── skills/
        ├── po-discovery/                         # Grounding, template de story e checklist INVEST+G
        ├── dev-planning/                         # Planejamento técnico, template de plano e escala Fibonacci
        ├── llm-engineering/                      # Determinístico-primeiro, isolamento de prompt e eval N>=20-30
        ├── rigorous-verification/                # Bloqueio de falsos positivos/negativos, HTML/regex e mocks isolados
        ├── safe-deploy-ops/                      # Pre-flight, allowlists, rollback autocontido e armadilhas de CLI/OS
        └── security-lgpd-guard/                  # Fail-closed, privacidade/PII, prompt injection e proteção de prompt
```

---

## Como usar em um projeto

1. **Copie os arquivos para a raiz do seu repositório:**
   - `AGENTS.md` *(remova qualquer `CLAUDE.md` antigo na raiz para que o Claude Code carregue `AGENTS.md` nativamente — confira com `/memory`)*
   - `.claude/` *(agentes e skills)*
2. **Preencha a seção `## Contexto do Projeto`** no final do `AGENTS.md` usando [`templates/project-context-template.md`](templates/project-context-template.md). Esse passo é obrigatório para evitar que agentes presumam domínio, stack ou regras de negócio.
3. **Crie um `MEMORY.md` na raiz do projeto** (para decisões cronológicas e incidentes) e as pastas de artefatos (`docs/stories/`, `docs/plans/`, `docs/reviews/`).
4. **Acione o fluxo conforme a etapa:**
   - Planejamento completo: *"Planeje uma feature para [descrição]"* → `po-agent` → checkpoint humano → `planner-agent`
   - Entrega técnica: *"Implemente a entrega X do plano [slug]"* → `dev-agent` → `qa-agent` → `reviewer-agent`
   - Revisão cega independente: *"Critique esta story/plano"* → `critic-agent`

---

## Personalização

- **Outro idioma:** os agentes e checklists estão em PT-BR por padrão; para projetos em inglês ou outro idioma, ajuste a regra de idioma no `AGENTS.md` e nos agentes.
- **Ferramentas que leem `.agents/skills/`:** se o seu agente preferir `.agents/skills/` em vez de `.claude/skills/`, basta copiar ou criar symlink mantendo os mesmos nomes de pasta e atualizar os caminhos no `AGENTS.md`.
- **Extensão com Gauntlet Loop (opcional):** o `critic-agent.md` é compatível com barras customizadas em `.claude/skills/gauntlet-loop/` caso você utilize o padrão Gauntlet Loop no projeto.
