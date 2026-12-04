---
date: '2026-12-04'
title: 'Notification Hub: Event-Driven Alerts with CDC'
github: 'https://github.com/ABHI-742/notification-hub'
external: ''
tech:
  - Spring Boot
  - Kafka
  - Debezium (CDC)
  - WebSocket / STOMP
  - PostgreSQL
  - Testcontainers
  - Docker
showInProjects: true
---

One notification service for two existing apps. Visitor Management and Flight Reservation write events to a transactional outbox, and Debezium streams them from the MySQL binlog into Kafka, so an event exists only if its change committed. Each event is checked against a versioned JSON Schema contract, then routed to live WebSocket alerts (fanned out across instances through Kafka, authenticated with short-lived RS256 tokens) or to email with the flight's PDF itinerary attached. Idempotent per event and per recipient, with retry topics, a dead-letter table and an admin replay API. 23 tests against real Kafka and Postgres via Testcontainers; the whole pipeline (11 containers) was run end to end with Docker Compose.
