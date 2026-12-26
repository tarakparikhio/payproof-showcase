# 0004 Tenant isolation in the database
**Decision.** Every company-owned table carries a tenant id and database row-level security enforces it, so an application bug cannot read another company's rows. The platform operator role is kept out of company data by design. Tests try to cross the boundary on purpose.
**Consequences.** Isolation does not depend on every query being written correctly. Cost: every request must set its tenant context.
