---
date: '2026-12-05'
title: 'dsa-ledger: DSA Practice Tracker with Lecture Q&A'
github: 'https://github.com/ABHI-742/dsa-ledger'
external: ''
tech:
  - Java 21
  - Spring Boot
  - PostgreSQL + pgvector
  - RAG
  - Testcontainers
  - Docker
showInProjects: true
---

A practice tracker for data structures and algorithms. Learners filter a problem catalog, mark solves by hand or sync them from a public LeetCode username (recorded once, so repeated syncs never double count), and compete on global and per-cohort leaderboards where ties share a rank. An insights report finds the weakest topics, tracks streaks and suggests what to practise next. Lecture transcripts are parsed, chunked and embedded into pgvector, and questions come back with a timestamped link to the moment in the video that answers them. Every AI feature works offline by default, with an OpenAI-compatible or Anthropic model available through configuration. 49 tests against real Postgres via Testcontainers; p50 under 5 ms on every measured endpoint on one laptop.
