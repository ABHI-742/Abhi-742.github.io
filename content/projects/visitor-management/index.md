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
  - OpenAPI
showInProjects: true
---

REST backend for gated communities: gatekeepers register visits, residents approve them, and the gate records entry and exit. Each role is limited to its own endpoints and residents can act only on their own flat's visits. Unanswered visits expire on a schedule, photo uploads are checked by content rather than file name, and 9 tests run in GitHub Actions.
