---
name: safe-deploy-ops
description: >-
  Pre-flight deployment verification, packaging allowlists, safe rollback
  scripts, Windows/PowerShell/Cloud CLI gotchas, post-deploy live checks, and
  MEMORY/docs synchronization. Use before any deployment, CI/CD workflow edit,
  environment variable change, or production incident test.
---

# Safe Deploy & Ops — Operação e Deploy Sem Surpresas

Procedimento de segurança operacional para prevenir incidentes evitáveis: rollback quebrado deixando produção fora do ar, empacotamento faltando módulos novos, workflows de CI quebrados, cache segurando env var antiga e documentação defasada.

## Regras Obrigatórias

### 1. Nunca executar deploy sem autorização explícita do usuário
- Prepare o pre-flight, mostre exatamente o que vai subir (commits, arquivos, env vars, plano de rollback) e aguarde o "ok".

### 2. Pre-Flight Obrigatório (Zero Memória, 100% Verificação)
Siga `references/pre-deploy-checklist.md`:
- **Reconte sempre do zero:** nunca confie em número memorizado de arquivos de zip ou allowlist. Compare `git ls-tree` contra o que entra de fato no pacote/container.
- **Allowlists sincronizadas:** todo arquivo runtime novo deve constar em `Dockerfile`/`.gcloudignore` ou no empacotamento zip/`.funcignore`.
- **Env vars fail-closed:** valide que novas env vars existem no destino ou falham de forma fechada (`OFF` / erro seguro) quando ausentes; lembre que caches em processo (`@lru_cache`) exigem **restart explícito** após alterar app settings.
- **Workflows CI/CD:** confirme `actions/checkout` presente em todo job que executa script do repo, Actions fixadas por SHA e variáveis sincronizadas com o código de configuração.

### 3. Regras de Segurança para Testes em Produção e Rollback
- **Nunca dependa de "lembrar de checar depois"** para reverter uma configuração alterada em produção.
- Todo script que altera config em produção (ex.: teste de falha controlada) deve ser **plano** (sem `bash -c` aninhado com escapes frágeis), com **timeout curto** e **bloco de restauração incondicional (`try/finally` ou `trap EXIT`)** validado antes de rodar.
- **Nunca rode manualmente um worker/orchestrator local** apontando para a mesma fila/caixa de produção enquanto o job na nuvem está ativo (risco de duplicação por corrida).

### 4. Armadilhas Conhecidas de Ambiente (Windows / Cloud CLIs)
- **Git Bash + argumentos iniciando com `/`:** o Git Bash no Windows converte automaticamente `/subscriptions/...` em caminho de disco → rode esse tipo de comando via **PowerShell** (ou desabilite path conversion com `MSYS_NO_PATHCONV=1`).
- **PowerShell + flags com múltiplas env vars (`--update-env-vars`):** prefira arquivo YAML (`--env-vars-file`) ou script versionado para evitar parsing quebrado de vírgulas/aspas.
- **Plataformas com tráfego fixado por revisão (ex.: Cloud Run):** evite deploy direto com troca imediata de tráfego — publique imagem imutável sem tráfego (`--no-traffic`), valide na URL isolada/tag e só então promova explicitamente.
- **Serverless com sistema de arquivos somente leitura:** nunca grave cache/banco local no diretório da aplicação — use diretório temporário (`tempfile.gettempdir()`) para caches reconstruíveis ou storage externo para estado persistente, e cuidado com custo de reconstrução em cold start.
- **Consultas de log via CLI:** use `-o json` + parser real (nunca `-o table`, que pode truncar linhas e gerar falso diagnóstico de travamento).
- **Status de conta vs. bloqueio de billing:** comandos de leitura de status (`account show`) podem exibir `Enabled` mesmo com escritas bloqueadas — valide saúde contra ciclos reais recentes dentro da janela ativa esperada.
- **Caminhos longos no Windows:** ao criar `git worktree` temporário para empacotamento, use caminho curto (ex.: `C:\Temp\...`) para evitar estouro de caminho no Git.

### 5. Fechamento Pós-Deploy (Obrigatório)
- Confirme contra a **fonte real** (revisão ativa + tráfego + `/health` + 1º ciclo/log real via `-o json` + hash/digest da versão publicada).
- Registre o deploy (data, commit, revisão/deployment ID, o que entrou, rollback) em `MEMORY.md` / doc de handoff e sincronize qualquer diagrama ou tabela desatualizada.

## Referências
- `references/pre-deploy-checklist.md` — checklist completo de pré-deploy, pós-deploy e rollback
