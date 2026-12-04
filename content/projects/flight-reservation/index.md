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
  - Thymeleaf
  - Flyway
  - Docker
showInProjects: true
---

Flight search and booking app with an admin-only check-in API. A seat is taken with one conditional database update, so 10 simultaneous bookings for 3 seats give exactly 3; a one-time booking token stops a double click from booking twice, and the PDF itinerary is emailed in the background after the booking commits. Flyway migrations, health checks and Docker Compose included, with 17 tests in GitHub Actions.
