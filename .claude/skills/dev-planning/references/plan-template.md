# Template de Plano de Desenvolvimento

Use este formato para todos os planos produzidos em `docs/plans/<slug>.md`.

```markdown
# Plano: [Nome da Feature/Entrega]

## Resumo
[2-3 frases descrevendo o que será construído, por quê e qual é a principal decisão técnica]

## Histórias Referenciadas
- `docs/stories/[slug].md` — [título da história] (status: confirmada em AAAA-MM-DD)
- *(Se aplicável)* `docs/stories/[slug-antigo].md` — [critério parcialmente revertido]

## Colisões e Impacto em Planos / Código Existente
- **Planos ativos/pendentes afetados:** [Nenhum — OU liste plano e ponto de colisão]
- **Testes existentes que afirmam o comportamento antigo:** [arquivo::teste ou "Nenhum"]
- **Decisão LLM vs. Determinístico (se aplicável):** [o que fica em código determinístico vs. o que usa LLM]

## Visão Geral

| História / Entrega | Complexidade | Tarefas |
|---|---|---|
| [Título] | [1/2/3/5/8/13] | [N] |

---

## [Título da User Story / Entrega]

**Complexidade:** [story points — Fibonacci]
**Abordagem:** [2-4 frases sobre a abordagem técnica alinhada às convenções do repo]

### Tarefas

#### 1. [Título da tarefa — ex.: Spike: medir X] — [story points]
- **O quê:** [descrição objetiva do que precisa ser feito]
- **Onde:** [arquivos/módulos reais confirmados no repo]
- **Validação:** [testes determinísticos vs. testes pagos/medição real]
- **Pronto quando:** [critério objetivo e verificável de conclusão]

#### 2. [Título da tarefa] — [story points]
- **O quê:** [descrição]
- **Onde:** [arquivos/módulos]
- **Validação:** [como provar que funciona e que falha se o bug existir]
- **Pronto quando:** [critério objetivo]

### Riscos e Dependências
- ⚠️ [Risco concreto, causa provável e mitigação]

### Ordem de Execução
1. Tarefa 1 (pré-requisito / spike)
2. Tarefas 2 e 3 (paralelas)
3. Tarefa 4 (integração e testes)
4. Tarefa 5 (atualização de docs/`MEMORY.md`)

---

## Checklist de Deploy e Operação (se aplicável)
- [ ] Novas variáveis de ambiente documentadas (`.env.example`, CI/CD) e **fail-closed**
- [ ] Novos arquivos runtime incluídos em allowlist (`Dockerfile`, `.gcloudignore`, `.funcignore`, zip)
- [ ] Passos manuais coordenados (ex.: renomear recurso externo, rodar script de cache, janela fora de horário)
- [ ] Plano de rollback confirmado

## Sugestão de Sprint / Entregas
- **Entrega 1:** [Tarefas A, B, C]
- **Entrega 2 (se >13 pts):** [Tarefas D, E]
```

## Escala de Estimativa (Fibonacci Story Points)

| Pontos | Esforço | Quando usar |
|---|---|---|
| **1** | ~1-2h | Trivial, sem incerteza |
| **2** | ~meio dia | Simples, bem entendido |
| **3** | ~1 dia | Pouca complexidade, abordagem clara |
| **5** | ~2-3 dias | Complexidade moderada |
| **8** | ~3-5 dias | Complexo, pode precisar de spike |
| **13** | ~1-2 semanas | Muito complexo, múltiplas incógnitas → avaliar divisão |
| **21** | ~2+ semanas | Épico disfarçado → **OBRIGATÓRIO** quebrar em entregas |

## Regras
1. Cada tarefa deve ser completável em 1-2 dias por um dev.
2. `"Pronto quando"` deve ser verificável objetivamente por comando, teste ou inspeção.
3. Nunca usar números fora da sequência Fibonacci (1, 2, 3, 5, 8, 13, 21).
4. Inclua tarefas de spike quando houver incerteza empírica (LLM, API externa, formato real de PDF/HTML).
5. Sempre inclua atualização de docs/`MEMORY.md` (sem apagar histórico) na última tarefa.
