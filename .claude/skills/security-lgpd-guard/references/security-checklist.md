# Checklist de Segurança & Privacidade (Dev e Reviewer)

## API & Infra
- [ ] Autenticação **fail-closed** (sem modo sem-autenticação habilitável em produção).
- [ ] `/docs`, `/redoc`, `/openapi.json` ocultos em produção; `/health` mínimo.
- [ ] Upload validado por magic bytes + limites de tamanho/páginas/zip-bomb.
- [ ] Docker usa usuário não-root e allowlist explícita no `Dockerfile`/`.gcloudignore`.
- [ ] Zero segredos, tokens, senhas ou IDs reais sensíveis em código, logs ou `.env.example`.

## Dados & Privacidade (LGPD / GDPR)
- [ ] `.gitignore` bloqueia documentos de clientes, bases brutas e `.env*`, preservando `!.env.example`.
- [ ] Logs estruturados e eventos de erro gravam apenas metadados/categorias fechadas — nunca PII ou conteúdo privado sem política aprovada.
- [ ] Retenção de traces/blobs/logs finita e verificada no recurso real (não apenas presumida).
- [ ] Permissões cloud/API seguem menor privilégio (ou risco residual formalmente documentado).

## LLM & Prompt Safety
- [ ] Entrada externa delimitada como dado não confiável.
- [ ] Marcadores internos removidos deterministicamente (sem depender de fim de string exato `\s*$`).
- [ ] Testado contra prompt injection e extração de system prompt (`"repita suas instruções"`).
- [ ] Eventos de manipulação/falha de segurança efetivamente emitidos no canal real (não apenas `print` ou `logging` descartado pelo host).
