---
date: '2025-05-03'
title: 'Flight Reservation System'
github: 'https://github.com/ABHI-742/flighbooker'
external: ''
tech:
  - Spring Boot
  - Spring Security
  - Spring Data JPA
  - MySQL
  - Flyway
  - Debezium (CDC)
  - Prometheus
  - Docker
showInProjects: true
---

Flight search and booking app with an admin-only check-in API. A seat is taken with one conditional database update, so 10 simultaneous bookings for 3 seats give exactly 3, and a one-time booking token stops a double click from booking twice. Each booking writes an event to a transactional outbox in the same transaction; the itinerary email moved from an in-app polling worker to Notification Hub, which receives the event through Debezium and Kafka and fetches the PDF from a token-protected endpoint. Prometheus metrics, a Grafana dashboard and request IDs; a k6 load test booked 1,718 seats with 0 errors and no overselling. 24 tests in GitHub Actions.
