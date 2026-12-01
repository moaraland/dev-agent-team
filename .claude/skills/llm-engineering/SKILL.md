---
name: llm-engineering
description: >-
  Deterministic-first architecture, isolated classifier design, prompt-dilution
  prevention, and statistical LLM evaluation protocol. Use whenever designing,
  editing, debugging, or testing LLM prompts, classifiers, RAG pipelines, or
  structured document extraction.
---

# LLM Engineering — Arquitetura Determinístico-Primeiro e Eval Rigoroso

Práticas comprovadas para sistemas com LLMs em produção, evitando os modos de falha clássicos: prompts monolíticos que degradam a cada nova regra, fine-tuning tentando memorizar tabelas de regras determinísticas, alucinação/loop de tokens em extrações longas e falsa confiança baseada em poucos testes.

## 1. Árvore de Decisão: Código Determinístico vs. LLM

**Regra de Ouro:** *LLM interpreta linguagem natural; código determinístico decide regras de negócio, roteamento, bloqueios e estado.*

| Necessidade | Onde deve morar | Exemplo |
|---|---|---|
| Proibição absoluta / guardrail inegociável | **Código determinístico** (pós-filtro, template fixo ou bloqueio prévio) | Bloqueio de informação proibida, remoção de marcadores internos, validação de evidência documental |
| Resposta padronizada / sensível | **Template fixo em código** (nunca texto livre do LLM) | Link de autoatendimento, link de agendamento, aviso legal/compliance |
| Regras de domínio / tabelas / precedência | **Motor determinístico / dados estruturados** | Regras de elegibilidade, tabelas de cálculo, precedência entre rótulos (`A > B > C`) |
| Deduplicação, contagem de turnos, anexos, estado | **Metadados reais + código** (`has_attachments`, contagem de estado, marcador normalizado) | Nunca pedir para o LLM "adivinhar se há anexo" ou "contar turnos no texto" |
| Extração factual de texto livre / classificação semântica | **LLM isolado** + validação rígida de schema/enum/lineage em código | Classificadores binários/enum, extração estruturada por chunk |
| Redação em linguagem natural | **LLM** cercado por guardrails determinísticos | Geração de resposta com rede de segurança determinística na saída |

## 2. Regras para Prompts e Classificadores

1. **Um prompt = uma responsabilidade.** Nunca coloque duas instruções fortes concorrentes no mesmo prompt (ex.: "sempre faça X" vs. "nunca faça X neste subcaso") — extraia um **classificador isolado** rodando antes.
2. **Parsing exato, nunca substring.** Compare a resposta normalizada com igualdade exata (`valor == "SIM"`, validação contra enum fechado) — nunca `"SIM" in linha` (casa com `"ASSIM"`, `"SIMULTANEAMENTE"`).
3. **Nunca confie em "ignore o histórico citado" só no prompt.** Se a entrada tem citação, assinatura ou rodapé repetido, **remova ou isole deterministicamente em código** antes de enviar ao LLM (ou proteja com dedupe determinístico).
4. **Fonte da verdade para catálogo/escopo.** Nunca mantenha lista parafraseada de produtos/serviços de cabeça dentro de um prompt — sincronize contra a fonte oficial do repositório e mantenha testes com termos guarda-chuva e sinônimos reais.
5. **Proteção de tokens, schema e repetição.**
   - Respeite o limite real de output do modelo e controle thinking tokens ocultos quando precisar de JSON estruturado denso.
   - Em retry de payload grande, **encolha** o payload — nunca adicione mais contexto no retry.
   - Valide JSON/enum, adicione guarda contra loop de repetição e preveja fallback determinístico por chunk.
6. **Abstração compartilhada.** Use um único wrapper central para chamada LLM, extração defensiva de texto (nunca indexar `response.output[0].content[0].text` sem checagem), emissão de telemetria de sucesso **e falha** (`try/except` registrando falha antes de repropagar) e cache de cliente/credenciais (lembrando de restart ao alterar config).
7. **Ajuste de tom ≠ aumentar `temperature`.** Antes de subir `temperature` (o que pode degradar guardrails), verifique se o "tom robótico" vem de fórmulas rígidas escritas no próprio prompt. Nunca altere `temperature` de classificadores binários junto com a geração.

## 3. Avaliação Estatística (Obrigatória Antes de Aprovar Mudança em Prompt)
Siga `references/llm-eval-protocol.md`:
- **N=1 ou N=5 não prova melhoria** em regras críticas (pode esconder regressão real ou parecer regressão sendo ruído).
- Sempre rode **baseline (antes) vs. candidato (depois)** com os mesmos casos reais, incluindo casos adversariais e controles negativos.
- Se duas tentativas de ajuste de prompt não estabilizarem uma regra crítica → **pare de mexer no prompt** e mova a garantia para código determinístico.

## Referências
- `references/llm-eval-protocol.md` — protocolo passo a passo de baseline, tamanho de amostra, fixtures reais e critério de aprovação
