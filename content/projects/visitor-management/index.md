---
date: '2025-04-25'
title: 'Visitor Management System'
github: 'https://github.com/ABHI-742/visitormanagement'
external: ''
tech:
  - Spring Boot
  - Spring Security
  - Redis
  - MySQL
  - Flyway
  - Prometheus
  - Docker
showInProjects: true
---

REST backend for gated communities: gatekeepers register visits, residents approve them, and the gate records entry and exit. Each role is limited to its own endpoints and residents can act only on their own flat's visits. Every visit change writes an event to a transactional outbox, which Notification Hub turns into live WebSocket alerts: residents see a visitor at the gate, and gatekeepers see the answer. Residents and gatekeepers get short-lived RS256 tokens for that connection. Unanswered visits expire on a scheduled job that ShedLock runs on only one instance at a time, Flyway owns the schema, and Prometheus metrics, a Grafana dashboard and per-request IDs make it observable. 21 tests run in GitHub Actions.
