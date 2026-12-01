# Contexto do Projeto — Template para Novos Projetos

> Copie e preencha este bloco na seção `## Contexto do Projeto` do `AGENTS.md` ao instalar este kit em qualquer repositório.

```markdown
## Contexto do Projeto
- **Projeto / Domínio real:** [Nome do projeto e domínio exato de negócio — evite termos genéricos]
- **Objetivo do sistema:** [Resumo em 2-3 linhas do problema que resolve e quem usa]
- **Stack e Infra:** [Linguagem, framework, banco, cloud, APIs/LLMs, observabilidade]
- **Guardrails inegociáveis do negócio:**
  - [O que NUNCA pode acontecer em regras de negócio]
  - [Restrições de segurança / privacidade / PII / LGPD]
  - [Fonte da verdade para catálogo, políticas ou regras de domínio]
- **Comandos de teste:**
  - Determinísticos (CI, custo zero): `[comando]`
  - Integração / LLM / E2E: `[comando]`
- **Deploy suportado:** [CI/CD ou script oficial + comandos proibidos]
- **Fonte histórica de decisões:** `MEMORY.md` / `docs/architecture/` / ADRs
```
