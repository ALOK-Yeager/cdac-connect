# Admin Service

Governance, verification, moderation, and audit microservice built with **ASP.NET Core (.NET 10)**.

## Runtime Details

- **Port:** `5100`
- **Database:** MySQL 8.4 (`cdac_admin` via `admin_user`)
- **ORM / Migrations:** Entity Framework Core (Pomelo MySQL provider)
- **Messaging:** Raw `RabbitMQ.Client` (`BackgroundService` consumers + outbox poller)
- **Authentication:** `JwtBearer` validating `RS256` tokens using `core-service` public key (`role = ADMIN` policy)

## Solution Layout

| Project | Responsibility |
| :--- | :--- |
| `AdminService.Domain/` | `VerificationCase`, `ModerationCase`, `AuditLog` entities and status enums |
| `AdminService.Infrastructure/` | `AdminDbContext`, EF migrations, `OutboxMessages`, `ProcessedEvents`, RabbitMQ worker |
| `AdminService.Api/` | Controllers (`/api/admin/verifications`, `/api/admin/moderation`, `/api/admin/audit`), exception middleware |
| `AdminService.Tests/` | Unit tests and `WebApplicationFactory` integration tests |

## Constraints

- Operates strictly on denormalized snapshots received via RabbitMQ; never queries `cdac_core`.
- Consumes and publishes schema-neutral UTF-8 JSON without framework-specific message envelopes.

## Build & Run (Once Initialized)

```bash
dotnet restore
dotnet test
dotnet run --project AdminService.Api
```
