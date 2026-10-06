# Concepts

| Concept | Explanation |
|---|---|
| Project | A logical product context; may associate independent Repositories. |
| Repository | A unit of code and Git history. Its location does not define a Project. |
| Runtime | The environment and available capabilities for executing agent work. |
| Provider | An external system accessed through capabilities; not equivalent to Transport. |
| Integration | An association/configuration for interaction; not equivalent to MCP. |
| Capability | A capability required by the work, independent of a concrete model. |
| Execution | An attempt bounded by intent, scope and authority. Not equivalent to Agent. |
| Evidence | An inspectable observation supporting a claim. Not equivalent to raw chat history. |

Normative definitions, status and domain questions: [Conceptual Model](https://github.com/rgomids/axiom/blob/main/docs/architecture/conceptual-model.md), [Provider Boundaries](https://github.com/rgomids/axiom/blob/main/docs/architecture/provider-boundaries.md) and [Project != Repository ADR](https://github.com/rgomids/axiom/blob/main/docs/decisions/0001-project-is-not-repository.md). A Role does not fix a Model; Lingo applies contracts rather than redefining the domain.
