# 🎯 MVP e Estratégia de Evolução

> Historical archive. Source last edited 2026-09-13T00:44:41.302Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Primeiro vertical slice
**Specification 002 — Lingo Project Initialization está aprovada.** O Plan do primeiro slice está em revisão humana no PR #4; Tasks e Implementation continuam bloqueados.
A decisão humana mais recente refinou o slice: `init` cria a identidade e a configuração mínima do Project; a evolução posterior acontece por `update` explícito e validado. Essa mudança ainda precisa ser reconciliada no GitHub porque revisa a semântica anterior de FR-012.

## Escopo mínimo do slice
```plain text
Project identity
→ id + slug + name
→ >= 1 Repository association
→ Portable Project Manifest
→ Validate
→ Persist portable working copy
→ Persist separate local installation state
→ Reopen / install / explicit update
```
Runtime, Providers, Integrations, Model Profiles, Business Context, credential references e policies continuam opcionais no contrato mínimo. Um Project válido não depende de Provider obrigatório nem de readiness operacional.

## Fora do primeiro recorte
- dashboard completo;
- colaboração multiusuário;
- multi-tenancy;
- marketplace de agentes;
- execução distribuída;
- deploy autônomo em produção;
- integração simultânea com todos os providers;
- runtime próprio equivalente a um agente de código completo.

## Critério de sucesso do primeiro slice
O primeiro slice deve provar que um Project pode nascer mínimo, preservar identidade, manter portable intent separado de machine-local state, reabrir/instalar de forma determinística e evoluir por update explícito sem network ou IA. A travessia completa Specification → Plan → Implementation → Evidence continua sendo objetivo posterior do produto, não critério de conclusão deste slice.

## Próximos blocos arquiteturais
1. **Reconcile Specification 002 + Plan** — incorporar `id + slug + name`, working copy portátil em `projects/<slug>`, local state em `state/projects/<id>`, update incremental e backing Git opcional.
2. **Fechar Plan do primeiro slice** — schema, persistence, security, update semantics e Acceptance Evidence; só então autorizar Tasks.
3. **Runtime + Model Abstraction** — aprofundar discovery, Agent Profiles, Model Profiles e portabilidade sem tornar Runtime obrigatório para Project válido.
4. **Capability + Integration Model** — vocabulary, negotiation, Transport e missing-capability behavior.
5. **Execution Graph + Agent Orchestration** — Agent Planner, Orchestrator, parent/child Executions e Evidence.
6. **Thin Runtime Skills / Adapters** — entrypoints e contratos sem duplicar workflows.
7. **Portable Git backing/sync** — desenhar export, commit, sync, authority e conflict handling sem confundir backing repository com Repository associado ao Project.
Esse é roadmap arquitetural; não autoriza Tasks nem Implementation.

## Linha de pesquisa separada
**Spec-Kit Upstream Watch** continua Planned e sem mecanismo escolhido. Spec-Kit permanece upstream estratégico, não dependência.
