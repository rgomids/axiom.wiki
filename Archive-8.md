# 📦 Versão Anterior — Harness SDD Gerado por GPT

> Historical archive. Source last edited 2026-08-06T22:13:12.307Z. Preserved as historical content; not current product, commands, architecture, implementation or acceptance.

## Contexto histórico
A primeira concepção do projeto era um GPT responsável por gerar harnesses estáticos de Spec-Driven Development para diferentes executores.

## Proposta anterior
- wrapper do GitHub Spec Kit;
- agentes especializados por fase;
- handoffs persistidos em arquivos;
- revisores independentes;
- policies e quality gates;
- providers configuráveis;
- estrutura `.agent/` gerada por projeto.

## Limitações identificadas
- dependência das capacidades e limites de um GPT personalizado;
- dificuldade para administrar muitos arquivos e versões do próprio gerador;
- ausência de estado operacional robusto;
- pouca capacidade de consolidar múltiplos projetos e repositórios;
- papel limitado na manutenção contínua da documentação;
- falta de uma visão transversal de tarefas e execuções.

## Elementos preservados
A evolução para Axiom mantém conceitos válidos da proposta anterior:
- Spec-Driven Development;
- contexto controlado por etapa;
- revisão independente;
- segurança como gate;
- adapters por capacidade;
- rastreabilidade entre requisitos, código e documentação;
- participação humana proporcional ao risco.

## Status
Esta versão permanece como referência histórica e fonte de requisitos, mas deixou de representar o produto atual.
