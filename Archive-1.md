# 📸 Snapshot da página raiz — 13/09/2026

> Historical archive. Source last edited 2026-09-17T12:32:10.931Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

> Registro da página raiz antes da reorganização documental de 17/09/2026. Este conteúdo é histórico e pode conter status técnico desatualizado.

## Resumo executivo
O Axiom nasce da evolução de uma proposta anterior baseada em um GPT gerador de harnesses. A direção registrada era construir uma solução mais robusta, inicialmente local-first e orientada por CLI, capaz de organizar múltiplos projetos e repositórios, preparar contexto para agentes e manter rastreabilidade entre produto, código, decisões e documentação.

## Problema central
O desenvolvimento com agentes de IA costuma fragmentar regras de negócio, decisões técnicas, tarefas, evidências, documentação e histórico de execução.

## Proposta registrada
Axiom é o produto, domínio, políticas e contratos que governam o ciclo. Lingo é o control plane local executável responsável por executar ou coordenar contratos do Axiom.
Axiom mantém harness SDD, domínio e lifecycle próprios. Spec-Kit é uma referência upstream estratégica, sem dependência de runtime ou garantia de compatibilidade.

## Princípios registrados
1. Project não é Repository; Axiom não é Lingo.
2. Role não é Model; Provider não é Transport; Integration não é MCP.
3. Spec-Driven Development orienta o fluxo.
4. Contexto deve ser selecionado.
5. Estado operacional e Evidence não existem apenas em conversas.
6. Configuração portátil não contém secrets nem estado da máquina.
7. Validações determinísticas precedem julgamento probabilístico.
8. Documentação evolui com o produto.
9. Integrações externas são adaptadores.
10. Autonomia deve ser explícita e proporcional ao risco.
11. O sistema funciona parcialmente sem IA.
12. A primeira versão valida um fluxo vertical pequeno.

## Status registrado em 13/09/2026
Specification 002 aprovada; Plan do primeiro slice do Lingo em revisão humana no PR #4. Tasks e Implementation estavam registrados como bloqueados.

## Referências registradas
- [PR #2](https://github.com/rgomids/axiom/pull/2)
- [PR #3](https://github.com/rgomids/axiom/pull/3)
- [PR #4](https://github.com/rgomids/axiom/pull/4)
- [Spec-Kit](https://github.com/github/spec-kit)
