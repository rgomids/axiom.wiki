# Fluxos de produto

Intenção inicia mudança; Specification delimita comportamento; decisões e Plan/Tasks organizam execução; validação e revisão produzem Evidence; reconciliação atualiza fontes canônicas.

```mermaid
flowchart LR
  I["Intent"] --> S["Specify"] --> C["Clarify"] --> P["Plan"] --> T["Tasks"] --> X["Implement"] --> R["Review"] --> E["Reconcile"]
```

Etapas podem retornar para refinamento. Avanço depende dos gates previstos para a mudança.

## Project e Work Item

Configure Project explicitamente, associe Repositories e contexto, valide proposta e revise efeitos antes de publicar estado. CWD não identifica automaticamente Project. Work Item conecta intenção, artifacts técnicos, execução, PRs e Evidence; projeção externa não substitui estado canônico.

## Agentes e execução

Plan orienta capabilities e dependências. Orchestrator coordena execuções limitadas por scope e authority; operador define Runtime e Model Profiles permitidos. Trabalho independente pode ocorrer em paralelo quando isolamento e reconciliação estiverem definidos. Evidence registra fatos; aprovação humana permanece separada.

Contratos exatos, stages, metadata, gates, summary, provenance e coordenação: [Specification 004](https://github.com/rgomids/axiom/blob/main/docs/specifications/004-mvp-v1-baseline/spec.md) e [Execution Graph ADR](https://github.com/rgomids/axiom/blob/main/docs/decisions/0009-parent-child-execution-graph.md). Disponibilidade e limites: [Specifications e Evidence](https://github.com/rgomids/axiom/blob/main/docs/specifications/README.md).

## Aprendizado externo

Observe → Research → Validate → Decide → Implement natively. Padrões externos exigem problema concreto, evidência e decisão própria; não criam dependência por implicação.
