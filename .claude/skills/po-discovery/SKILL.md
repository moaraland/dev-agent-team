---
name: po-discovery
description: >-
  Structured product discovery, grounded user-story writing, INVEST+G validation,
  and anti-churn guardrails for AI-driven software teams. Use when refining
  requirements, creating or updating user stories, or checking whether a new
  feature conflicts with past decisions or live system behavior.
---

# PO Discovery — Protocolo de Descoberta e Escrita de Stories

Esta skill estrutura o processo do `po-agent` para eliminar causas comuns de retrabalho: domínio presumido sem verificação, regras de negócio descobertas tarde, churn de planos por edge cases previsíveis e stories contradizendo o código atual.

## Quando usar
- Ao transformar uma demanda vaga ou decisão de reunião em user story (`docs/stories/<slug>.md`).
- Ao alterar escopo de uma feature já existente ou reverter parcialmente uma story anterior.
- Antes de acionar o `planner-agent`, para garantir que a story está pronta para planejamento.

## Passo a Passo

### 1. Grounding antes de perguntar (obrigatório)
Leia `references/discovery-grounding.md` e execute as 4 checagens no repositório (`AGENTS.md`, `MEMORY.md`, ADRs, stories/planos vizinhos) **antes** de redigir critérios ou perguntas.

### 2. Captura de Guardrails e Fonte da Verdade
Toda story deve deixar explícito:
- **O que NUNCA pode acontecer** (proibições absolutas de negócio, privacidade/LGPD/PII, comportamento proibido de IA).
- **Qual é a fonte da verdade** (ex.: catálogo oficial, política de negócio, base normativa, stakeholder responsável). Nunca parafraseie catálogo ou regra de cabeça.
- **Canais / edge cases de entrada** relevantes (ex.: texto citado/encaminhado, cliente ativo vs novo lead, perfil B2C vs B2B, arquivo vazio/corrompido, erro técnico no meio da operação).

### 3. Protocolo Anti-Churn (Checkpoint antes do Planner)
- Se houver decisões abertas que mudam arquitetura ou comportamento visível, **não chute nem esconda na prosa** — liste em `## Perguntas Abertas` com um **default proposto** numerado.
- Se a story reverte ou colide com uma story/decisão anterior, **sinalize explicitamente** qual arquivo e qual critério antigo será impactado (para o `planner-agent` atualizar testes/docs juntos).
- Se uma story exigir mais de 8 critérios de aceite ou claramente passar de 13 pontos (vários fluxos/integrações distintos), **quebre em entregas menores** antes de enviar ao planejamento.

### 4. Escrita e Validação
1. Escreva usando `references/story-template.md`.
2. Valide item por item em `references/invest-checklist.md`.
3. Salve em `docs/stories/<slug>.md`.

## Referências
- `references/discovery-grounding.md` — checagens obrigatórias contra o repo antes de escrever
- `references/story-template.md` — formato padrão de story (com guardrails, impacto e perguntas abertas)
- `references/invest-checklist.md` — barra de qualidade INVEST+G + sinais de problema
