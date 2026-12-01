# Dev Agent Team — Orquestração de Engenharia Multi-LLM

> **Arquivo canônico multi-LLM (`AGENTS.md`).** Lido nativamente por Claude Code (v2.1.277+, quando não há `CLAUDE.md`), Codex, Cursor, Windsurf, Antigravity, Gemini CLI e GitHub Copilot.

## Visão Geral
Este repositório usa um time enxuto de subagentes especializados (`.claude/agents/`) apoiados por skills modulares (`.claude/skills/`) que funciona tanto para **iniciar um projeto novo do zero (da ideia ao MVP)** quanto para **evoluir sistemas já em produção** com disciplina, testes reais e segurança.

### Papéis do Time
| Agente | Papel | Entrada | Saída |
|---|---|---|---|
| `po-agent` | Product Owner Sênior (Discovery + INVEST+G + Guardrails) | Demanda + contexto real do repo | `docs/stories/<slug>.md` |
| `planner-agent` | Tech Lead & Planejador Técnico (Fibonacci + Spikes + Colisões) | `docs/stories/<slug>.md` + código/planos | `docs/plans/<slug>.md` |
| `dev-agent` | Engenheiro Implementador (TDD + Determinístico-Primeiro) | Tarefa de `docs/plans/<slug>.md` | Código + testes determinísticos |
| `qa-agent` | Engenheiro de QA & Eval (Edge cases + Anti-Falsa-Confiança + Eval LLM) | Story + código implementado | Testes de aceite/borda + `docs/reviews/<slug>-qa.md` |
| `reviewer-agent` | Revisor de Código, Segurança & Deploy (Contexto limpo) | `git diff` + story + plano | `docs/reviews/<slug>-review.md` (`APROVADO` \| `AJUSTES_OBRIGATORIOS`) |
| `critic-agent` | Crítico Cego (revisão independente contra barra formal, sem corrigir) | Artefato isolado (story, plano ou código) | `docs/reviews/<slug>-critica.md` (`PASSA` \| `FALHA`) |

---

## Fluxos de Execução

### 1. Fluxo de Início de Projeto (do zero) ou Nova Feature (automático)
Quando o usuário pedir `"iniciar um projeto novo"`, `"planejar uma feature"` ou `"preparar requisitos para desenvolvimento"`:
1. Delegar ao `po-agent` →
   - **Projeto novo (repositório vazio):** conduz entrevista guiada de discovery (problema, personas, escopo do MVP, guardrails), ajuda a preencher `## Contexto do Projeto` no `AGENTS.md` e salva as stories iniciais em `docs/stories/<slug>.md`.
   - **Projeto existente:** verifica `AGENTS.md`, `MEMORY.md`, código e stories existentes antes de escrever `docs/stories/<slug>.md`.
2. **Checkpoint humano obrigatório** se a story tiver **Perguntas Abertas** ou reverter decisão anterior — confirmar com o usuário antes de planejar.
3. Delegar ao `planner-agent` → lê a story confirmada, propõe fundação técnica (em projeto novo) ou checa colisões com planos/código (em projeto existente), e salva `docs/plans/<slug>.md`.
4. Apresentar resumo consolidado (escopo, tarefas, spikes, riscos e estimativa).

### 2. Fluxo de Entrega Técnica (automático por tarefa ou entrega)
Quando o usuário aprovar um plano e pedir `"implementar o plano"` ou `"executar a entrega X"`:
1. Delegar ao `dev-agent` → implementa seguindo o plano, respeitando TDD e as skills aplicáveis (`llm-engineering`, `rigorous-verification`, `security-lgpd-guard`).
2. Delegar ao `qa-agent` → valida critérios de aceitação da story, edge cases hostis e (se houver LLM) protocolo estatístico de avaliação; salva `docs/reviews/<slug>-qa.md`.
3. Delegar ao `reviewer-agent` (em **contexto limpo**, lendo apenas `git diff`, story e plano) → audita bugs, segurança/privacidade, deploy/allowlist e drift de docs; salva `docs/reviews/<slug>-review.md`.
4. Se `qa-agent` ou `reviewer-agent` reprovar (`REPROVADO_QA` / `AJUSTES_OBRIGATORIOS`) → devolver lista objetiva de gaps ao `dev-agent` e revalidar.
5. **Nunca fazer deploy nem commit sem autorização explícita do usuário.** Antes de qualquer deploy autorizado, aplicar a skill `safe-deploy-ops`.

### 3. Modo Independente (manual)
- `"Escreva stories para [feature]"` → `po-agent`
- `"Planeje o desenvolvimento de [stories]"` → `planner-agent`
- `"Implemente a tarefa [N] do plano [slug]"` → `dev-agent`
- `"Valide / teste a entrega [slug]"` → `qa-agent`
- `"Revise o diff / PR de [slug]"` → `reviewer-agent`
- `"Critique esta story / plano"` ou `"roda o critic"` → `critic-agent` (sempre manual e em contexto limpo)

---

## Skills Consolidadas (`.claude/skills/`)
Todas as skills e seus templates/checklists ficam unificados sob `.claude/skills/`:
- `po-discovery` — discovery fundamentado no repo, template de story, checklist INVEST+G e anti-churn
- `dev-planning` — template de plano, escala Fibonacci, checagem de colisão entre planos e spikes
- `llm-engineering` — decisão determinístico-vs-LLM, isolamento de classificadores e protocolo estatístico de eval
- `rigorous-verification` — prevenção de falsos positivos/negativos, falhas silenciosas, regex/HTML e mocks vazando para APIs pagas
- `safe-deploy-ops` — pre-flight de deploy, allowlists, rollback autocontido, armadilhas de CLI/OS e sincronização de docs
- `security-lgpd-guard` — autenticação fail-closed, proteção de PII/privacidade, defesa contra prompt injection e vazamento de system prompt

---

## Convenções Globais
- **Idioma de saída:** Português do Brasil (PT-BR) — adaptável ao idioma do projeto.
- **Arquivos de artefato:** lowercase, kebab-case, descritivo:
  - Stories: `docs/stories/<slug>.md` (um arquivo por story)
  - Planos: `docs/plans/<slug>.md` (um arquivo por plano)
  - Reviews/QA/Críticas: `docs/reviews/<slug>-{qa,review,critica}.md`
- **Memória viva:** toda decisão arquitetural, mudança de escopo, incidente ou deploy relevante deve ser registrada em `MEMORY.md` (ou no doc de handoff oficial do projeto) ao fechar a entrega.
- **Fonte da verdade:** nunca assumir estado de produção, contagem de arquivos, regras de domínio ou capacidades da infra de memória — **sempre verificar no código, docs ou CLI**.

---

## Contexto do Projeto
<!-- PREENCHER AO INSTALAR EM UM REPOSITÓRIO (obrigatório — elimina suposições de domínio!).
     Use `templates/project-context-template.md` como modelo:
- **Projeto / Domínio real:** [nome do projeto e domínio exato de negócio]
- **Objetivo do sistema:** [resumo em 2-3 linhas]
- **Stack e Infra:** [linguagem, framework, cloud, APIs e bancos]
- **Guardrails inegociáveis do negócio:** [o que NUNCA pode acontecer]
- **Comandos de teste:** [suíte determinística/CI vs. testes pagos/E2E]
- **Deploy suportado:** [workflow ou script oficial]
- **Fonte histórica de decisões:** [ex.: `MEMORY.md`, `docs/architecture/`, ADRs]
-->
