# 🧠 Context, Memory, and Traceability

> Historical archive. Source last edited 2026-09-13T00:43:06.296Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Context builder
Axiom's main differentiator should be selecting relevant context instead of simply sending all files to the model.
For each execution, context may include:
- specification and acceptance criteria;
- applicable architectural decisions;
- policies and constraints;
- relevant repositories and files;
- recent activity history;
- evidence and blockers;
- context shared between components.

## Structured events
Conversations must not be the only source of history. Relevant facts need to be promoted into persisted events, such as:
- blocked activity;
- decision required;
- identified risk;
- validation failure;
- scope change;
- stage completion;
- human approval or waiver.

## Desired traceability
```plain text
Requirement
→ Specification
→ Architectural decision
→ Tasks
→ Repositories and changes
→ Tests and validations
→ Documentation
→ Release
```

## Operation without AI
The system must remain capable of listing projects, querying tasks, validating structures, checking inconsistencies, and exporting context even when no model is available.

## Execution graph and Evidence
A main Execution can coordinate child Executions for architecture, backend, frontend, database, review, and documentation. Each child Execution must produce or reference durable Evidence: commands, tests, diffs, findings, changes in providers/documentation, status, failures, and approvals.
The Orchestrator tracks state and results without depending on chat history. `Execution != Agent`; Evidence is also neither raw chat nor automatic proof of correctness.

## Business Context
Project can maintain a glossary, domain language, acronyms, conventions, business rules, product constraints, and architectural conventions as durable context.
ADR-0004 and Specification 002 have already settled a relevant part of this boundary: Business Context can be part of the Portable Project Manifest and remain separate from local state. The concrete v1 schema remains subject to the current Plan/reconciliation; aggregate ownership and broad collaborative synchronization remain open.
Documents and portable context can be added incrementally through an explicit update of the same Project, preserving `project.id`. Optional Git backing may distribute/synchronize those artifacts, but it does not replace Repository associations or authority rules.
