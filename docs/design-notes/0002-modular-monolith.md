# 0002 Modular monolith with ports and adapters
**Context.** Money needs one transaction boundary; the team is one person.
**Decision.** One deployable API split into modules. The model, the record chain, the secret store and the mailbox sit behind ports, each with a real and a simulated adapter, so tests and demos run offline.
**Consequences.** Single-unit deployment and strong consistency now; modules can be split later if a boundary proves worth it.
