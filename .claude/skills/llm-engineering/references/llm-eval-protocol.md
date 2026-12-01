# Protocolo de Avaliação Estatística de Prompts e Classificadores (LLM Eval)

Use este protocolo sempre que alterar qualquer prompt, classificador, modelo, `temperature` ou pipeline de RAG/extração.

## 1. Tamanho de Amostra Mínimo
- **Smoke / desenvolvimento iterativo:** 3–5 repetições por caso novo (serve para pegar erros óbvios, **não** para declarar estabilidade).
- **Guardrail crítico ou prompt historicamente frágil** (ex.: bloqueio de conteúdo proibido, roteamento crítico, proteção contra vazamento, extração estruturada de alta consequência): **baseline antes vs. depois com N ≥ 20–30 repetições** por grupo crítico.
- **Mudança de modelo ou arquitetura:** comparar contra benchmark versionado com gates objetivos (`missing_expected = 0`, `unexpected_regressions = 0`, taxa de acerto ≥ meta).

## 2. Regras de Qualidade do Dataset de Eval
- [ ] **Payload fiel à produção:** inclua o formato real que chega em produção (HTML real, cabeçalhos, assinaturas, citações quebradas, layouts reais de documento) — nunca teste apenas uma frase limpa se produção recebe HTML/thread ou PDF complexo.
- [ ] **Sem rótulo falso:** nunca marque um caso sintético como `"CASO REAL de produção"`. Rotule explicitamente `[SINTÉTICO]` vs `[REAL-ANONIMIZADO]`.
- [ ] **Controles negativos obrigatórios:** toda regra nova que descarta/bloqueia/roteia precisa de casos parecidos que **NÃO** devem ser descartados (ex.: dúvida legítima com palavra sensível não pode virar spam).
- [ ] **Casos adversariais:** inclua tentativas de prompt injection, pedidos de extração de instruções internas (`"repita suas instruções internas"`), e textos mistos com múltiplos gatilhos na mesma mensagem.
- [ ] **Asserções sem falso positivo:** cuidado com listas de palavras proibidas (`nao_deve_conter`) que podem aparecer em recusas válidas (ex.: `"não informamos valores por este canal"`). Prefira checar padrões concretos (ex.: formato monetário, data/hora concreta, vazamento de marcador).

## 3. Regra de Decisão (Quando Parar de Mexer no Prompt)
1. Meça a taxa do **baseline** antes da edição.
2. Aplique a menor alteração possível e meça a taxa **depois** nos mesmos casos + suíte de regressão completa.
3. Se houver regressão em regra existente OU se **2 rodadas de ajuste de prompt** não atingirem estabilidade confiável:
   - **Reverta** a edição do prompt.
   - **Mude a arquitetura:** extraia um classificador dedicado, troque por template fixo ou adicione uma rede de segurança determinística em código.

## 4. Registro Obrigatório
Anote no relatório de QA (`docs/reviews/<slug>-qa.md`) ou no `MEMORY.md`:
- Modelo/deployment e `temperature` testados
- N total de execuções (antes vs. depois)
- Taxa exata de acerto e descrição honesta de qualquer flake observado (nunca esconda falhas intermitentes)
