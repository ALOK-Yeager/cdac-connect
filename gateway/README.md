# API Gateway (Tier 3 Optional)

Reverse proxy built with **.NET 10** and **YARP (Yet Another Reverse Proxy)**.

## Purpose

When enabled in Tier 3, consolidates backend routing behind a single origin (`http://localhost:5000`):
- `/api/admin/**` -> `admin-service` (`:5100`)
- `/api/payments/**` -> `payment-service` (`:8081`)
- `/api/**`, `/ws/**` -> `core-service` (`:8080`)

Provides centralized CORS, edge rate limiting, and `X-Correlation-Id` injection across downstream calls.
