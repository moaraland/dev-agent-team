# Checklist INVEST + Grounding (Barra de Story)

Valide TODA história contra estes critérios antes de entregar ao `planner-agent`.

## I — Independente
- [ ] A história entrega valor sozinha, sem depender de outra história inacabada?
- [ ] Se há dependência real, ela está explícita em `Dependências`?

## N — Negociável
- [ ] A história descreve O QUÊ e POR QUÊ, sem ditar a implementação interna?
- [ ] Os critérios de aceitação são comportamentais (não nomes de função ou bibliotecas)?

## V — Valiosa
- [ ] O benefício é um resultado real de negócio (não técnico/cosmético)?
- [ ] Um stakeholder não-técnico entenderia o valor?

## E — Estimável
- [ ] Um dev/Tech Lead consegue estimar sem adivinhar regras ocultas?
- [ ] O escopo e o `Fora do escopo` estão claros?
- [ ] Todas as perguntas bloqueantes estão listadas com default proposto (nada escondido)?

## S — Small (Pequena)
- [ ] A história cabe em um sprint (≤ 2 semanas, idealmente ≤ 13 story points)?
- [ ] Se é maior (ex.: mistura vários fluxos/entregas), foi quebrada?

## T — Testável
- [ ] Todo critério de aceitação é verificável com sim/não?
- [ ] Não há critérios subjetivos ("rápido", "intuitivo", "bom tom") sem métrica/exemplo observável?
- [ ] Cenários de erro, ambiguidade e não-duplicação estão cobertos?

## G — Grounded (Fundamentada no Projeto Real)
- [ ] Não há suposições de domínio/catálogo não verificadas contra a fonte oficial do repo?
- [ ] Regras inegociáveis (negócio, segurança, privacidade) estão explícitas?
- [ ] Reversões ou conflitos com stories/decisões anteriores estão sinalizados explicitamente?

## Sinais de Problema

| Sinal | Ação |
|---|---|
| Papel é "usuário" genérico | Especifique quem opera ou consome |
| Ação contém `"e"` unindo 2 objetivos | Separe em duas histórias |
| Benefício repete a ação | Busque o "por quê" real de negócio |
| Critério é subjetivo | Reescreva com comportamento observável |
| > 8 critérios | A história quase certamente é um épico — divida |
| Story assume capacidade de infra/API sem checar | Marque como premissa aberta ou cheque antes |
| Contraria story antiga sem aviso | Documente explicitamente em `Impacto em Stories Anteriores` |
