# CDAC Connect

An asynchronous, polyglot alumni and placement network built for CDAC students and graduates across centres and cohorts.

## Overview

CDAC centres operate across multiple locations and batches (February and August cohorts across PG-DAC, DBDA, DESD, DITISS, and allied programs). CDAC Connect provides a verified peer and alumni platform focused on placement utility rather than generic social feeds:

- **PRN and Proof Verification:** Newly registered accounts (`MEMBER`) submit CDAC details and academic proof before unlocking directory, referral, and messaging features (`VERIFIED`).
- **Structured Interview Intelligence:** Interview posts capture company, role, rounds, difficulty, and outcome, enabling centre- and company-level filtering and summary statistics.
- **Eligibility-Matched Referrals:** Alumni publish openings with academic thresholds (10th, 12th, graduation percentages, target courses, and slot limits). Eligibility is evaluated server-side, and slot acceptance uses atomic conditional updates.
- **Mentorship Bookings:** Verified alumni offer 1:1 mock interview sessions backed by an isolated Razorpay payment service with webhook signature verification and periodic reconciliation.

---

## System Architecture

The system pairs a standalone **Java Modular Monolith** (`core-service`) with decoupled **ASP.NET Core** governance (`admin-service`) and **Razorpay** payment (`payment-service`) services communicating over **RabbitMQ**.

```mermaid
flowchart TB
    WEB["React + TypeScript SPA<br/>web/ (:5173)"]

    CORE["Core Service (Modular Monolith)<br/>Java 21 / Spring Boot 3.5 (:8080)"]
    ADMIN["Admin Service<br/>.NET 10 Web API (:5100)"]
    PAY["Payment Service<br/>Java 21 / Spring Boot 3.5 (:8081)"]

    DB_CORE[("MySQL 8.4: cdac_core<br/>(core_user)")]
    DB_ADMIN[("MySQL 8.4: cdac_admin<br/>(admin_user)")]
    DB_PAY[("MySQL 8.4: cdac_payments<br/>(pay_user)")]
    REDIS[("Redis 7<br/>Rate Limits & Ban Cache (:6379)")]
    RMQ["RabbitMQ 3.13<br/>cdac.events + cdac.dlx (:5672)"]

    WEB --> CORE
    WEB --> ADMIN
    WEB --> PAY

    CORE --> DB_CORE
    CORE --> REDIS
    ADMIN --> DB_ADMIN
    PAY --> DB_PAY

    CORE <-->|"Outbox + JSON Events"| RMQ
    ADMIN <-->|"Outbox + Raw AMQP"| RMQ
    PAY -->|"Outbox: payment.completed"| RMQ
```

Detailed sequence diagrams and failure-handling semantics are documented in [docs/architecture.md](docs/architecture.md).

---

## Repository Layout

| Directory | Stack | Port | Responsibility | Documentation |
| :--- | :--- | :--- | :--- | :--- |
| `core-service/` | Java 21, Spring Boot 3.5+ | `8080` | Auth, profiles, directory, experiences, referrals, mentorship, chat | [core-service/README.md](core-service/README.md) |
| `admin-service/` | C#, .NET 10 Web API, EF Core | `5100` | Verification cases, content moderation, user bans, audit log | [admin-service/README.md](admin-service/README.md) |
| `payment-service/` | Java 21, Spring Boot 3.5+, Razorpay | `8081` | Order creation, HMAC-SHA256 webhook verification, reconciliation | [payment-service/README.md](payment-service/README.md) |
| `web/` | React, TypeScript, Vite, Tailwind | `5173` | Student/alumni portal and role-guarded `/admin/*` views | [web/README.md](web/README.md) |
| `gateway/` | .NET 10, YARP *(Tier 3)* | `5000` | Optional reverse proxy, unified CORS, correlation IDs | [gateway/README.md](gateway/README.md) |
| `docker/` | SQL, Docker Compose | `3306`, `6379`, `5672` | Local MySQL 8.4, Redis 7, RabbitMQ 3.13 provisioning | [docker/README.md](docker/README.md) |
| `docs/` | Markdown, Mermaid, ADRs | — | Architecture, schema, event contracts, threat model, ADRs | [docs/architecture.md](docs/architecture.md) |

> **Current Status:** Infrastructure configuration, database grant isolation, cross-service event/JWT contracts, and feature-sliced package directories are initialized. Application services are implemented incrementally according to the delivery tiers below.

---

## Core Design Principles

1. **Database-per-Service via Grants:** `cdac_core`, `cdac_admin`, and `cdac_payments` are isolated by separate MySQL user accounts (`core_user`, `admin_user`, `pay_user`). Services exchange data exclusively through versioned JSON events.
2. **Standalone Core Resilience:** `core-service` supports both `LOCAL` fallback and `EVENT` verification modes, allowing the primary user-facing platform to operate even when auxiliary services are offline.
3. **Transactional Outbox and Idempotency:** State changes and `outbox_messages` commit atomically in the same database transaction. Consumers use a `processed_events` ledger and natural unique keys (`request_id`, `razorpay_payment_id`) to safely absorb redeliveries.
4. **Asymmetric Authentication and Memory Token Storage:** `core-service` signs `RS256` JWTs; satellite services verify with the public key only. Access tokens stay in React memory (`15m`), paired with `HttpOnly; SameSite=Strict` rotating refresh cookies.
5. **Payment Price Integrity:** Mentorship checkout uses a short-lived `core-service`-signed booking-intent JWT containing `amountPaise`, preventing client-side price tampering without synchronous cross-service HTTP calls.

---

## Delivery Roadmap (Tier-Based)

| Tier | Scope | Milestone Target |
| :--- | :--- | :--- |
| **Tier 0** | Monorepo layout, Docker Compose, MySQL scoped grants, frozen contracts, CI setup | `v0.1-init` |
| **Tier 1 (Core Spine)** | RS256 auth + refresh rotation, CDAC profiles & directory, private proof uploads (`LOCAL` verification mode), structured interview experiences & company stats, eligibility-matched referral board with atomic slot claims | `v1.0-monolith` |
| **Tier 2 (Distributed Services)** | `.NET 10` `admin-service` (`EVENT` verification mode, moderation queue, audit log, Redis ban propagation), React `/admin/*` dashboard, Java `payment-service` (Razorpay orders, HMAC webhooks, reconciliation poller), outbox pollers + DLQs | `v2.0-services` |
| **Tier 3 (Extensions)** | MySQL + STOMP direct and cohort-room chat, optional YARP reverse proxy, optional Python FastAPI notification consumer, security scan artifacts | `v3.0-release` |

---

## Local Prerequisites & Infrastructure Setup

### Prerequisites
- JDK 21 and Maven 3.9+ (or Maven Wrapper)
- .NET 10 SDK
- Node.js LTS (20+) and npm
- Docker Desktop
- Git

### Start Local Infrastructure

```bash
cp .env.example .env
docker compose up -d
```

Verify running containers:

```bash
docker compose ps
```

- **MySQL 8.4:** `localhost:3306` (`cdac_core`, `cdac_admin`, `cdac_payments`)
- **Redis 7:** `localhost:6379`
- **RabbitMQ Management UI:** `http://localhost:15672` (credentials configured in `.env`)

---

## Documentation Index

- [Architecture & Sequence Flows](docs/architecture.md)
- [Database Schema & ER Diagrams](docs/database-schema.md)
- [Cross-Service JWT & Error Contracts](docs/contracts.md)
- [RabbitMQ Event Schemas](docs/events.md)
- [Security Controls & Threat Model](docs/security.md)
- [Git Branching & PR Workflow](docs/git-workflow.md)
- [Architecture Decision Records (ADRs)](docs/adr/)
