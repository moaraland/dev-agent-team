# Checklist de Grounding do PO (Antes de Escrever a Story)

Use este checklist **antes** de redigir qualquer user story. Ele cobre tanto **projetos novos (do zero)** quanto **projetos já existentes**.

## 0. Projeto Novo (Greenfield — repositório vazio ou sem código ainda)
Se ainda não existem código, `MEMORY.md` nem stories anteriores, **não bloqueie** por falta de arquivos — execute este roteiro rápido de abertura:
- [ ] Entendi claramente o **problema real**, quem sofre com ele (**personas específicas**) e o **resultado esperado** do MVP?
- [ ] Separei explicitamente o que entra no **MVP inicial** do que fica para **fases futuras** (`Fora do escopo`)?
- [ ] Capturei restrições iniciais conhecidas (orçamento/infra, privacidade/LGPD, integrações obrigatórias, prazos)?
- [ ] Se `## Contexto do Projeto` no `AGENTS.md` ainda estiver vazio, propus um rascunho preenchido ao final do discovery?

*(Em projetos já existentes, execute também as seções 1 a 4 abaixo; em projetos novos, use a seção 4 e os itens aplicáveis de 1–3.)*

## 1. Domínio e Catálogo Real
- [ ] Li a seção `## Contexto do Projeto` no `AGENTS.md`?
- [ ] Se a story cita serviços, produtos, siglas regulatórias ou regras de negócio, conferi contra a **fonte oficial do repositório** (ex.: catálogo versionado, base de regras, ADRs, `MEMORY.md`) em vez de assumir de cabeça?
- [ ] Existe alguma regra global inegociável do produto (ex.: restrição comercial, proibição de confirmar agenda/preço, política de privacidade/PII) que toca esta demanda?

## 2. Histórico e Colisões
- [ ] Busquei em `MEMORY.md` (ou doc de handoff) se esse tema já foi decidido, adiado ou descartado antes?
- [ ] Busquei em `docs/stories/` e `docs/plans/` se já existe uma story/plano que cobre ou contradiz este comportamento?
- [ ] Se esta story **reverte parcialmente** uma decisão anterior, citei o arquivo e o critério exato que deixa de valer (e marquei que a story antiga não será apagada, apenas anotada)?

## 3. Realidade da Plataforma e do Fluxo Atual
- [ ] Verifiquei (via leitura de docs de arquitetura ou grep rápido) se as premissas da story existem de fato no sistema atual (ex.: ordem dos módulos no pipeline, campos disponíveis, comportamento da plataforma externa)?
- [ ] Se alguma premissa externa **não foi confirmada** (ex.: regra de servidor externo, formato de formulário, permissão de acesso, orçamento/recurso), ela está marcada explicitamente como **Premissa a Verificar / Pergunta Aberta**, nunca como fato garantido?

## 4. Fronteiras Anti-Churn
- [ ] Testei mentalmente os 4 edge cases mais caros:
  1. **Reprocessamento / duplicidade** (o que acontece se o mesmo item chegar ou rodar 2x?)
  2. **Interação multi-turno / histórico citado** (o que acontece se o usuário responder de novo citando a resposta anterior?)
  3. **Falha técnica no meio da ação** (o que acontece se passo A funcionar e passo B falhar?)
  4. **Entrada ambígua ou fora de escopo** (o que acontece quando o caso não se encaixa claramente?)
- [ ] A história cabe em **1 entrega enxuta** (≤ 1 sprint, idealmente ≤ 13 pontos)? Se mistura descoberta + mudança de fluxo + infra + observabilidade, propus quebra?
