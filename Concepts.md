# Conceitos

| Conceito | Explicação |
|---|---|
| Project | Contexto lógico de produto; pode associar Repositories independentes. |
| Repository | Unidade de código e histórico Git. Não define Project por sua localização. |
| Runtime | Ambiente e capabilities disponíveis para executar trabalho de agentes. |
| Provider | Sistema externo acessado por capabilities; não equivale a Transport. |
| Integration | Associação/configuração para interação; não equivale a MCP. |
| Capability | Capacidade necessária ao trabalho, independente de modelo concreto. |
| Execution | Tentativa delimitada por intenção, scope e authority. Não equivale a Agent. |
| Evidence | Observação inspecionável que sustenta afirmação. Não equivale a histórico bruto de chat. |

Definições normativas, status e questões de domínio: [Conceptual Model](https://github.com/rgomids/axiom/blob/main/docs/architecture/conceptual-model.md), [Provider Boundaries](https://github.com/rgomids/axiom/blob/main/docs/architecture/provider-boundaries.md) e [Project != Repository ADR](https://github.com/rgomids/axiom/blob/main/docs/decisions/0001-project-is-not-repository.md). Role não fixa Model; Lingo aplica contratos, não redefine domínio.
