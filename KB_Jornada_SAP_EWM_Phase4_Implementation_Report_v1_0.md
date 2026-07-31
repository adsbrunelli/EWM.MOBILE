# Jornada SAP EWM Academy
## Fase 4 — Implementação do MVP e Preparação para Produção

**Release:** 1.0.0  
**Data:** 2026-07-31  
**Status:** `IMPLEMENTATION_BASELINE_READY`

## 1. Decisão de enquadramento

Como não existia uma definição formal registrada para a Fase 4, esta release estabelece a Fase 4 como a etapa de implementação do produto, convertendo os blueprints da Fase 3 em um MVP operacional.

## 2. Escopo do MVP

- CMS administrativo com workflow e versionamento.
- Portal Web/PWA para alunos.
- Migração dos 116 artigos.
- Busca híbrida sobre 1856 chunks.
- Assistente GraphRAG com citações e abstenção.
- Seis trilhas e 116 unidades de aprendizagem.
- Avaliações exclusivamente formativas.
- Telemetria e dashboards mínimos.
- Exportação versionada para outros canais.

## 3. Itens deliberadamente postergados

- Certificação real e emissão de credenciais.
- Psicometria e proctoring.
- Aplicativos móveis nativos.
- Monitoramento automático de fontes SAP.
- Marketplace e multi-tenancy avançado.

## 4. Estratégia de arquitetura

Foi adotado um monólito modular inicialmente, com componentes extraíveis. Essa abordagem reduz complexidade operacional no MVP sem comprometer evolução futura.

Dados transacionais e editoriais serão mantidos em PostgreSQL. A busca semântica utilizará pgvector. OpenSearch poderá ser adicionado conforme volume e requisitos de busca lexical.

## 5. Plano de entrega

- **Onda 0 — Mobilização e Fundação**: 1 sprint(s); saída: arquitetura aprovada, ambientes DEV/QA disponíveis, CI/CD operacional.
- **Onda 1 — Conteúdo Governado**: 2 sprint(s); saída: 116 artigos migrados, workflow funcional, RBAC validado.
- **Onda 2 — Busca e Assistente**: 2 sprint(s); saída: chunks indexados, benchmark executado, citações e abstenção funcionais.
- **Onda 3 — Aprendizagem**: 2 sprint(s); saída: trilhas publicadas em piloto, progresso e flashcards operacionais.
- **Onda 4 — Analytics e Publicação**: 1 sprint(s); saída: dashboards MVP, exports versionados, telemetria validada.
- **Onda 5 — UAT e Go-Live**: 1 sprint(s); saída: UAT aprovado, restore e rollback testados, go-live checklist aprovado.

## 6. Dimensão do backlog

- Épicos: 10
- Ondas: 6
- Sprints planejadas: 9
- APIs iniciais: 12

## 7. Critérios de Go-Live

1. UAT aprovado.
2. RBAC e auditoria testados.
3. Conteúdo não aprovado bloqueado.
4. Benchmark RAG executado.
5. Backup, restore e rollback testados.
6. Telemetria e alertas ativos.
7. Política LGPD validada.
8. Runbook e suporte definidos.

## 8. Estado da certificação

A certificação permanece bloqueada. Os 464 itens continuam como candidatos formativos e não podem ser usados em exames oficiais até conclusão de gabaritos, rubricas, piloto, psicometria e segurança.

## 9. Próximo marco

O próximo marco é `MVP_PILOT_READY`, alcançado após as Ondas 0 a 4 e antes do UAT final.
