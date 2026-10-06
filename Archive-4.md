# ❓ Open Strategic Decisions

> Historical archive. Source last edited 2026-09-13T00:44:19.092Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

> This page separates accepted decisions, recent human decisions still awaiting reconciliation on GitHub, and questions that are truly open. GitHub remains the source of truth for versioned technical state.

## Accepted decision — Axiom ↔ Spec-Kit
**ADR-0002:** independent Axiom implementation guided by lessons from Spec-Kit.
- Axiom has its own SDD harness, domain, and lifecycle.
- Spec-Kit is a strategic upstream reference, not a runtime, dependency, base framework, mandatory adapter, or compatibility contract.
- Import/export, adapters, and compatibility require a concrete need and their own decision.
- Learning model: **Observe → Research → Validate → Decide → Implement natively**.
- Spec-Kit Upstream Watch: **Planned**; no automation or technology choice has been made.
Details and evidence remain in [PR #2](https://github.com/rgomids/axiom/pull/2).

## Current product direction
The first phase is a **personal local-first CLI**. Team collaboration, multi-tenancy, and a remote/hybrid control plane remain later possibilities, not requirements for the first slice.

## Accepted operational model for the first phase
**Local-first with optional synchronization.** The portable Project working copy lives locally and may have Git backing for export/sync in the future. Cloud-first and a hybrid model remain future alternatives, not the current baseline.

## Accepted role of Axiom/Lingo
Axiom defines the domain, lifecycle, policies, and contracts; Lingo executes or coordinates those contracts locally. The system can prepare context, conduct deterministic workflows, plan/orchestrate agents, and delegate execution to external runtimes as authorized by each Specification. The concrete scope of automation remains feature-scoped; there is no global authorization for unrestricted autonomy.

## Source of truth
The current separation is already partially decided:
- Axiom's GitHub is the source of truth for the product's versioned technical state;
- the Portable Project Manifest contains shareable/versionable Project intent;
- `~/.axiom/projects/<slug>/` is the default portable working copy decided in human review;
- `~/.axiom/state/projects/<project-id>/` contains only machine-local state;
- Repositories associated with the Project remain independent of the Portable Project location;
- external providers remain authoritative sources for their own records, without replacing the Axiom domain.
Aggregate ownership, remote collaboration, and broad multiuser synchronization remain open.

## Autonomy and security
Define permissions by action, environment, risk, project, user, and executor.

## Task management
- its own internal model;
- bidirectional synchronization with providers;
- aggregation of external tasks;
- tasks belonging to the project and related to multiple repositories.

## First executor
Determine which executor will be supported initially and which capabilities will form the integration contract.

## Definition of Done
Define which validations are mandatory by change type and risk.

## Selected first experiment/MVP
Specification 002 — **Lingo Project Initialization** is the first approved vertical slice. The Plan remains under review in PR #4. The later human decision added incremental evolution through `update`, `slug`, and optional Git backing; these points await versioned reconciliation before Tasks/Implementation.

## Technology hypotheses under evaluation

> The items in this section are research hypotheses only. They do not represent architectural decisions, confirmed dependencies, or Axiom implementation commitments.

### Context optimization and token consumption
Objective: evaluate mechanisms capable of reducing cost, improving context selection, and increasing the efficiency of interactions with models.
- [RTK](https://github.com/rtk-ai/rtk)
- Hypothesis: contribute to reducing token consumption and organizing the context delivered to agents.
- [Caveman](https://github.com/JuliusBrussee/caveman)
- Hypothesis: offer useful mechanisms for context management, persistence, or compression.
- [Ponytail](https://github.com/DietrichGebert/ponytail)
- Hypothesis: provide alternative context or memory strategies that Axiom could use.
- [Graphify](https://github.com/Graphify-Labs/graphify)
- Hypothesis: transform code, documentation, schemas, and configuration into a queryable knowledge graph, reducing rereads and improving structured context retrieval for agents.

### Additional skills catalog
Objective: evaluate the reuse of existing skills as references or starting points for specialized capabilities.
- [Agent Skills — Tech Leads Club](https://github.com/tech-leads-club/agent-skills)
- Hypothesis: accelerate the evolution of the skills catalog through analysis, adaptation, or selective reuse.

### Minimum evaluation criteria
- compatibility with the architecture and local-first model;
- measurable benefit for token consumption or context quality;
- maturity, maintenance, and license;
- impact on security, privacy, and portability;
- ease of replacement;
- operational cost and added complexity;
- possibility of partial adoption without structural coupling.

### Possible outcomes
Each hypothesis must eventually be classified as:
- accepted;
- rejected;
- deferred;
- replaced with a more suitable alternative.

## Accepted decision — Lingo Control Plane
**ADR-0003 — Lingo as Axiom Local Control Plane: Accepted.**
Axiom remains the product/domain/policies/contracts; Lingo is the local executable layer. Skills and runtime adapters tend to be thin entrypoints; core workflows must not be duplicated per runtime.

## Accepted decision — Portable Project Manifest
**ADR-0004 — Portable Project Manifest: Accepted.**
The portable part of the Project is explicitly versioned and shareable, separate from machine-local state. `axiom.yaml` is the current representation of the portable contract; concrete v1 details belong to Specification 002/Plan.

## Human decisions of 2026-09-12 — pending versioned reconciliation
These decisions were approved in human review after the original approval of Specification 002 and need to be reconciled in PR #4 before Tasks/Implementation:
- default portable working copy: `~/.axiom/projects/<slug>/`;
- local state: `~/.axiom/state/projects/<project-id>/`;
- Project identity: immutable UUID v4 `id` + human-readable `slug` unique per installation + display `name`;
- `init` creates the minimum; the same Project evolves through an explicit, validated `update`;
- optional Git backing for export/sync of the portable part, without turning that backing into a Repository associated with the Project;
- remote commit/sync remains an external effect controlled by explicit authority.

## Questions still open
- future limits of Agent Planner and Orchestrator beyond the first slice;
- full runtime/model discovery and capability negotiation;
- Integration bootstrap and the first real adapters;
- a collaborative/cloud/hybrid model after local-first;
- multiuser synchronization and remote conflict resolution beyond the initial Git backing.
