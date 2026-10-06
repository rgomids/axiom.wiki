# Product vision

> **Axiom** is a local-first platform for governing AI-assisted software development, connecting intent, specifications, decisions, execution, evidence and delivery.

## Vision

Make AI-assisted development predictable, traceable and governable, without tying the product to a specific model, runtime, provider or external tool.

## Problem

Coding agents increase execution capacity but often fragment context, business rules, technical decisions, tasks, evidence and documentation. In products spanning multiple repositories, this fragmentation makes coordination, auditing and coherent evolution harder.

## Target users

- Developers and tech leads who use AI agents throughout the development lifecycle.
- Projects with one or more repositories and distributed knowledge.
- Teams that need to preserve decisions, context and evidence beyond conversations with models.

## Value proposition

Axiom defines the domain, policies, contracts and lifecycle. **Lingo** is the executable local control plane that applies or coordinates these contracts. Together, they should:

- organize Projects independently of a Repository;
- guide changes through Specifications and versioned decisions;
- select relevant context for each activity;
- coordinate agent execution according to risk and authority;
- produce durable Evidence;
- reconcile code, documentation and state after each change.

## Product principles

1. **Axiom is not Lingo; Project is not Repository.**
2. **Role is not Model; Execution is not Agent.**
3. **Provider is not Transport; Integration is not MCP.**
4. Specifications guide significant changes.
5. Context should be selected, not dumped in full.
6. Evidence is not raw chat history.
7. Relevant operational state must survive conversations.
8. Deterministic validation precedes probabilistic judgment.
9. Autonomy and authority must be explicit and proportional to risk.
10. The system must retain useful capabilities even when AI is unavailable.

> The direction and criteria below describe product intent, not implementation or acceptance state. Current lifecycle: [Specifications](https://github.com/rgomids/axiom/blob/main/docs/specifications/README.md).

## Product direction

The local-first E2E POC proved the basic installation, Runtime, Project, Work Item and SDD lifecycle flow. The MVP evolved this baseline and now includes an additional capability considered essential to its value proposition: **multi-runtime and multi-agent coordination within a single delivery**.

The control plane remains local-first. The experience should remain guided and intent-oriented, while development no longer depends on a single sequential agent: from an approved Plan, Axiom should derive capabilities and child Executions, respect dependencies and parallelism, resolve each child only among operator-authorized Runtimes and Model Profiles, and reconcile results into a single delivery.

The goal is not to choose “the best model” globally and automatically. The operator defines the allowed set and policies; the orchestrator describes responsibility, capabilities, complexity and budget, and Lingo resolves execution within those constraints. Agent coordination must produce structured, traceable state/artifacts without turning raw chat into workflow truth or Evidence.

The experience should also provide a **predictable output contract**: skill/CLI conclusions present a short, stable summary for success, failure, denied authority or interrupted execution; extensive details, diagnostics and Evidence belong in a referenced Markdown artifact when needed. Any text or textual artifact created by Axiom on the supported MVP path must expose enough provenance to identify Axiom, the executed version and revision/build when available.

Projects may still associate multiple Repositories. Broad collaboration, multi-tenancy and a remote control plane remain future possibilities, not initial requirements.

## Success criteria

- An intent can be traced to a Specification, decision, execution, Evidence and delivery.
- A Project can be created, validated, reopened and evolved deterministically.
- Relevant context and decisions can be recovered without relying on chat history.
- A Plan can be decomposed into an Execution Graph with child Executions bounded by scope, dependencies, authority and budget.
- At least two operator-authorized Runtime paths can participate in the same delivery without redefining Axiom's domain.
- Child Executions can coordinate contracts, blockers and artifacts through structured Axiom state and reconcile isolated work into an integrated result.
- Runtime/Model provenance and usage/cost, when supplied by the Runtime, remain correlated with the corresponding Execution.

## Current non-goals

- Replace Codex, Claude, Kiro or other coding agents.
- Build a proprietary runtime equivalent to a complete agent.
- Require cloud, multiuser collaboration or distributed execution in the first cycle.
- Treat Spec-Kit as a dependency, base framework or compatibility contract.
- Grant agents unrestricted autonomy.
