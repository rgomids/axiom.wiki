# 🏗️ Initial Conceptual Architecture

> Historical archive. Source last edited 2026-09-13T00:44:13.296Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Accepted direction
The architecture separates Axiom as the product, domain, policies, and contracts from Lingo as the **local executable Control Plane accepted by ADR-0003**. Integrations, transports, runtimes, and models remain outside the domain.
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

## Relationship with Spec-Kit
```mermaid
flowchart TB
    SK["Spec-Kit"] -->|upstream research| R["Axiom Research"]
    R -->|validated patterns| H["Independent Axiom capabilities"]
```
The architectural chain remains **Axiom domain → Axiom workflows → Axiom capabilities → ports → providers/adapters**. Spec-Kit is not a mandatory layer in this chain and does not replace Axiom's domain.
Upstream changes follow **Observe → Research → Validate → Decide → Implement natively**. Incorporation is not automatic; divergence is allowed. Approximately weekly monitoring is a future direction, not an implemented component.

## Multi-agent and Execution graph
Plan → Required Capabilities → Agent Topology → Execution Graph. Agent Planner selects roles based on capability, risk, dependencies, parallelization, cost, and complexity. Orchestrator coordinates progress, dependencies, human decisions, adherence to the Plan, Evidence, and reconciliation. Role does not determine model; Execution is not Agent.

## Project, Providers, and portability
Project is a logical concept independent of Repository and can associate multiple Repositories without requiring physical proximity, submodules, or a common provider. There is no aggregate root decision.
ADR-0004 establishes a versioned, shareable **Portable Project Manifest**, separate from machine-local state and secrets. The default portable working copy decided in human review is `~/.axiom/projects/<slug>/`; local state remains separate in `~/.axiom/state/projects/<project-id>/`.
Identity and ergonomics remain distinct:
- `id`: canonical, immutable UUID v4;
- `slug`: human-readable key unique within the installation, used in the CLI and portable folder; it can change explicitly without changing identity;
- `name`: mutable display name, not necessarily unique.
The Project can evolve incrementally through explicit, validated updates. Optional Git backing can distribute/synchronize its portable part, but this backing **is not automatically a Repository associated with the Project**. Work Item remains distinct from provider record. Provider, Capability, Integration, and Transport are separate concepts; MCP is only one possible Transport.

## Current architectural principles
1. Project differs from Repository; Axiom differs from Lingo.
2. Role differs from Model; Execution differs from Agent.
3. The domain does not depend on a specific provider, runtime, or transport.
4. Skill is an entrypoint; the central workflow tends to reside in Axiom/Lingo.
5. Operational state and Evidence do not exist only in the conversation.
6. Portable configuration contains neither secrets nor machine state.
7. Deterministic tools take precedence over probabilistic judgment.
8. Permissions and autonomy must be explicit.
9. The system must be auditable, reversible, and support multiple repositories without requiring submodules.

## Current state
ADR-0003 and ADR-0004 are **Accepted** in the current versioned state. Specification 002 is approved and the Plan remains under human review in PR #4; no executable Lingo, adapter, wizard, model discovery, agent spawning, or integration bootstrap has been implemented.
The decisions on `projects/<slug>` versus `state/projects/<project-id>`, `id + slug + name`, incremental updates, and optional Git backing were approved through human review on 2026-09-12 and still await reconciliation on GitHub before Tasks/Implementation.
