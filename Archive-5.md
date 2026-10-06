# 🧠 Contexto, Memória e Rastreabilidade

> Historical archive. Source last edited 2026-09-13T00:43:06.296Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Context builder
O principal diferencial do Axiom deve ser selecionar contexto relevante, em vez de simplesmente enviar todos os arquivos ao modelo.
Para cada execução, o contexto pode incluir:
- especificação e critérios de aceitação;
- decisões arquiteturais aplicáveis;
- políticas e restrições;
- repositórios e arquivos relevantes;
- histórico recente da atividade;
- evidências e bloqueios;
- contexto compartilhado entre componentes.

## Eventos estruturados
Conversas não devem ser a única fonte de histórico. Fatos relevantes precisam ser promovidos para eventos persistidos, como:
- atividade bloqueada;
- decisão necessária;
- risco identificado;
- falha de validação;
- alteração de escopo;
- conclusão de etapa;
- aprovação ou waiver humano.

## Rastreabilidade desejada
```plain text
Requisito
→ Especificação
→ Decisão arquitetural
→ Tarefas
→ Repositórios e alterações
→ Testes e validações
→ Documentação
→ Release
```

## Operação sem IA
O sistema deve continuar capaz de listar projetos, consultar tarefas, validar estruturas, verificar inconsistências e exportar contexto mesmo quando nenhum modelo estiver disponível.

## Execution graph e Evidence
Uma Execution principal pode coordenar child Executions de arquitetura, backend, frontend, database, review e documentação. Cada child Execution deve produzir ou referenciar Evidence durável: comandos, testes, diffs, findings, mudanças em providers/documentação, status, failures e approvals.
O Orchestrator acompanha estado e resultados sem depender de chat history. `Execution != Agent`; Evidence também não é raw chat nem prova automática de correção.

## Business Context
Project pode manter glossary, domain language, acronyms, conventions, business rules, product constraints e architectural conventions como contexto durável.
A ADR-0004 e a Specification 002 já fecharam parte relevante desse boundary: Business Context pode fazer parte do Portable Project Manifest e permanecer separado do estado local. O schema concreto da v1 continua sujeito ao Plan/reconciliation atual; ownership agregado e sincronização colaborativa ampla permanecem abertos.
Documentos e contexto portátil podem ser adicionados incrementalmente por update explícito do mesmo Project, preservando `project.id`. Um backing Git opcional poderá distribuir/sincronizar esses artifacts, mas não substitui Repository associations nem authority rules.
