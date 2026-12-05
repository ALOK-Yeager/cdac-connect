# Docker Infrastructure

Local infrastructure configuration for CDAC Connect.

## Services Provisioned

| Container | Image | Ports | Purpose |
| :--- | :--- | :--- | :--- |
| `cdac-mysql` | `mysql:8.4` | `3306` | Hosts `cdac_core`, `cdac_admin`, and `cdac_payments` with scoped user grants |
| `cdac-redis` | `redis:7-alpine` | `6379` | Rate-limit counters and active user ban denylist |
| `cdac-rabbitmq` | `rabbitmq:3.13-management` | `5672`, `15672` | Topic exchange `cdac.events` and management console |

## Database Initialization

`mysql-init/01-create-databases.sql` executes automatically on first volume creation, provisioning three isolated databases and three least-privilege accounts (`core_user`, `admin_user`, `pay_user`).

If initialization needs to be re-run after changing `01-create-databases.sql`:

```bash
docker compose down -v
docker compose up -d
```
