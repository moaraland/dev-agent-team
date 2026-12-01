---
name: dev-planning
description: >-
  Technical task decomposition, Fibonacci estimation, cross-plan collision
  detection, spike planning, and deploy-checklist authoring for development
  plans. Use when transforming confirmed user stories into actionable plans in
  docs/plans/.
---

# Dev Planning — Planejamento Técnico Orientado a Evidência

Estrutura o processo do `planner-agent` para detectar colisões entre planos, validar premissas contra o código vivo, separar spikes de medição real e explicitar passos operacionais de deploy.

## Regras Obrigatórias Antes de Escrever o Plano

1. **Auditoria do código real (não planejar de memória):**
   - Inspecione os arquivos reais que serão tocados (`Grep`/`Read`) — nunca presuma assinaturas, nomes de recursos, flags, env vars ou que um módulo auxiliar já exista.
   - Liste os testes existentes que hoje afirmam o comportamento oposto ao da nova story.
2. **Checagem de Colisão entre Planos:**
   - Leia os títulos/resumos de outros planos pendentes em `docs/plans/` e verifique se dois planos alteram a mesma assinatura de função, o mesmo prompt, a mesma tabela/fila/pasta externa ou a mesma variável de ambiente. Registre em `## Colisões e Impacto em Planos Existentes`.
3. **Regra Determinístico-Primeiro (quando envolve IA/LLM):**
   - Consulte `.claude/skills/llm-engineering/SKILL.md`. Se a story exige garantia rígida (bloqueio de informação, resposta fixa, precedência, dedupe, validação de enum), planeje **código determinístico**, nunca "mais uma linha no prompt principal".
4. **Spikes de Medição Real:**
   - Sempre que a arquitetura depender de comportamento empírico de um LLM, de uma API externa (ex.: paginação/limites de busca, IDs após movimentação, limites de tokens) ou do formato real de um PDF/HTML, crie uma **Tarefa Spike** no início do plano com hipótese falsificável e saída documentada.
5. **Quebra de Épicos Disfarçados:**
   - Se a soma de pontos de uma única história chegar a **21+**, divida explicitamente em **Entregas independentes** (ex.: Entrega 1 fundação testável, Entrega 2 ativação) para evitar PRs gigantes e deploys bloqueados.
6. **Separação de Testes Determinísticos vs. Pagos/Externos:**
   - Toda tarefa de implementação deve especificar o que vai para a suíte determinística (CI, custo zero) e o que exige validação paga/real (eval de LLM ou ambiente real).
7. **Checklist Operacional de Deploy:**
   - Se a mudança altera env vars, cron, nomes de recursos externos, `Dockerfile`/allowlist, ou requer regenerar cache/índice, adicione seção explícita `## Checklist de Deploy e Operação`.

## Referências
- `references/plan-template.md` — formato padrão do plano + escala Fibonacci
