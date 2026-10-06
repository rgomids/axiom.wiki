# Product flows

Intent initiates a change; a Specification bounds behavior; decisions and Plan/Tasks organize execution; validation and review produce Evidence; reconciliation updates canonical sources.

```mermaid
flowchart LR
  I["Intent"] --> S["Specify"] --> C["Clarify"] --> P["Plan"] --> T["Tasks"] --> X["Implement"] --> R["Review"] --> E["Reconcile"]
```

Stages may return for refinement. Progress depends on the gates defined for the change.

## Project and Work Item

Configure a Project explicitly, associate Repositories and context, validate the proposal and review effects before publishing state. The CWD does not automatically identify a Project. A Work Item connects intent, technical artifacts, execution, PRs and Evidence; an external projection does not replace canonical state.

## Agents and execution

The Plan guides capabilities and dependencies. The Orchestrator coordinates Executions bounded by scope and authority; the operator defines permitted Runtimes and Model Profiles. Independent work may run in parallel when isolation and reconciliation are defined. Evidence records facts; human approval remains separate.

Exact contracts, stages, metadata, gates, summaries, provenance and coordination: [Specification 004](https://github.com/rgomids/axiom/blob/main/docs/specifications/004-mvp-v1-baseline/spec.md) and [Execution Graph ADR](https://github.com/rgomids/axiom/blob/main/docs/decisions/0009-parent-child-execution-graph.md). Availability and limitations: [Specifications and Evidence](https://github.com/rgomids/axiom/blob/main/docs/specifications/README.md).

## Learning from external sources

Observe → Research → Validate → Decide → Implement natively. External patterns require a concrete problem, evidence and an independent decision; they do not create dependencies by implication.
