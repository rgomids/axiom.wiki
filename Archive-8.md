# 📦 Previous Version — GPT-Generated SDD Harness

> Historical archive. Source last edited 2026-08-06T22:13:12.307Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Historical context
The project's first conception was a GPT responsible for generating static Spec-Driven Development harnesses for different executors.

## Previous proposal
- GitHub Spec Kit wrapper;
- agents specialized by phase;
- handoffs persisted in files;
- independent reviewers;
- policies and quality gates;
- configurable providers;
- `.agent/` structure generated per project.

## Identified limitations
- dependence on a custom GPT's capabilities and limits;
- difficulty managing many files and versions of the generator itself;
- lack of robust operational state;
- limited ability to consolidate multiple projects and repositories;
- limited role in continuous documentation maintenance;
- lack of a cross-cutting view of tasks and executions.

## Preserved elements
The evolution to Axiom retains valid concepts from the previous proposal:
- Spec-Driven Development;
- context controlled by stage;
- independent review;
- security as a gate;
- adapters by capability;
- traceability between requirements, code, and documentation;
- human participation proportional to risk.

## Status
This version remains a historical reference and source of requirements, but no longer represents the current product.
