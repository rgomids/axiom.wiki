# ❓ Decisões Estratégicas em Aberto

> Historical archive. Source last edited 2026-09-13T00:44:19.092Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

> Esta página separa decisões aceitas, decisões humanas recentes ainda aguardando reconciliation no GitHub e perguntas realmente abertas. O GitHub continua sendo a fonte de verdade do estado técnico versionado.

## Decisão aceita — Axiom ↔ Spec-Kit
**ADR-0002:** implementação independente do Axiom orientada por aprendizados do Spec-Kit.
- Axiom possui seu próprio harness SDD, domínio e lifecycle.
- Spec-Kit é referência upstream estratégica, não runtime, dependência, framework base, adapter obrigatório ou contrato de compatibilidade.
- Import/export, adapters e compatibilidade exigem necessidade concreta e decisão própria.
- Modelo de aprendizado: **Observe → Research → Validate → Decide → Implement natively**.
- Spec-Kit Upstream Watch: **Planned**; nenhuma automação ou escolha de tecnologia foi feita.
Detalhes e evidências permanecem no [PR #2](https://github.com/rgomids/axiom/pull/2).

## Direção atual de produto
A primeira fase é uma **CLI pessoal local-first**. Colaboração para times, multi-tenancy e control plane remoto/híbrido permanecem possibilidades posteriores, não requisitos do primeiro slice.

## Modelo operacional aceito para a primeira fase
**Local-first com sincronização opcional.** A working copy portátil do Project vive localmente e pode futuramente possuir backing Git para export/sync. Cloud-first e modelo híbrido permanecem alternativas futuras, não o baseline atual.

## Papel aceito do Axiom/Lingo
Axiom define domínio, lifecycle, políticas e contratos; Lingo executa ou coordena esses contratos localmente. O sistema pode preparar contexto, conduzir workflows determinísticos, planejar/orquestrar agentes e delegar execução a runtimes externos conforme cada Specification autorizar. O escopo concreto de automação continua feature-scoped; não existe autorização global para autonomia irrestrita.

## Fonte de verdade
A separação atual já está parcialmente decidida:
- GitHub do Axiom é a fonte de verdade do estado técnico versionado do produto;
- Portable Project Manifest contém intenção compartilhável/versionável do Project;
- `~/.axiom/projects/<slug>/` é a working copy portátil padrão decidida em revisão humana;
- `~/.axiom/state/projects/<project-id>/` contém apenas estado machine-local;
- Repositories associados ao Project permanecem independentes da localização do Portable Project;
- providers externos continuam fontes autoritativas para seus próprios records, sem substituir o domínio Axiom.
Ownership agregado, colaboração remota e sincronização multiusuário ampla continuam abertos.

## Autonomia e segurança
Definir permissões por ação, ambiente, risco, projeto, usuário e executor.

## Gestão de tarefas
- modelo interno próprio;
- sincronização bidirecional com providers;
- agregação de tarefas externas;
- tarefas pertencentes ao projeto e relacionadas a múltiplos repositórios.

## Primeiro executor
Determinar qual executor será suportado inicialmente e quais capacidades formarão o contrato de integração.

## Definition of Done
Definir quais validações são obrigatórias por tipo e risco da mudança.

## Primeiro experimento/MVP escolhido
Specification 002 — **Lingo Project Initialization** é o primeiro vertical slice aprovado. O Plan permanece em revisão no PR #4. A decisão humana posterior adicionou evolução incremental por `update`, `slug` e backing Git opcional; esses pontos aguardam reconciliation versionada antes de Tasks/Implementation.

## Hipóteses tecnológicas em avaliação

> Os itens desta seção são apenas hipóteses de pesquisa. Não representam decisões arquiteturais, dependências confirmadas ou compromissos de implementação do Axiom.

### Otimização de contexto e consumo de tokens
Objetivo: avaliar mecanismos capazes de reduzir custo, melhorar a seleção de contexto e aumentar a eficiência das interações com os modelos.
- [RTK](https://github.com/rtk-ai/rtk)
- Hipótese: contribuir para a redução do consumo de tokens e para a organização do contexto entregue aos agentes.
- [Caveman](https://github.com/JuliusBrussee/caveman)
- Hipótese: oferecer mecanismos úteis de gerenciamento, persistência ou compactação de contexto.
- [Ponytail](https://github.com/DietrichGebert/ponytail)
- Hipótese: fornecer estratégias alternativas de contexto ou memória que possam ser aproveitadas pelo Axiom.
- [Graphify](https://github.com/Graphify-Labs/graphify)
- Hipótese: transformar código, documentação, schemas e configurações em um grafo de conhecimento consultável, reduzindo releituras e melhorando a recuperação estruturada de contexto para os agentes.

### Catálogo adicional de skills
Objetivo: avaliar o reaproveitamento de skills existentes como referência ou ponto de partida para capacidades especializadas.
- [Agent Skills — Tech Leads Club](https://github.com/tech-leads-club/agent-skills)
- Hipótese: acelerar a evolução do catálogo de skills por meio de análise, adaptação ou reutilização seletiva.

### Critérios mínimos de avaliação
- compatibilidade com a arquitetura e o modelo local-first;
- benefício mensurável sobre consumo de tokens ou qualidade do contexto;
- maturidade, manutenção e licença;
- impacto em segurança, privacidade e portabilidade;
- facilidade de substituição;
- custo operacional e complexidade adicionada;
- possibilidade de adoção parcial sem acoplamento estrutural.

### Resultados possíveis
Cada hipótese deverá ser classificada futuramente como:
- aceita;
- rejeitada;
- adiada;
- substituída por alternativa mais adequada.

## Decisão aceita — Lingo Control Plane
**ADR-0003 — Lingo as Axiom Local Control Plane: Accepted.**
Axiom permanece produto/domínio/políticas/contracts; Lingo é a camada executável local. Skills e runtime adapters tendem a ser entrypoints finos; workflows centrais não devem ser duplicados por runtime.

## Decisão aceita — Portable Project Manifest
**ADR-0004 — Portable Project Manifest: Accepted.**
A parte portátil do Project é explicitamente versionada e compartilhável, separada de machine-local state. `axiom.yaml` é a representação atual do contrato portátil; detalhes concretos da v1 pertencem à Specification 002/Plan.

## Decisões humanas de 2026-09-12 — pending versioned reconciliation
Estas decisões foram aprovadas em revisão humana posterior à aprovação original da Specification 002 e precisam ser reconciliadas no PR #4 antes de Tasks/Implementation:
- working copy portátil padrão: `~/.axiom/projects/<slug>/`;
- local state: `~/.axiom/state/projects/<project-id>/`;
- Project identity: `id` UUID v4 imutável + `slug` humano único por instalação + `name` de apresentação;
- `init` cria o mínimo; evolução do mesmo Project ocorre por `update` explícito e validado;
- backing Git opcional para export/sync da parte portátil, sem transformar esse backing em Repository associado ao Project;
- commit/sync remoto permanece efeito externo controlado por authority explícita.

## Questões ainda abertas
- limites futuros de Agent Planner e Orchestrator além do primeiro slice;
- runtime/model discovery e capability negotiation completos;
- Integration bootstrap e primeiros adapters reais;
- modelo colaborativo/cloud/híbrido posterior ao local-first;
- sincronização multiusuário e resolução de conflitos remotos além do backing Git inicial.
