# 🧭 Visão do Produto e Proposta Atual

> Historical archive. Source last edited 2026-09-13T00:42:51.735Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

> **Axiom** é uma plataforma local-first para governar o ciclo de desenvolvimento de software assistido por agentes de IA, conectando intenção, especificações, arquitetura, tarefas, execução, validação, documentação e entrega.

## O problema
O uso de agentes de código tende a fragmentar contexto, regras de negócio, decisões técnicas, documentação e acompanhamento operacional. Em projetos com múltiplos repositórios, essa fragmentação aumenta e reduz a rastreabilidade.

## Proposta atual
Axiom define o produto, o domínio, as políticas e os contratos. **Lingo é o Control Plane local executável aceito pela ADR-0003** entre o desenvolvedor, os Projects e os agentes executores. A ferramenta deve:
- organizar projetos compostos por um ou vários repositórios;
- orientar o trabalho por especificações e decisões versionadas;
- preparar o contexto adequado para cada agente e tarefa;
- acompanhar execução, bloqueios, evidências e validações;
- manter documentação de produto, arquitetura, ADRs e operação coerente com o código;
- permitir visão transversal das atividades em andamento;
- integrar-se a ferramentas externas sem depender delas como núcleo do produto.

## Fluxo conceitual
```mermaid
flowchart LR
    A["Ideação"] --> B["Descoberta de produto"]
    B --> C["Especificação"]
    C --> D["Arquitetura"]
    D --> E["Planejamento"]
    E --> F["Execução assistida"]
    F --> G["Validação"]
    G --> H["Documentação"]
    H --> I["Entrega"]
    I --> J["Observação e aprendizado"]
    J --> C
```

## Posicionamento
Axiom não pretende ser apenas um gerador de prompts, um agente isolado ou um substituto de Codex, Claude ou Kiro. Axiom permanece o produto e domínio; Lingo é o Control Plane local executável, com runtime adapters preservando portabilidade.
A direção atual de Project é local-first e multi-repository: definição portátil versionada e evolutiva, working copy independente dos Repositories associados, estado local separado e possibilidade futura de backing Git para export/sync com authority explícita.
