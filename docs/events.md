# CDAC Connect — RabbitMQ Event Contracts (v1)

- **Exchange:** `cdac.events` (Topic, Durable)
- **Dead-Letter Exchange:** `cdac.dlx` (paired with `*.dlq` queues, `default-requeue-rejected: false`)
- **Wire Format:** Schema-neutral UTF-8 `camelCase` JSON (`RabbitMQ.Client` in .NET, Spring AMQP Jackson in Java).
- **Idempotency:** Every consumer records `eventId` in `processed_events(event_id PK)` inside the same DB transaction as the state change, alongside natural unique keys.

---

## 1. `verification.requested`
- **Producer:** `core-service` (Outbox) -> **Consumer:** `admin-service` (`admin.verification-requested`)
- **Idempotency Key:** `requestId` (UNIQUE index on `cdac_admin.verification_cases.request_id`)

```json
{
  "eventId": "uuid-v4",
  "occurredAt": "2026-12-06T10:00:00Z",
  "correlationId": "uuid-v4",
  "requestId": 101,
  "userId": 42,
  "prn": "240340120001",
  "fullName": "Rahul Patil",
  "claimedType": "STUDENT",
  "centre": "Pune",
  "course": "DAC",
  "batchYear": 2026,
  "batchMonth": 8,
  "proofObjectKey": "proofs/42/uuid.png",
  "note": "Roll no 1234"
}
```

## 2. `verification.decided`
- **Producer:** `admin-service` (Outbox) -> **Consumer:** `core-service` (`core.verification-decided`)
- **Idempotency Check:** `processed_events` + `verification_requests.status == PENDING`

```json
{
  "eventId": "uuid-v4",
  "occurredAt": "2026-12-06T10:05:00Z",
  "correlationId": "uuid-v4",
  "requestId": 101,
  "userId": 42,
  "approved": true,
  "claimedType": "STUDENT",
  "reviewerNote": "Verified against CDAC ID",
  "decidedAt": "2026-12-06T10:05:00Z"
}
```

## 3. `report.created`
- **Producer:** `core-service` (Outbox) -> **Consumer:** `admin-service` (`admin.report-created`)

```json
{
  "eventId": "uuid-v4",
  "occurredAt": "2026-12-06T11:00:00Z",
  "correlationId": "uuid-v4",
  "reportId": 15,
  "reporterId": 77,
  "targetType": "POST",
  "targetId": 309,
  "reason": "SPAM",
  "details": "Promotional link",
  "snapshot": {
    "authorId": 88,
    "authorPrn": "240340120088",
    "excerpt": "First 300 chars of reported content..."
  }
}
```

## 4. `moderation.action-taken`
- **Producer:** `admin-service` (Outbox) -> **Consumer:** `core-service` (`core.moderation-actions`)
- **`action`:** `CONTENT_REMOVED | USER_BANNED | USER_UNBANNED`

```json
{
  "eventId": "uuid-v4",
  "occurredAt": "2026-12-06T11:10:00Z",
  "correlationId": "uuid-v4",
  "targetType": "POST",
  "targetId": 309,
  "userId": 88,
  "action": "USER_BANNED",
  "reason": "Repeated spam",
  "bannedUntil": null
}
```

## 5. `payment.completed`
- **Producer:** `payment-service` (Outbox) -> **Consumer:** `core-service` (`core.payment-completed`)

```json
{
  "eventId": "uuid-v4",
  "occurredAt": "2026-12-06T12:00:00Z",
  "correlationId": "uuid-v4",
  "sessionId": 501,
  "orderId": 9001,
  "razorpayOrderId": "order_Pxyz123",
  "razorpayPaymentId": "pay_Pabc456",
  "amountPaise": 19900,
  "paidAt": "2026-12-06T11:59:40Z"
}
```

## 6. `notification.requested` *(Room Left Open — Optional P2 Python FastAPI)*
- **Producers:** `core-service` / `admin-service` / `payment-service` -> **Consumer:** `notification-service` (`notification.requests`)

```json
{
  "eventId": "uuid-v4",
  "occurredAt": "2026-12-06T12:05:00Z",
  "recipientId": 42,
  "type": "VERIFICATION_DECIDED",
  "title": "Verification Approved",
  "body": "Welcome to CDAC Connect!",
  "channel": "IN_APP"
}
```
