# 🧩 Product Domains and Capabilities

> Historical archive. Source last edited 2026-09-13T00:42:58.982Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Initial domains

### Workspace
Operational view of projects, active tasks, agents, integrations, policies, and execution history.

### Project
An entity independent of a repository. A project can bring together backend, infrastructure, web clients, mobile applications, and other components.

### Specifications and knowledge
The constitution, requirements, specifications, plans, ADRs, tasks, validation reports, and release records must be traceable.

### Execution with agents
Axiom selects context, applies policies, prepares instructions, invokes the executor, receives results, and records evidence.

### Living documentation
Code, business rules, architecture, decisions, tests, and operational documentation must remain consistent as the project evolves.

### Operational management
The tool must consolidate tasks, blockers, pending decisions, validations, and releases across multiple projects.

## Domain authority
Axiom keeps its own concepts authoritative: Workspace, Project, Repository, Work Item, Specification, Plan, Decision, Execution, Evidence, Artifact, Agent, Provider, Integration, and Release. No Spec-Kit concept automatically replaces Axiom concepts.
Axiom is also responsible for its own SDD harness and lifecycle. External patterns advance only after validation against an Axiom problem; deliberate divergence is allowed.

## Expected capabilities
- discovery and registration of multiple repositories;
- context by project, activity, and agent;
- structured execution history;
- risk classification and approval policies;
- deterministic validation whenever possible;
- adapters for source control, tracking, and documentation;
- basic operation even without AI available.

## Architectural refinement

### Axiom and Lingo
Axiom maintains the domain, lifecycle, policies, and contracts. Lingo is the **executable local Control Plane accepted by ADR-0003** for Project configuration and operational lifecycle, workflows, Agent Planner, Orchestrator, runtime/model/capabilities resolution, Integration bootstrap, execution state, Evidence, and CLI/Wizard.

### Project and Business Context
Project is a logical concept independent of Repository, with no decision on aggregate root or full ownership. It can relate multiple Repositories, Work Items, documentation, Integrations, Model Profiles, and durable Business Context.
Project identity comprises distinct roles: an immutable UUID v4 `id` as canonical identity, a human-readable `slug` unique within the installation for CLI/portable location, and a display `name`. A Project starts minimal and can evolve through an explicit update that preserves its `id`.

### Agent planning and Execution
Agent Planner derives capabilities, roles, constraints, and topology from the Plan. Orchestrator coordinates dependencies, progress, human decisions, adherence to the Plan, Evidence, and reconciliation. Specialized Roles are capability profiles, not concrete models. Execution remains distinct from Agent and may have parent/child executions.

### Runtime and models
`Role != Model`. Agent Profiles express role, capabilities, policies, and reasoning/context requirements. Model Profiles are configurable by runtime; model discovery belongs to the runtime adapter.

### Providers and integration
`Provider -> Capability -> Integration -> Transport`. MCP is a possible Transport, not a domain or a synonym for Integration. Capability negotiation must declare support and gaps before execution.

### Portability and security
ADR-0004 establishes that the portable Project definition **is versioned and shareable**. Credentials, secrets, absolute paths, PIDs, caches, and machine-specific state remain outside it. Integrations store credential references, never secret values.
The most recent human decision physically separates the spaces: `~/.axiom/projects/<slug>/` for the portable working copy and `~/.axiom/state/projects/<project-id>/` for installation state. Optional Git backing can export/synchronize the portable part; it remains distinct from the Repositories associated with the Project, and remote mutations require explicit authority.
