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
  - Docker
showInProjects: true
---

REST backend for gated communities: gatekeepers register visits, residents approve them, and the gate records entry and exit. Each role is limited to its own endpoints and residents can act only on their own flat's visits. Unanswered visits expire on a scheduled job that ShedLock runs on only one instance at a time, Flyway owns the schema, health checks cover MySQL and Redis, and the whole stack starts with Docker Compose. 12 tests run in GitHub Actions.
