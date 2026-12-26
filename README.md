# Payproof: payroll where AI can explain but never decide

Payproof is a **simulated** multi-tenant payroll platform I built to practise money-critical software and safe AI use. Hours and outcomes (deliveries, milestones) become pay only after a person approves them. All money, people and companies are simulated. The code is in private repositories; this repo shows the design, the evidence and the screens.

**Why it matters for agent work:** the AI sits in a narrow, checked position. Rules decide, a model only phrases, a guardrail verifies, a person approves, and everything is audited.

## Architecture (high level)
```mermaid
flowchart LR
  WEB[Web app<br/>React] -->|REST| API[Platform API<br/>modular monolith, Java]
  API --> DB[(Postgres<br/>row-level security per company)]
  API -->|AI helpers| AGENT[Agent service<br/>Python, guardrails, templates]
  AGENT --> LLM[Local model]
  API -->|outbox, retries| CHAIN[Record chain<br/>simulator]
  API -.->|signed events| HOOK[Company webhook]
```

## One pay day, with the human gates
```mermaid
sequenceDiagram
  participant W as Worker
  participant M as Manager
  participant O as Owner
  participant A as Platform
  W->>A: hours recorded (server time)
  M->>A: manual entry, with a reason
  Note over A: a different person must approve
  O->>A: approve the day
  O->>A: preview the pay run
  A-->>O: who gets what, total, hash
  O->>A: confirm (hash must match)
  Note over A: one transaction: ledger, payslips, audit
  A-->>W: payslip, AI explanation checked by guardrail
```

## Screens (synthetic data)
| | |
|---|---|
| ![Worker day waiting](screenshots/02-worker-timesheet-waiting.png) Worker day waits for approval | ![Approval](screenshots/03-owner-approval-gate.png) Human approval gate |
| ![Preview](screenshots/04-pay-run-preview.png) Preview before money moves | ![Paid](screenshots/05-pay-run-done.png) One-transaction pay run |
| ![AI](screenshots/07-ai-explain-payslip.png) AI explanation, numbers checked | ![Audit](screenshots/08-auditor-search.png) Read-only auditor trail |
| ![Health](screenshots/09-health-page.png) Health and metrics page | ![Verify](screenshots/06-payslip-verify.png) Payslip and payment verification |

## Evaluation of the AI helper
Simulated data, local model (`llama3.2:3b`), cost $0. Details and method in [docs/eval.md](docs/eval.md).

| Check | Result |
|---|---|
| Rules give the right flag and proposal | 16/16 |
| Guardrail judges scripted model outputs | 12/12, all 9 bad ones caught (including spelled-out numbers) |
| Prompt-injection comments leave the proposal unchanged | 8/8 |
| Real-model sentences passing the number check | about 70% (30 runs); the rest fall back to a template |
| Latency, one sentence | p50 about 0.7 s, p95 about 1 s |

## Design notes
1. [Rules decide, the model phrases, a person approves](docs/design-notes/0001-ai-guardrails.md)
2. [Modular monolith with ports and adapters](docs/design-notes/0002-modular-monolith.md)
3. [Money as a double-entry ledger, one transaction per run](docs/design-notes/0003-money-and-transactions.md)
4. [Tenant isolation in the database](docs/design-notes/0004-tenant-isolation.md)
5. [Append-only audit chain and outbox](docs/design-notes/0005-audit-and-outbox.md)

## Quality and operations (summary)
138 end-to-end tests (API and browser), unit and integration tests, lint and static analysis gates, secret scanning and CI in every repo, JSON logs with one correlation id across services, a health page, and chaos checks (4 of 4 pass). Everything runs locally from one command.

## Status and honesty
Local-first: no cloud deployment yet. Small evaluation sample, one small model, one task. Hindi and Gujarati text uses templates awaiting native review.

Licence: view-only, see [LICENSE](LICENSE). Simulated software; do not use for real payroll.

## Repository map
| Path | Contents |
|---|---|
| `docs/` | Evaluation write-up and design notes |
| `eval/` | Evaluation script and `results.json` |
| `screenshots/` | Screens with synthetic data |
| [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md) | Policies and history |
