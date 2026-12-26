# 0003 Money as a ledger, one transaction per run
**Decision.** Money is whole minor units in a double-entry ledger. Confirming a pay run commits ledger entries, payslips, audit record and outbox events in one transaction, tied to a hash of the previewed numbers; a changed preview is refused. Writes carry idempotency keys so retries are safe.
**Consequences.** A run either happens completely or not at all; double-clicks and retries cannot pay twice.
