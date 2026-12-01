# Catálogo de Armadilhas de Falsa Confiança (Checklist de QA e Review)

Use este catálogo durante QA (`qa-agent`) e Code Review (`reviewer-agent`). Cada armadilha abaixo representa um padrão real de falso positivo/negativo em produção.

| Armadilha | Sintoma típico | Como bloquear |
|---|---|---|
| **Erro engolido virando "0"** | API retorna 400 → função retorna `-1` → filtro `== 0` relata "zero falhas" | Contar erros explicitamente; abortar se `errors > 0` |
| **Query validada em dado vazio** | Sintaxe KQL/SQL passa em `[]`, mas regex (`trim_start`) ou caminho JSON (`payload.extra.x` vs `payload.x`) está errado | Validar query contra 1 payload real (ou fixture real do JSON emitido) |
| **Fórmula de partição não exercitada** | `row_number()` parece contar "tentativa", mas só funciona com 1 passagem | Testar explicitamente com **reprocessamento (2+ passagens)** e **2+ itens na mesma partição** |
| **Desambiguação com 1 candidato** | Query `top 1 by diff` acerta porque só havia 1 registro na janela | Ampliar janela ou injetar ≥ 2 candidatos reais competindo |
| **Ausência sem controle positivo** | Busca de PII nos logs retorna `[]`, mas o dado sentinela nunca foi processado | Confirmar o marcador no canal onde ele DEVE existir (controle positivo) antes de celebrar `[]` |
| **Teste circular** | Fixture de entrada é gerada pela mesma função de saída que está sendo testada | Construir fixture independente (copiada do formato real externo) |
| **Mock no namespace errado** | `patch("orchestrator.move_item")` não intercepta `dispatcher.move_item` | Mockar no módulo consumidor real e bloquear chamadas de rede reais na suíte unitária |
| **HTML cru + entidades** | `"?"` casa em `<img src="...?utm=1">`; `"você"` não casa `"voc&ecirc;"`; `^>` não casa `<br>&gt;` | `strip_html()` + `html.unescape()` ANTES de qualquer regex ou busca de marcador |
| **Substring & morfologia** | `"cust"` casa `"customer"`; `"SIM"` casa `"ASSIM"`; `"responsáveis?"` não casa `"responsável"` | `\b` nos dois lados, formas completas (`responsáve(?:l|is)`), igualdade exata em saídas LLM |
| **ID volátil após movimentação** | ID do item muda após mover entre pastas/filas em APIs externas | Usar identificador imutável/global ou chave composta estável; testar pós-movimento |
| **Paginação e teto oculto** | Página padrão de 10 itens sem seguir `nextLink` causa inanição atrás de filtro local; busca tem cap oculto | Sempre paginar até o fim antes de filtrar; testar teto com termo genérico |
| **Parser duplicado divergente** | Segundo arquivo cria regex própria de ID/chave e perde subgrupos decimais ou aliases | Importar sempre a função canônica compartilhada de um único módulo |
| **Script de espera invertido** | `until [ count -lt N ]` ou `-o tsv` com cabeçalho sai imediatamente dizendo "OK" | Usar `-o json` + parser real (Python/jq); checar condição antes de rodar |
| **Métrica inflada por repetição** | Acurácia medida em centenas de eventos brutos dominados por poucos remetentes repetidos | Reportar sempre por entidade única + volume bruto lado a lado |
