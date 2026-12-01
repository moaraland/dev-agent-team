---
name: rigorous-verification
description: >-
  Anti-false-confidence verification standards for tests, regex/HTML parsing,
  external API queries, KQL/SQL analytics, and mocks. Use when writing unit or
  integration tests, reviewing QA evidence, analyzing data from APIs, or
  debugging parsing and pipeline bugs.
---

# Rigorous Verification — Verificação Sem Falsa Confiança

Padrões de engenharia para evitar testes, queries e scripts de análise que "passam" ou retornam "0 problemas" sem provar absolutamente nada (erros silenciosos virando zero, queries testadas em tabelas vazias, testes circulares, mocks no namespace errado, HTML cru e regex frágil).

## 5 Princípios Inegociáveis

### 1. Nunca mascarar erro como "zero resultados"
- Proibido retornar `-1`, `0`, `[]` ou `None` quando uma chamada de API, parser ou query falhar.
- Erros devem lançar exceção explícita ou retornar contagem/status separado (`ok_count`, `error_count`, `errors[]`), e o script **falha** se `error_count > 0`.

### 2. Todo teste/checagem negativa exige Controle Positivo
- Antes de declarar `"0 vazamentos nos logs"` ou `"0 contraexemplos"`, **prove com controle positivo** que o dado sentinela realmente entrou no pipeline e apareceu no canal esperado.
- Todo teste de correção de bug deve provar que **falha sem o fix** e **passa com o fix** (nunca gere fixture de entrada com a mesma função auxiliar que está sendo testada — teste circular).
- Todo teste de desambiguação, partição ou reprocessamento precisa de **≥ 2 candidatos reais competindo** na mesma janela/partição.

### 3. Isolamento Estrito em Testes Determinísticos (CI)
- Testes determinísticos de CI **nunca** podem realizar chamadas reais de rede, LLM ou cloud.
- Ao adicionar uma nova dependência externa no orquestrador, **atualize imediatamente os mocks** de todos os testes existentes que exercitam o fluxo — e mocke no **namespace onde a função é importada/usada**, não apenas onde é definida.
- Nunca reutilize o mesmo diretório/coleção temporária de produção em testes com dados fictícios.

### 4. Higiene de Texto, HTML, Regex e Morfologia
- Sempre normalize HTML (`strip_html` + decodificação de entidades como `&gt;`, `&ecirc;`) **antes** de rodar regex, checar marcadores ou detectar `?` (URLs de tracking contêm `?`).
- Nunca use substring solta (`"SIM" in linha`, `"YES" in line`, `"cust"` casando `"customer"`, `"cat"` casando `"catalog"`). Use fronteiras de palavra (`\b`), regex completa ou comparação exata.
- Em português (e outros idiomas flexionados), teste acentos e plurais irregulares (`responsável`/`responsáveis`, `comercial`/`comerciais` — nunca assuma apenas `+s`).
- Centralize parsers de identidade e normalizadores (ex.: `html_text`, normalizador de IDs) em um único módulo compartilhado — nunca reimplemente regex parecida em um segundo arquivo.

### 5. Desconfie de Limites Silenciosos de APIs e CLIs
- Antes de chamar uma varredura de "exaustiva", teste contra um termo genérico se há teto oculto do servidor (ex.: endpoints de busca que cortam resultados mesmo sem retornar `nextLink`, ou paginação padrão pequena ocultando itens atrás de filtro local).
- Verifique a ordenação real de APIs quando `$orderby`/`sort` não é passado (muitas APIs retornam o mais recente primeiro, invertendo lotes da mesma thread/sessão).
- Em scripts de verificação CLI: use `-o json` + parser real (nunca `-o table` que trunca linhas nem `-o tsv` sem remover cabeçalho), e revise condições de `while`/`until` antes de rodar para não sair imediatamente com falso sucesso.
- Em métricas de dados/amostragem, agregue por **entidade única** (ex.: usuário/remetente distinto, thread única), nunca apenas por volume bruto dominado por repetições.

## Referências
- `references/false-confidence-traps.md` — catálogo de armadilhas reais e como bloquear cada uma
