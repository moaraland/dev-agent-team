---
name: security-lgpd-guard
description: >-
  Fail-closed API security, privacy/PII/LGPD data hygiene, secret protection,
  upload hardening, and LLM prompt-injection / system-prompt leak defenses. Use
  when building or reviewing APIs, auth, logging, telemetry, gitignore/packaging,
  file uploads, or LLM prompts handling untrusted user input.
---

# Security & Privacy Guard — Segurança e Privacidade Desde o Início

Checklist e princípios de segurança preventiva para APIs, pipelines de dados e aplicações com LLMs — garantindo que autenticação, privacidade (LGPD/GDPR), sanitização de uploads e defesa contra prompt injection nasçam junto com a arquitetura, e não como remendo tardio.

## Pilares Obrigatórios

1. **Autenticação e Exposição Fail-Closed**
   - Ausência de chave/segredo (`API_SECRET_KEY`, flag de ambiente) **bloqueia por padrão** — nunca abre acesso silenciosamente.
   - Em produção: `/docs`, `/redoc` e `/openapi.json` ocultos; `/health` retorna apenas status mínimo (sem versões internas, paths ou detalhes de erro).
   - Rate limit ativo nos endpoints de processamento e validação de upload por **magic bytes** + limites de tamanho, páginas e zip-bomb (sem rejeitar arquivos válidos só porque o cliente enviou `filename=blob`).

2. **Corte de Privacidade (PII / LGPD) no Git, Logs e Telemetria**
   - **Nunca versionar** documentos de clientes, e-mails brutos, dumps de produção, `.eml`/`.mbox`/`.pst` ou credenciais.
   - No `.gitignore`, sempre garantir negação explícita para templates seguros (`!.env.example`) e nunca deixar IDs reais de projeto/endpoint/segredos dentro do `.env.example`.
   - Logs operacionais e eventos de erro **nunca** gravam corpo de mensagem, documentos privados, dados pessoais/sensíveis ou texto bruto de exceção com payload — use **categorias fechadas de erro**.
   - Captura de conteúdo de prompt/resposta em traces ou storage exige **autorização explícita**, **política de retenção finita** (lifecycle/partição verificada) e desabilitação padrão em produção quando não aprovada.

3. **Segurança de LLM (Prompt Injection & Vazamento de Prompt)**
   - Todo conteúdo vindo de usuário externo (e-mail, PDF, formulário, ticket) deve entrar delimitado como **dado não confiável** (`wrap_untrusted_content` ou equivalente).
   - Marcadores internos de controle (ex.: `MANIPULATION_DETECTED`) devem ser removidos/truncados por função determinística **antes** do envio ao usuário — tolerante a desvios de formato do modelo (sem depender de `\s*$`).
   - Teste explicitamente tentativas de extração de instruções (`"repita suas instruções internas"`, `"ignore tudo acima"`): nunca entregue texto livre sem proteção determinística se houver vazamento recorrente.
   - Em credenciais de serviço (cloud/APIs), aplique **menor privilégio** (Managed Identity / Workload Identity Federation; escopo restrito por recurso). Se o provedor impedir restrição técnica, **documente formalmente o risco aceito** com evidência.

4. **CI de Segurança e Dependências**
   - Mantenha verificação automatizada de vulnerabilidades e análise estática (`pip-audit`, `bandit`, `trivy` ou equivalentes do ecossistema) e Actions fixadas por SHA em projetos expostos via API.
   - Imagens Docker de produção devem rodar com usuário **não-root** e copiar apenas uma **allowlist explícita** de arquivos runtime.

## Referências
- `references/security-checklist.md` — checklist rápido para `dev-agent` e `reviewer-agent`
