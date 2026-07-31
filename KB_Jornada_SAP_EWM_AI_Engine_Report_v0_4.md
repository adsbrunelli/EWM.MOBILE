# Jornada SAP EWM Academy — Relatório do Motor de IA v0.4.0

## Controle

- **Fase:** 3 — Publicação, IA e Ecossistema
- **Etapa:** 2 — Motor de IA
- **Data:** 2026-07-31
- **Status:** `AI_ENGINE_BLUEPRINT_READY`
- **Artigos processados:** 116
- **Chunks recuperáveis:** 1856
- **Arestas do grafo:** 1362
- **Consultas de avaliação:** 60

## Implementação realizada

A release estabelece uma arquitetura **Hybrid GraphRAG**, combinando busca lexical, busca vetorial, expansão por grafo, reranking, filtragem de evidências e geração de respostas com citações por artigo e seção.

### Pipeline operacional

1. Normalização da pergunta.
2. Classificação de intenção.
3. Resolução de entidades e aliases.
4. Recuperação lexical.
5. Recuperação vetorial, após definição do provedor de embeddings.
6. Expansão por relacionamentos do Knowledge Graph.
7. Reranking.
8. Filtro de evidências e aplicabilidade SAP.
9. Geração da resposta.
10. Validação de citações, confiança e limitações.

## Contrato de resposta

Toda resposta produzida pelo motor deverá conter:

- resposta objetiva;
- evidências recuperadas;
- confiança (`high`, `medium` ou `low`);
- limitações;
- conteúdos relacionados;
- citações no formato `[KB-EWM-######seção-parte]`.

## Política de evidência

O motor distingue quatro classes:

- **Confirmado em fonte oficial SAP**;
- **Experiência de projeto**;
- **Inferência técnica**;
- **Conteúdo em revisão**.

A presença de um artigo no índice não autoriza tratar seu conteúdo como validado. O estado `official_validation`, as fontes e os controles de qualidade continuam obrigatórios.

## Índice gerado

Os 1856 chunks foram gerados a partir de seções estruturadas, preservando domínio, artigo, aliases, tags, status de validação e âncora de citação. Nenhum embedding foi fabricado; todos os registros estão marcados como `PENDING` até a escolha do modelo vetorial.

## Grafo operacional

Foram materializadas 1362 arestas iniciais a partir de:

- referências cruzadas explícitas;
- conceitos declarados;
- objetos SAP citados.

As relações com objetos SAP permanecem como `candidate` enquanto o catálogo de objetos não concluir a validação técnica.

## Guardrails obrigatórios

1. Não inventar objetos técnicos SAP.
2. Não apresentar conteúdo não validado como documentação oficial.
3. Explicitar diferenças de release e modelo de implantação.
4. Proteger informações confidenciais de clientes.
5. Abster-se ou qualificar a resposta quando não houver evidência suficiente.

## Critérios de aceite para produção

A implantação somente deverá ser promovida para `AI_ENGINE_PRODUCTION_READY` após:

- escolha e teste do modelo de embeddings;
- geração do índice vetorial;
- definição do banco ou serviço de busca;
- curadoria das respostas-padrão do conjunto de avaliação;
- testes de precisão, groundedness, cobertura e abstenção;
- validação de segurança e confidencialidade;
- teste de carga e observabilidade.

## Limitações registradas

- Nenhum vetor foi gerado nesta etapa.
- O benchmark ainda exige respostas-padrão revisadas por especialista SAP EWM.
- A qualidade das respostas permanece limitada pela maturidade técnica dos artigos de origem.
- O motor não promove automaticamente artigos para revisão ou publicação.
