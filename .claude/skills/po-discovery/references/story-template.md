# Template de História de Usuário

Use este formato para todas as histórias produzidas em `docs/stories/<slug>.md`.

```markdown
# [Título curto e descritivo — máx. 10 palavras]

## História de Usuário

Como **[papel/perfil específico — nunca "usuário" genérico]**,
eu quero **[uma única ação clara]**,
para que **[benefício real de negócio]**.

## Critérios de Aceitação

- [ ] [Cenário principal — comportamento observável e verificável (sim/não)]
- [ ] [Variação relevante ou caso de borda / ambiguidade]
- [ ] [Comportamento em falha técnica / erro]
- [ ] [Limite, precedência ou idempotência / não-duplicação]

## Regras Inegociáveis e Guardrails
- **Nunca:** [proibição absoluta de negócio, segurança ou privacidade]
- **Fonte da verdade:** [documento, catálogo, sistema ou stakeholder que define o certo]

## Impacto em Stories e Decisões Anteriores
- [Nenhum impacto conhecido — OU liste explicitamente qual story/decisão/critério existente é alterado ou revertido parcialmente, para o `planner-agent` atualizar testes e docs]

## Notas
- **Dependências:** [outras stories, sistemas, aprovações ou passos manuais externos]
- **Fora do escopo:** [o que explicitamente NÃO entra nesta história]
- **Riscos conhecidos / premissas:** [o que ainda precisa ser confirmado na prática]
- **Contexto:** [referências a `MEMORY.md`, ADRs ou reuniões]

## Perguntas Abertas (remover/substituir por Decisões Confirmadas após checkpoint)
1. **[Tema]:** [pergunta objetiva] — *Default proposto:* [opção recomendada]
```

*(Quando o stakeholder responder, substitua `## Perguntas Abertas` por `## Decisões Confirmadas (AAAA-MM-DD)` registrando cada resposta sem apagar o contexto histórico.)*

## Regras do Template

1. **Título** — Máximo 10 palavras, descreve a ação do ponto de vista de quem opera/usa.
2. **Papel** — Específico (ex.: "analista de suporte", "gerente comercial", "operador de logística").
3. **Ação** — Uma única ação clara. Se tem `"e"` conectando dois objetivos independentes, separe em duas stories.
4. **Benefício** — Valor real de negócio, nunca reafirmação da ação.
5. **Critérios** — Mínimo 3, máximo 8. Cada checkbox é verificável com sim/não e sem prescrever código interno.
6. **Guardrails e Impacto** — Obrigatórios. Se não houver reversão nem proibição especial, escreva explicitamente "Nenhum impacto em stories anteriores" (provar que checou).
