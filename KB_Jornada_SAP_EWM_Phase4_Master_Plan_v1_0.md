---
title: "Jornada SAP EWM Academy — Phase 4 Implementation Master Plan"
release: "1.0.0"
phase: "F4"
status: "IMPLEMENTATION_BASELINE_READY"
generated_at: "2026-07-31"
---

# Visão

Implementar um MVP vertical da Jornada SAP EWM Academy que permita administrar, publicar, pesquisar, aprender e medir, preservando governança e rastreabilidade.

# Arquitetura

```text
Admin Web ───────┐
Learner Web/PWA ─┼── API Platform
                 │
                 ├── CMS & Workflow
                 ├── Search & Retrieval
                 ├── AI Orchestration
                 ├── Learning & Assessment
                 ├── Analytics Events
                 └── Release Management

PostgreSQL + pgvector
Object Storage
Redis
Observability Stack
```

# Épicos

## EPIC-01 — Platform Foundation (P0)

- Resultados: repositório; CI/CD; ambientes; observabilidade; segredos.
- Aceite: deploy automatizado em DEV e QA; rollback testado; logs centralizados.

## EPIC-02 — Identity & RBAC (P0)

- Resultados: login; papéis; permissões; auditoria.
- Aceite: Author não publica; Publisher publica; ações críticas auditadas.

## EPIC-03 — Content Migration & CMS (P0)

- Resultados: importar 116 artigos; workflow; versionamento; preview.
- Aceite: 116 artigos importados; histórico imutável; publicação bloqueada sem aprovação.

## EPIC-04 — Hybrid Search (P0)

- Resultados: indexar 1.856 chunks; lexical; vetorial; filtros; reranking.
- Aceite: recall@10 medido; latência p95 definida; fontes retornadas.

## EPIC-05 — AI Assistant / GraphRAG (P0)

- Resultados: RAG; citações; confiança; abstenção; feedback.
- Aceite: respostas citadas; sem evidência => abstenção; 60 queries benchmark executadas.

## EPIC-06 — Learning Experience (P1)

- Resultados: 6 trilhas; 116 unidades; progresso; flashcards.
- Aceite: matrícula; progresso persistido; revisão espaçada funcional.

## EPIC-07 — Formative Assessment (P1)

- Resultados: avaliações formativas; tentativas; rubricas manuais.
- Aceite: não usar itens como certificação; resultados auditáveis; feedback ao aluno.

## EPIC-08 — Analytics MVP (P1)

- Resultados: event catalog; dashboard básico; funil de aprendizagem; AI quality.
- Aceite: eventos validados; dashboard operacional; PII controlada.

## EPIC-09 — Publishing & Export (P1)

- Resultados: Markdown; JSON; PDF-ready payload; Hotmart package; NotebookLM package.
- Aceite: mesma versão em todos os canais; changelog; manifesto de exportação.

## EPIC-10 — Security, LGPD & Resilience (P0)

- Resultados: DPIA-lite; retenção; backup; restore; rate limits; WAF.
- Aceite: restore testado; dados sensíveis minimizados; pentest antes do PROD.

# Ondas

## Onda 0 — Mobilização e Fundação

- Duração: 1 sprint(s)
- Épicos: EPIC-01, EPIC-10
- Critérios de saída: arquitetura aprovada; ambientes DEV/QA disponíveis; CI/CD operacional

## Onda 1 — Conteúdo Governado

- Duração: 2 sprint(s)
- Épicos: EPIC-02, EPIC-03
- Critérios de saída: 116 artigos migrados; workflow funcional; RBAC validado

## Onda 2 — Busca e Assistente

- Duração: 2 sprint(s)
- Épicos: EPIC-04, EPIC-05
- Critérios de saída: chunks indexados; benchmark executado; citações e abstenção funcionais

## Onda 3 — Aprendizagem

- Duração: 2 sprint(s)
- Épicos: EPIC-06, EPIC-07
- Critérios de saída: trilhas publicadas em piloto; progresso e flashcards operacionais

## Onda 4 — Analytics e Publicação

- Duração: 1 sprint(s)
- Épicos: EPIC-08, EPIC-09
- Critérios de saída: dashboards MVP; exports versionados; telemetria validada

## Onda 5 — UAT e Go-Live

- Duração: 1 sprint(s)
- Épicos: EPIC-01, EPIC-10
- Critérios de saída: UAT aprovado; restore e rollback testados; go-live checklist aprovado

# Definition of Done
- Código revisado e integrado.
- Testes automatizados aprovados.
- Critérios de aceite demonstrados.
- Logs, métricas e alertas configurados.
- Documentação técnica atualizada.
- Migração e rollback testados quando aplicável.
- Controle de segurança e LGPD validado.
- Product Owner e responsável técnico aprovam a entrega.
