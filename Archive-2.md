# 🧭 Product Vision and Current Proposal

> Historical archive. Source last edited 2026-09-13T00:42:51.735Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

> **Axiom** is a local-first platform for governing the software development cycle assisted by AI agents, connecting intent, specifications, architecture, tasks, execution, validation, documentation, and delivery.

## The problem
The use of coding agents tends to fragment context, business rules, technical decisions, documentation, and operational tracking. In projects with multiple repositories, this fragmentation increases and reduces traceability.

## Current proposal
Axiom defines the product, domain, policies, and contracts. **Lingo is the executable local Control Plane accepted by ADR-0003** between the developer, Projects, and executing agents. The tool must:
- organize projects composed of one or more repositories;
- guide work through versioned specifications and decisions;
- prepare the appropriate context for each agent and task;
- track execution, blockers, evidence, and validations;
- keep product, architecture, ADR, and operational documentation consistent with the code;
- provide a cross-cutting view of ongoing activities;
- integrate with external tools without depending on them as the product core.

## Conceptual workflow
```mermaid
flowchart LR
    A["Ideation"] --> B["Product discovery"]
    B --> C["Specification"]
    C --> D["Architecture"]
    D --> E["Planning"]
    E --> F["Assisted execution"]
    F --> G["Validation"]
    G --> H["Documentation"]
    H --> I["Delivery"]
    I --> J["Observation and learning"]
    J --> C
```

## Positioning
Axiom does not intend to be merely a prompt generator, an isolated agent, or a replacement for Codex, Claude, or Kiro. Axiom remains the product and domain; Lingo is the executable local Control Plane, with runtime adapters preserving portability.
The current direction for Project is local-first and multi-repository: a versioned, evolving portable definition, a working copy independent of its associated Repositories, separate local state, and the future possibility of Git backing for export/sync with explicit authority.
