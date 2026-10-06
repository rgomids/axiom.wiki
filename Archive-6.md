# 🏗️ Arquitetura Conceitual Inicial

> Historical archive. Source last edited 2026-09-13T00:44:13.296Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Direção aceita
A arquitetura separa Axiom como produto, domínio, políticas e contratos de Lingo como **Control Plane local executável aceito pela ADR-0003**. Integrações, transports, runtimes e modelos permanecem fora do domínio.
```mermaid
flowchart TB
    AX["Axiom<br>domain + policies + contracts"] --> LI["Lingo<br>local control plane"]
    LI --> WF["Workflows"]
    LI --> PM["Portable Project<br>manifest + artifacts"]
    LI --> LS["Local state<br>installation + observations"]
    LI --> AP["Agent Planner + Orchestrator"]
    LI --> RR["Runtime/model/capability resolution"]
    RR --> ADP["Thin runtime adapters"]
    ADP --> RT["Codex / Claude / Kiro / future"]
```

## Relação com Spec-Kit
```mermaid
flowchart TB
    SK["Spec-Kit"] -->|upstream research| R["Axiom Research"]
    R -->|padrões validados| H["Capabilities Axiom independentes"]
```
A cadeia arquitetural permanece **Axiom domain → Axiom workflows → Axiom capabilities → ports → providers/adapters**. Spec-Kit não é camada obrigatória dessa cadeia e não substitui o domínio do Axiom.
Mudanças upstream seguem **Observe → Research → Validate → Decide → Implement natively**. Incorporação não é automática; divergência é permitida. O acompanhamento aproximadamente semanal é direção futura, não componente implementado.

## Multi-agent e Execution graph
Plan → Required Capabilities → Agent Topology → Execution Graph. Agent Planner escolhe roles por capability, risco, dependências, paralelização, custo e complexidade. Orchestrator coordena progresso, dependências, decisões humanas, aderência ao Plan, Evidence e reconciliação. Role não determina modelo; Execution não é Agent.

## Project, Providers e portabilidade
Project é um conceito lógico independente de Repository e pode associar múltiplos Repositories sem exigir proximidade física, submódulos ou provider comum. Não há decisão de aggregate root.
A ADR-0004 estabelece um **Portable Project Manifest** versionado e compartilhável, separado de machine-local state e secrets. A working copy portátil padrão decidida em revisão humana é `~/.axiom/projects/<slug>/`; o estado local fica separado em `~/.axiom/state/projects/<project-id>/`.
Identidade e ergonomia permanecem distintas:
- `id`: UUID v4 canônico e imutável;
- `slug`: chave humana única na instalação, usada em CLI e na pasta portátil; pode mudar explicitamente sem alterar identidade;
- `name`: nome de apresentação, mutável e não necessariamente único.
O Project pode evoluir incrementalmente por update explícito e validado. Um backing Git opcional pode distribuir/sincronizar sua parte portátil, mas esse backing **não é automaticamente um Repository associado ao Project**. Work Item continua distinto de provider record. Provider, Capability, Integration e Transport são conceitos separados; MCP é apenas Transport possível.

## Princípios arquiteturais atuais
1. Project é diferente de Repository; Axiom é diferente de Lingo.
2. Role é diferente de Model; Execution é diferente de Agent.
3. O domínio não depende de provider, runtime ou transport específico.
4. Skill é entrypoint; workflow central tende a residir no Axiom/Lingo.
5. Estado operacional e Evidence não existem apenas na conversa.
6. Configuração portátil não contém secrets nem estado da máquina.
7. Ferramentas determinísticas têm precedência sobre julgamento probabilístico.
8. Permissões e autonomia devem ser explícitas.
9. O sistema deve ser auditável, reversível e multi-repository sem exigir submódulos.

## Estado atual
ADR-0003 e ADR-0004 estão **Accepted** no estado versionado atual. Specification 002 está aprovada e o Plan permanece em revisão humana no PR #4; nenhum Lingo executável, adapter, wizard, model discovery, agent spawning ou integration bootstrap foi implementado.
As decisões de `projects/<slug>` versus `state/projects/<project-id>`, `id + slug + name`, update incremental e backing Git opcional foram aprovadas por revisão humana em 2026-09-12 e ainda aguardam reconciliation no GitHub antes de Tasks/Implementation.
