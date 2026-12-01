# Checklist de Pre-Flight, Deploy e Pós-Deploy

Execute todos os itens aplicáveis antes de liberar qualquer mudança para produção.

## A. Pre-Flight (Antes do Deploy)
- [ ] **Escopo exato confirmado:** `git log --oneline <ultimo-commit-prod>..HEAD` listado e confirmado com o usuário (sem commits surpresa junto).
- [ ] **Suíte determinística verde:** 100% dos testes sem rede/custo passando.
- [ ] **Eval/Regressão paga (se tocou LLM/prompt/RAG):** suíte de eval ou benchmark rodada com resultados documentados.
- [ ] **Empacotamento conferido no código real:**
  - Arquivos runtime reais conferidos contra `git ls-tree` (sem contagem memorizada).
  - Nenhum arquivo sensível, dado de cliente, `.env`, dump, `__pycache__` ou dataset local entrando no pacote/imagem.
  - Se algum arquivo-fonte compilado/cacheado mudou, o script de build correspondente foi rodado e validado.
- [ ] **Variáveis de ambiente & Feature Flags:**
  - Novas variáveis listadas, documentadas em `.env.example` e **fail-closed** quando ausentes.
  - Se alterou app setting com código usando `@lru_cache`, há passo explícito de **restart**.
- [ ] **Passos manuais coordenados:** (ex.: migração de recurso externo, janela fora de horário comercial, aviso ao time) ordenados antes/depois do deploy.
- [ ] **Tráfego/Fila limpa:** conferir se há itens em trânsito ou risco de corrida com execução local.
- [ ] **Plano de Rollback explícito:** commit/revisão/digest anterior anotado + comando exato de rollback confirmado.

## B. Verificação Pós-Deploy (Contra a Fonte Real)
- [ ] **Identidade ativa confirmada:** revisão/deployment ID/digest/versão realmente ativa (não presumida).
- [ ] **Roteamento / Saúde:** tráfego conforme esperado (`no-traffic` vs `100%`), `/health` HTTP 200 com payload mínimo, endpoints protegidos retornando `401` sem chave e `/openapi.json` `404` (quando aplicável).
- [ ] **Telemetria real (via `-o json`, nunca `-o table`):** 0 exceções inesperadas nos primeiros ciclos e confirmação da métrica específica da mudança.
- [ ] **Sem resíduo de teste:** se houve item de fumaça em ambiente compartilhado, limpeza explícita por ID específico (nunca em lote por filtro amplo) com autorização.

## C. Sincronização de Documentação
- [ ] Entrada datada em `MEMORY.md` (ou doc de handoff oficial) com commit, revisão/deployment ID, evidência de saúde e pendências abertas.
- [ ] Diagramas, tabelas ou README atualizados se o comportamento mudou.
