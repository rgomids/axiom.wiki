# 🎯 MVP and Evolution Strategy

> Historical archive. Source last edited 2026-09-13T00:44:41.302Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## First vertical slice
**Specification 002 — Lingo Project Initialization is approved.** The first slice's Plan is under human review in PR #4; Tasks and Implementation remain blocked.
The latest human decision refined the slice: `init` creates the Project's identity and minimum configuration; subsequent evolution happens through explicit, validated `update`. This change still needs to be reconciled on GitHub because it revises the previous semantics of FR-012.

## Minimum slice scope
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
Runtime, Providers, Integrations, Model Profiles, Business Context, credential references, and policies remain optional in the minimum contract. A valid Project does not depend on a mandatory Provider or operational readiness.

## Outside the first slice
- full dashboard;
- multiuser collaboration;
- multi-tenancy;
- agent marketplace;
- distributed execution;
- autonomous production deployment;
- simultaneous integration with all providers;
- a dedicated runtime equivalent to a complete coding agent.

## First slice success criterion
The first slice must prove that a Project can start with a minimum configuration, preserve identity, keep portable intent separate from machine-local state, reopen/install deterministically, and evolve through explicit updates without network access or AI. The full Specification → Plan → Implementation → Evidence traversal remains a later product objective, not a completion criterion for this slice.

## Next architectural blocks
1. **Reconcile Specification 002 + Plan** — incorporate `id + slug + name`, portable working copy in `projects/<slug>`, local state in `state/projects/<id>`, incremental updates, and optional Git backing.
2. **Finalize the first slice's Plan** — schema, persistence, security, update semantics, and Acceptance Evidence; only then authorize Tasks.
3. **Runtime + Model Abstraction** — deepen discovery, Agent Profiles, Model Profiles, and portability without making Runtime mandatory for a valid Project.
4. **Capability + Integration Model** — vocabulary, negotiation, Transport, and missing-capability behavior.
5. **Execution Graph + Agent Orchestration** — Agent Planner, Orchestrator, parent/child Executions, and Evidence.
6. **Thin Runtime Skills / Adapters** — entrypoints and contracts without duplicating workflows.
7. **Portable Git backing/sync** — design export, commit, sync, authority, and conflict handling without confusing the backing repository with a Repository associated with the Project.
This is an architectural roadmap; it does not authorize Tasks or Implementation.

## Separate research track
**Spec-Kit Upstream Watch** remains Planned with no mechanism selected. Spec-Kit remains strategic upstream, not a dependency.
