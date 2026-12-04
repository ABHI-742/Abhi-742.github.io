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
  - iText PDF
showInProjects: true
---

Flight search and booking app that emails passengers a PDF itinerary, with a check-in REST API limited to admins. Browser forms use CSRF-protected sessions, the API uses HTTP Basic, roles can't be set from the sign-up form, and a booking still succeeds when the email fails. 10 tests run in GitHub Actions.
