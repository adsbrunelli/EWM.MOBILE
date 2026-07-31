# Jornada SAP EWM Academy
## Fase 5 — Etapa 3: Enterprise Mobile Apps

**Release:** 2.2.0  
**Status:** `MOBILE_APPS_ARCHITECTURE_READY`  
**Data:** 2026-07-31

## Objetivo

Definir a implementação dos aplicativos iOS e Android da Jornada SAP EWM Academy com experiência unificada, segurança empresarial, funcionamento offline, assistente de IA, aprendizagem, notificações e analytics.

## Decisão tecnológica

A recomendação é Flutter com uma base única de código e integrações nativas quando necessário. Isso reduz duplicidade, preserva consistência visual e acelera a entrega simultânea nas duas lojas.

## Escopo MVP

- autenticação OIDC e MFA;
- dashboard;
- catálogo de cursos e trilhas;
- player de aulas;
- leitura de artigos;
- busca híbrida;
- assistente IA com citações;
- flashcards;
- avaliações formativas;
- downloads;
- sincronização offline;
- notificações;
- perfil e progresso.

## Escopo posterior

- certificações oficiais;
- marketplace completo;
- laboratórios supervisionados;
- branding avançado por tenant;
- funcionalidades administrativas extensas.

## Arquitetura offline

O conteúdo publicado é controlado pelo servidor. Anotações e progresso podem ser registrados localmente e sincronizados posteriormente. O cache e o banco local devem ser criptografados.

## Segurança

A solução prevê armazenamento seguro de tokens, certificate pinning, autorização por tenant, detecção de root/jailbreak, revogação de sessão e proteção de dados conforme LGPD.

## Entrega

Foram definidas 6 ondas e 8 sprints planejadas.

## Critério final

A etapa alcança `MOBILE_MVP_RELEASE_CANDIDATE` quando todos os fluxos críticos forem aprovados em QA, acessibilidade, segurança, performance, TestFlight e Google Play Internal Testing.
