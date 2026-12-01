# Spotter — gym management for India's independent gyms

> **Showcase repository.** Spotter (formerly Ludus) is a private, pre-launch product, so its source code is not public. This repo documents what it does, how it's built and how it's tested. Happy to walk through the code live in an interview: [linkedin.com/in/aarya-j](https://www.linkedin.com/in/aarya-j).

Spotter runs a gym end to end: memberships and renewals, GST-correct billing and UPI collection, check-ins, classes and personal training, staff roles, and a member app. It's built for India's value-tier gyms, which make up about 80% of all fitness facilities ([Deloitte × HFA, 2025](https://www.healthandfitness.org/wp-content/uploads/India-Fitness-Market-2025_FINAL_Print.pdf)).

![Gym console dashboard](docs/screenshots/dashboard.png)

<sub>All screenshots use the built-in demo gym ("Iron House") with generated members. No real people or businesses.</sub>

## What's in it

| Part | What it does | Built with |
|---|---|---|
| Gym console | Members, renewals, enquiries, attendance, payments, plans, classes, trainers, workout plans, messages, reports | React + Vite |
| Member & staff app | Check in, renew, view plans and an exercise library (Android, iOS, web) | Expo (React Native) |
| Super-admin | Runs the platform across gyms: subscriptions, limits, support | React + Vite |
| API | 300 typed procedures across 14 routers, plus webhooks, files and PDF invoices | Fastify 5, tRPC 11, Kysely |
| Database | 94 tables, 7 migrations | PostgreSQL 18 |
| Domain core | Money, GST, memberships, entitlements, permissions | Plain TypeScript, no framework |

| Members | Check-in | Plans and offers |
|---|---|---|
| ![Members](docs/screenshots/members.png) | ![Check-in](docs/screenshots/check-in.png) | ![Plans](docs/screenshots/plans.png) |

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    C[Gym console<br/>React]
    M[Member & staff app<br/>Expo]
    P[Super-admin<br/>React]
  end
  C & M & P -->|tRPC over HTTPS| API[API<br/>Fastify + tRPC]
  API -->|per-transaction tenant context| DB[(PostgreSQL 18<br/>row-level security)]
  API --> W[Job worker<br/>renewals, reminders]
  API -.->|adapters| X[Razorpay · WhatsApp · SMS · email]
  W --> DB
```

## Engineering decisions worth discussing

1. **Tenant isolation lives in the database, not just in code.** Every gym-owned table has PostgreSQL row-level security. The API sets the tenant per transaction, and platform staff use a separate database role with no path to member data. The app still checks roles (owner, manager, receptionist, trainer), so RLS is a second wall for the day the first one has a bug.
2. **Money can't be double-charged.** Amounts are stored as integer paise. Invoices get gap-free numbers (GST Rule 46), with CGST/SGST split and refunds issued as credit notes. Row locks and idempotency keys make retries, double-clicks and simultaneous coupon redemptions safe, and ledgers are append-only even for the application's own database role.
3. **Subscription access is computed from dates when a request arrives,** so a gym never loses access just because a nightly job didn't run.
4. **Security basics done properly:** argon2id passwords with timing-safe comparison, peppered session-token hashes with sliding expiry, TOTP MFA for platform staff, AES-256-GCM encryption for stored secrets with key rotation, CSP, rate limiting, and log redaction.

## Testing

| Suite | Result | What it covers |
|---|---|---|
| Domain core | **61 / 61 passing** | GST maths, memberships, entitlements, permissions |
| API integration | **99 / 99 passing** on a real PostgreSQL | Includes 16 tenant-isolation and role tests (one replays every gym procedure as a user from another gym), plus concurrency tests (idempotent sales, over-collection, coupon races) |
| Browser journeys | 41 written with Playwright (39 passed on last full run; 2 test faults fixed and re-run green) | Sign-in, members, sales, check-in, accessibility |
| Local load test | 50 gyms × 500 members: 53 req/s, 15 ms median, 65 ms p99, no failures | Laptop, not a server; an early signal, not a scale claim |

## Status (honest)

- **Done:** console, member app and super-admin working on real data; tests above; deployment rehearsed in Docker; draft legal pages.
- **Not yet:** production hosting, live Razorpay/WhatsApp/SMS (adapters tested against stubs only), Android/iOS store builds, paying gyms.
- **Next:** 5 pilot gyms in Bengaluru.

## How it was built

Designed and built by **Aarya J** (final-year B.Tech CSE, AI & ML, RV University) with AI coding agents (Claude Code). I wrote the requirements, reviewed the schema and code, and ran the test suites; I'm happy to explain any part of the design.

---
© 2026 Aarya J. All rights reserved. See [NOTICE](NOTICE).
