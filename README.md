# Dev Agent Team

Um kit enxuto, modular e multi-LLM de **subagentes especializados** e **skills de engenharia** para conduzir um projeto de software **do zero (da ideia ao MVP)** ou **evoluir sistemas já em produção** com disciplina, testes reais e segurança.

Compatível com **Claude Code (v2.1.277+), OpenAI Codex, Cursor, Windsurf, Antigravity, Gemini CLI e GitHub Copilot**:
- **`AGENTS.md`** é a fonte canônica única de orquestração e convenções — lida nativamente por todas essas ferramentas (no Claude Code, basta não manter um `CLAUDE.md` na raiz para que o `AGENTS.md` seja carregado automaticamente; você pode confirmar com `/memory`).
- **`.claude/agents/`** e **`.claude/skills/`** concentram papéis, templates e checklists em um único lugar.

---

## Dois modos de uso

### 1. Começar um projeto do zero (Greenfield — da ideia ao código)
Você não precisa ter código, arquitetura nem documentação pronta para usar este kit. Basta ter uma ideia ou problema de negócio:

```text
Ideia inicial
  → po-agent       (entrevista guiada, define escopo/MVP, guardrails e escreve docs/stories/)
  → Checkpoint     (você confirma decisões e prioridades)
  → planner-agent  (define fundação técnica, spikes, ordem de execução e escreve docs/plans/)
  → dev-agent      (constrói tarefa por tarefa com TDD e boas práticas desde o 1º commit)
  → qa-agent       (valida critérios de aceitação, edge cases e evals de IA)
  → reviewer-agent (revisa diff, segurança, privacidade e prontidão antes de publicar)
```

> Exemplo de primeiro prompt em um repositório vazio:
> *"Quero iniciar um projeto novo para [descreva sua ideia]. Acione o `po-agent` para levantar e refinar os requisitos comigo e depois o `planner-agent` para montar o plano inicial."*

### 2. Evoluir um projeto existente ou em produção (Brownfield)
Em repositórios que já têm código, histórico e usuários reais, os mesmos agentes leem primeiro o contexto existente (`AGENTS.md`, `MEMORY.md`, ADRs, código e testes) para entregar novas features e correções sem quebrar o que já funciona.

---

## Por que este kit existe

A maioria dos repositórios de agentes cai em um de dois extremos: prompts genéricos demais ("você é um dev sênior") ou pacotes gigantes com 100+ personas que poluem o contexto e se sobrepõem.

Este repositório foca em **6 papéis objetivos** e **6 skills de alta alavancagem**, nascidas de problemas reais de engenharia para evitar retrabalho tanto **no início do projeto** quanto **em produção**:

| Desafio comum em projetos de software e IA | Como este kit resolve |
|---|---|
| **Começar codando sem clareza de requisitos** (ideia vaga, escopo inflado, domínio presumido, stories contradizendo decisões) | `po-agent` + `po-discovery` (discovery guiado para projetos novos, grounding obrigatório em projetos existentes, Guardrails e Perguntas Abertas com default) |
| **Planos desorganizados, colisões e épicos disfarçados** (tarefas grandes demais, dependências ocultas, testes antigos quebrando) | `planner-agent` + `dev-planning` (fundação inicial para greenfield, auditoria de colisões para brownfield, quebra obrigatória em entregas ≥21 pts e spikes) |
| **Prompts monolíticos frágeis** (regras concorrentes degradando acurácia, LLM tentando substituir lógica determinística) | `llm-engineering` + `dev-agent` + `qa-agent` (árvore determinístico-primeiro, classificadores isolados, protocolo estatístico N≥20–30) |
| **Testes e análises com "falsa confiança"** (erros engolidos virando "0 problemas", queries validadas em tabela vazia, testes circulares, HTML/regex frágil, mocks vazando) | `rigorous-verification` + `qa-agent` + `reviewer-agent` (controle positivo/negativo obrigatório, higiene HTML/regex, isolamento estrito de rede) |
| **Deploys frágeis e drift operacional** (contagens memorizadas erradas, rollback quebrado, CI sem checkout, cache segurando env var antiga, docs defasados) | `safe-deploy-ops` + `reviewer-agent` (pre-flight verificado no código real, allowlists, rollback plano autocontido, pós-deploy via JSON) |
| **Segurança e privacidade entrando tarde** (auth aberta, OpenAPI exposto, dados sensíveis no Git, PII em logs, vazamento de system prompt) | `security-lgpd-guard` + `reviewer-agent` (fail-closed, corte de PII/LGPD desde o dia 1, proteção contra prompt injection e vazamento de instruções internas) |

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
    │   ├── po-agent.md                           # Product Owner: discovery do zero ou com grounding, INVEST+G, guardrails e anti-churn
    │   ├── planner-agent.md                      # Tech Lead: fundação inicial ou evolução, decomposição Fibonacci, spikes e colisões
    │   ├── dev-agent.md                          # Engenheiro: TDD, determinístico-primeiro, helpers compartilhados
    │   ├── qa-agent.md                           # QA & Eval: matriz de aceite, edge cases hostis, eval estatístico de LLM
    │   ├── reviewer-agent.md                     # Staff/Security Reviewer: revisão de diff em contexto limpo
    │   └── critic-agent.md                       # Crítico Cego: julgamento independente contra barra formal (sem corrigir)
    └── skills/
        ├── po-discovery/                         # Discovery (projeto novo e existente), template de story e checklist INVEST+G
        ├── dev-planning/                         # Planejamento técnico, template de plano e escala Fibonacci
        ├── llm-engineering/                      # Determinístico-primeiro, isolamento de prompt e eval N>=20-30
        ├── rigorous-verification/                # Bloqueio de falsos positivos/negativos, HTML/regex e mocks isolados
        ├── safe-deploy-ops/                      # Pre-flight, allowlists, rollback autocontido e armadilhas de CLI/OS
        └── security-lgpd-guard/                  # Fail-closed, privacidade/PII, prompt injection e proteção de prompt
```

---

## Como usar

### Opção A — Iniciar um projeto novo do zero
1. Crie a pasta do seu projeto e copie para a raiz:
   - `AGENTS.md`
   - `.claude/` *(agentes e skills)*
2. *(Opcional)* Se já souber stack e restrições, preencha `## Contexto do Projeto` no `AGENTS.md` usando [`templates/project-context-template.md`](templates/project-context-template.md). Se ainda estiver na fase de ideia, **pode deixar em branco** — o próprio `po-agent` vai te entrevistar e ajudar a preencher.
3. Comece pedindo:
   - *"Quero iniciar um projeto novo de [ideia]. Vamos levantar e refinar os requisitos com o `po-agent`."*
   - Depois de aprovar as stories: *"Agora acione o `planner-agent` para montar o plano inicial de desenvolvimento."*
   - Depois de aprovar o plano: *"Execute a Entrega 1 do plano."*

### Opção B — Instalar em um projeto já existente
1. Copie `AGENTS.md` e `.claude/` para a raiz do repositório *(se houver um `CLAUDE.md` antigo, remova ou mova-o para que o Claude Code carregue `AGENTS.md` nativamente — confirme com `/memory`)*.
2. Preencha `## Contexto do Projeto` no `AGENTS.md` com o domínio real, stack, comandos de teste e guardrails do projeto.
3. Mantenha um `MEMORY.md` na raiz para decisões cronológicas e acione o fluxo completo (*"Planeje uma feature para..."*, *"Implemente a tarefa N..."*, *"Revise o diff..."*) ou qualquer agente isoladamente.

---

## Personalização

- **Outro idioma:** os agentes e checklists estão em PT-BR por padrão; para projetos em inglês ou outro idioma, ajuste a regra de idioma no `AGENTS.md` e nos agentes.
- **Ferramentas que leem `.agents/skills/`:** se o seu agente preferir `.agents/skills/` em vez de `.claude/skills/`, basta copiar ou criar symlink mantendo os mesmos nomes de pasta e atualizar os caminhos no `AGENTS.md`.
- **Extensão com Gauntlet Loop (opcional):** o `critic-agent.md` é compatível com barras customizadas em `.claude/skills/gauntlet-loop/` caso você utilize o padrão Gauntlet Loop no projeto.
