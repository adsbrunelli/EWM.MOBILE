# Jornada SAP EWM Academy
## Fase 3 — Etapa 4: Sistema de Aprendizagem

**Release:** 0.5.0  
**Status:** `LEARNING_ENGINE_BLUEPRINT_READY`  
**Data:** 2026-07-31

## 1. Objetivo

Converter a Knowledge Base em um sistema de aprendizagem estruturado, com módulos, jornadas por papel, unidades, competências, avaliações, flashcards, regras de progresso e controles para certificação.

## 2. Resultado

| Indicador | Quantidade |
|---|---:|
| Artigos convertidos em unidades | 116 |
| Módulos por domínio | 30 |
| Jornadas orientadas a papel | 6 |
| Competências normalizadas | 507 |
| Avaliações derivadas | 464 |
| Flashcards gerados | 871 |
| Relações curriculares | 27 |
| Carga total estimada | 133.2 horas |

## 3. Jornadas criadas

- **Fundamentos SAP EWM** — 32 unidades; aproximadamente 35.4 horas.
- **Consultor Funcional SAP EWM** — 57 unidades; aproximadamente 62.9 horas.
- **Arquiteto de Soluções SAP EWM** — 84 unidades; aproximadamente 97.2 horas.
- **Desenvolvimento e Integração EWM** — 31 unidades; aproximadamente 38.6 horas.
- **Operações e Suporte EWM** — 43 unidades; aproximadamente 47.7 horas.
- **Criação de Conteúdo da Jornada** — 29 unidades; aproximadamente 32.6 horas.

## 4. Controles de qualidade

A geração de uma avaliação não significa que exista gabarito técnico validado. Todos os itens derivados dos exercícios existentes receberam `answer_key_status: TO_BE_CURATED`.

Nenhum certificado está habilitado nesta release. A certificação exige:

- gabaritos revisados;
- laboratórios executados e validados;
- conteúdo em estado técnico aprovado;
- critérios de identidade, tentativas e auditoria;
- revisão pedagógica.

## 5. Modelo de progressão

Uma unidade somente poderá ser concluída quando o aluno consumir o conteúdo, realizar a avaliação, atingir a nota mínima e concluir o laboratório quando aplicável.

A nota mínima padrão foi definida em 80%, mas permanece configurável.

## 6. Revisão espaçada

Os flashcards foram preparados para um algoritmo compatível com SM-2, usando intervalos iniciais de 1, 3, 7, 14, 30 e 60 dias.

Os cartões baseados apenas em conceitos receberam `DEFINITION_ENRICHMENT_REQUIRED`, pois devem ser enriquecidos com uma definição técnica validada antes da publicação.

## 7. Limitações

- O conteúdo técnico de origem permanece em revisão.
- Os laboratórios ainda não foram certificados como reproduzíveis.
- Gabaritos e rubricas não foram curados.
- A carga horária é uma estimativa baseada na densidade dos artigos.
- Os pré-requisitos automáticos são curriculares e devem ser revisados por Instructional Designer e especialista SAP EWM.

## 8. Próximos critérios para produção

Para atingir `LEARNING_ENGINE_PRODUCTION_READY`:

1. Revisar a sequência de cada jornada.
2. Curar gabaritos e rubricas.
3. Validar laboratórios em ambiente SAP.
4. Aprovar competências e níveis.
5. Definir banco de questões randômico.
6. Implementar autenticação, progresso e analytics.
7. Realizar piloto controlado com alunos.
