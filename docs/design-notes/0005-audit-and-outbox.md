# 0005 Append-only audit chain and outbox
**Decision.** Important actions write append-only, hash-linked audit events that a read-only auditor can verify. Records for the external chain and webhook events are written in the same transaction as the change, then delivered by a worker with retries, backoff and dead letters.
**Consequences.** No lost or phantom events after a crash; delivery is at-least-once, so receivers must be idempotent. Chaos checks (kill services, fail the webhook, restart mid-run) pass.
