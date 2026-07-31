# Jornada SAP EWM Academy
## Fase 5 — Etapa 7: Enterprise DevOps & Cloud Platform

**Release:** 2.6.0  
**Status:** `ENTERPRISE_DEVOPS_CLOUD_ARCHITECTURE_READY`  
**Data:** 2026-07-31

## Objetivo

Estabelecer a fundação operacional em nuvem da Jornada SAP EWM Academy com automação de infraestrutura, CI/CD, GitOps, Kubernetes, segurança de supply chain, observabilidade, SRE, continuidade e FinOps.

## Modelo operacional

A operação combina DevSecOps, Site Reliability Engineering e FinOps. Todos os ambientes são provisionados por código e todas as releases utilizam artefatos imutáveis, assinados e rastreáveis.

## Stack recomendada

- GitHub e GitHub Actions
- Docker
- Kubernetes
- Terraform
- Helm e Kustomize
- Argo CD
- OpenTelemetry
- Prometheus, Grafana, Loki e Tempo
- Secret Manager ou Vault
- OCI Artifact Registry

## Ambientes

Local, Development, QA, Staging, Production e Disaster Recovery.

## Entrega

Foram definidas 7 ondas e 10 sprints planejadas.

## Condição de produção

A arquitetura somente deve receber status de produção após validação dos pipelines reais, testes de segurança, observabilidade ponta a ponta, restauração de backup, exercício de DR, testes de carga e aprovação formal de go-live.
