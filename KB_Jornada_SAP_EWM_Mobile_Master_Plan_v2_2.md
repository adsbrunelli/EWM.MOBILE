---
title: Jornada SAP EWM Academy — Enterprise Mobile Apps
phase: F5-E3
release: 2.2.0
status: MOBILE_APPS_ARCHITECTURE_READY
---

# Visão

Aplicativos iOS e Android para aprendizagem SAP EWM, operando sobre a plataforma SaaS multi-tenant.

# Arquitetura

- Flutter
- APIs SaaS
- OIDC
- SQLite/Drift
- Secure Storage
- APNs e FCM
- Analytics e Crash Reporting

# Navegação principal

1. Início
2. Aprender
3. Biblioteca
4. Assistente IA
5. Perfil

# Escopo MVP

- Splash
- Onboarding
- Login / SSO
- MFA
- Home Dashboard
- Course Catalog
- Learning Path
- Course Player
- Article Reader
- AI Assistant
- Hybrid Search
- Flashcards
- Formative Assessment
- Downloads / Offline
- Notifications
- Profile and Progress

# Requisitos críticos

- User authenticates through OIDC and MFA where required.
- Tenant and role context are enforced in every API call.
- Learner can browse courses, paths, articles and lessons.
- Selected content can be downloaded and opened offline.
- Progress synchronizes after connectivity is restored.
- AI assistant returns source-backed answers and supports abstention.
- Push notifications respect user preferences and consent.
- All critical analytics events are emitted.
- Application passes accessibility, security and performance gates.
- Release candidates are approved for TestFlight and Google Play internal testing.
