---
date: '2026-10-31'
title: 'SplitPay: Real-Time Expense Splitting'
github: 'https://github.com/ABHI-742/splitpay'
external: ''
tech:
  - Node.js
  - TypeScript
  - PostgreSQL
  - Redis
  - Socket.IO
  - BullMQ
  - Stripe
showInProjects: true
---

Group expense tracker with four split methods, ledger-derived balances and a min-cash-flow algorithm that settles a group in at most n−1 payments. Changes reach every member instantly through Socket.IO and Redis pub/sub, debts are paid through Stripe Checkout with signed, idempotent webhooks (partial refunds counted once in any delivery order), and recurring bills run on BullMQ with backoff retries and a dead-letter queue. Settlements are serialised with Postgres advisory locks so a debt is never paid twice. Covered by 38 tests against real Postgres and Redis; a k6 load test held 200 req/s with 0 errors and p95 under 25 ms on one laptop.
