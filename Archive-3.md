# 🧩 Domínios e Capacidades do Produto

> Historical archive. Source last edited 2026-09-13T00:42:58.982Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Domínios iniciais

### Workspace
Visão operacional dos projetos, tarefas ativas, agentes, integrações, políticas e histórico de execução.

### Projeto
Entidade independente de repositório. Um projeto pode agregar backend, infraestrutura, clientes web, aplicações móveis e outros componentes.

### Especificações e conhecimento
Constituição, requisitos, especificações, planos, ADRs, tarefas, relatórios de validação e registros de release devem possuir rastreabilidade.

### Execução com agentes
Axiom seleciona contexto, aplica políticas, prepara instruções, aciona o executor, recebe resultados e registra evidências.

### Documentação viva
Código, regra de negócio, arquitetura, decisões, testes e documentação operacional devem permanecer coerentes conforme o projeto evolui.

### Gestão operacional
A ferramenta deve consolidar tarefas, bloqueios, decisões pendentes, validações e releases de múltiplos projetos.

## Autoridade do domínio
Axiom mantém autoritativos seus próprios conceitos: Workspace, Project, Repository, Work Item, Specification, Plan, Decision, Execution, Evidence, Artifact, Agent, Provider, Integration e Release. Nenhum conceito do Spec-Kit substitui automaticamente conceitos do Axiom.
Axiom também é responsável pelo próprio harness SDD e lifecycle. Padrões externos só avançam após validação contra um problema do Axiom; divergência deliberada é permitida.

## Capacidades esperadas
- descoberta e cadastro de múltiplos repositórios;
- contexto por projeto, atividade e agente;
- histórico estruturado de execução;
- classificação de risco e políticas de aprovação;
- validação determinística sempre que possível;
- adaptadores para source control, tracking e documentação;
- operação básica mesmo sem IA disponível.

## Refinamento arquitetural

### Axiom e Lingo
Axiom mantém domínio, lifecycle, políticas e contratos. Lingo é o **Control Plane local executável aceito pela ADR-0003** para configuração e lifecycle operacional de Project, workflows, Agent Planner, Orchestrator, resolução de runtime/model/capabilities, bootstrap de Integration, execution state, Evidence e CLI/Wizard.

### Project e Business Context
Project é conceito lógico independente de Repository, sem decisão de aggregate root ou ownership total. Pode relacionar múltiplos Repositories, Work Items, documentação, Integrations, Model Profiles e Business Context durável.
A identidade do Project é composta por papéis distintos: `id` UUID v4 imutável como identidade canônica, `slug` humano único na instalação para CLI/localização portátil e `name` de apresentação. O Project nasce mínimo e pode evoluir por update explícito preservando o `id`.

### Agent planning e Execution
Agent Planner deriva capabilities, roles, constraints e topologia a partir do Plan. Orchestrator coordena dependências, progresso, decisões humanas, aderência ao Plan, Evidence e reconciliação. Roles especializadas são capability profiles, não modelos concretos. Execution permanece distinta de Agent e pode possuir parent/child executions.

### Runtime e modelos
`Role != Model`. Agent Profiles expressam role, capabilities, políticas e requisitos de reasoning/context. Model Profiles são configuráveis por runtime; descoberta de modelos pertence ao runtime adapter.

### Providers e integração
`Provider -> Capability -> Integration -> Transport`. MCP é Transport possível, não domínio nem sinônimo de Integration. Capability negotiation deve declarar suporte e lacunas antes da execução.

### Portabilidade e segurança
A ADR-0004 estabelece que a definição portátil do Project **é versionada e compartilhável**. Credentials, secrets, paths absolutos, PIDs, caches e estado específico da máquina ficam fora dela. Integrações armazenam referências de credenciais, nunca valores secretos.
A decisão humana mais recente separa fisicamente os espaços: `~/.axiom/projects/<slug>/` para a working copy portátil e `~/.axiom/state/projects/<project-id>/` para installation state. Um backing Git opcional pode exportar/sincronizar a parte portátil; ele permanece distinto dos Repositories associados ao Project e remote mutations exigem authority explícita.
