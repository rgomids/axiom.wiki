# Visão do produto

> **Axiom** é uma plataforma local-first para governar o desenvolvimento de software assistido por agentes de IA, conectando intenção, especificações, decisões, execução, evidências e entrega.

## Visão
Tornar o desenvolvimento assistido por IA previsível, rastreável e governável, sem prender o produto a um modelo, runtime, provider ou ferramenta externa específica.

## Problema
Agentes de código aumentam a capacidade de execução, mas frequentemente fragmentam contexto, regras de negócio, decisões técnicas, tarefas, evidências e documentação. Em produtos com múltiplos repositórios, essa fragmentação dificulta coordenação, auditoria e evolução coerente.

## Usuários-alvo
- Desenvolvedores e tech leads que utilizam agentes de IA no ciclo de desenvolvimento.
- Projetos com um ou mais repositórios e conhecimento distribuído.
- Times que precisam preservar decisões, contexto e evidências além das conversas com modelos.

## Proposta de valor
O Axiom define domínio, políticas, contratos e lifecycle. **Lingo** é o control plane local executável que aplica ou coordena esses contratos. Juntos, eles devem:
- organizar Projects independentes de Repository;
- orientar mudanças por Specification e decisões versionadas;
- selecionar contexto relevante por atividade;
- coordenar execução com agentes conforme risco e autoridade;
- produzir Evidence durável;
- reconciliar código, documentação e estado após cada mudança.

## Princípios do produto
1. **Axiom não é Lingo; Project não é Repository.**
2. **Role não é Model; Execution não é Agent.**
3. **Provider não é Transport; Integration não é MCP.**
4. Specification orienta mudanças significativas.
5. Contexto deve ser selecionado, não despejado integralmente.
6. Evidence não é raw chat history.
7. Estado operacional relevante deve sobreviver às conversas.
8. Validações determinísticas precedem julgamento probabilístico.
9. Autonomia e authority devem ser explícitas e proporcionais ao risco.
10. O sistema deve manter capacidades úteis mesmo sem IA disponível.

> Direção e critérios abaixo descrevem intenção de produto, não estado de implementação ou acceptance. Lifecycle atual: [Specifications](https://github.com/rgomids/axiom/blob/main/docs/specifications/README.md).

## Direção de produto
A POC E2E local-first comprovou o fluxo básico de instalação, Runtime, Project, Work Item e lifecycle SDD. O MVP evoluiu esse baseline e agora incorpora uma capacidade adicional considerada essencial para a proposta de valor: **coordenação multi-runtime e multi-agent dentro de uma entrega única**.
O control plane continua local-first. A experiência deve permanecer guiada e orientada à intenção, mas o desenvolvimento deixa de depender de um único agente sequencial: a partir de um Plan aprovado, o Axiom deve conseguir derivar capabilities e child Executions, respeitar dependências e paralelismo, resolver cada child somente entre Runtimes e Model Profiles autorizados pelo operador e reconciliar os resultados em uma única entrega.
O objetivo não é escolher automaticamente “o melhor modelo” de forma global. O operador define o conjunto permitido e suas políticas; o orquestrador descreve responsabilidade, capabilities, complexidade e budget, e o Lingo resolve a execução dentro dessas restrições. Coordenação entre agentes deve produzir estado/artifacts estruturados e rastreáveis, sem transformar raw chat em workflow truth ou Evidence.
Além disso, a experiência deve possuir um **contrato previsível de saída**: conclusões de skills/CLI apresentam um summary curto e estável para sucesso, falha, authority negada ou execução interrompida; detalhes extensos, diagnósticos e Evidence ficam em artifact Markdown referenciado quando necessário. Todo texto ou artifact textual criado pelo Axiom no caminho suportado do MVP deve expor proveniência suficiente para identificar Axiom, versão executada e revisão/build quando disponível.
Projects continuam podendo associar múltiplos Repositories. Colaboração ampla, multi-tenancy e control plane remoto permanecem possibilidades futuras, não requisitos iniciais.

## Critérios de sucesso
- Uma intenção pode ser rastreada até Specification, decisão, execução, Evidence e entrega.
- Um Project pode ser criado, validado, reaberto e evoluído de forma determinística.
- Contexto e decisões relevantes são recuperáveis sem depender de histórico de chat.
- Um Plan pode ser decomposto em um Execution Graph com child Executions limitadas por scope, dependências, authority e budget.
- Pelo menos dois Runtime paths autorizados pelo operador podem participar da mesma entrega sem redefinir o domínio do Axiom.
- Child Executions podem coordenar contratos, blockers e artifacts por estado estruturado do Axiom e reconciliar trabalho isolado em um resultado integrado.
- Runtime/Model provenance e uso/custo, quando fornecidos pelo Runtime, permanecem correlacionáveis à Execution correspondente.

## Non-goals atuais
- Substituir Codex, Claude, Kiro ou outros agentes de código.
- Construir um runtime próprio equivalente a um agente completo.
- Exigir cloud, colaboração multiusuário ou execução distribuída no primeiro ciclo.
- Tratar Spec-Kit como dependência, framework base ou contrato de compatibilidade.
- Conceder autonomia irrestrita a agentes.
