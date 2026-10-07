# MVP Plan

Phased delivery for SupplyLens. Implementation starts at [#21](https://github.com/felipe0328/supplylens/issues/21) (User model) after planning setup.

**Auth-first reorder:** Architecture doc slice 7 treated auth/workspace isolation as late “real-data readiness.” For this MVP we pull **backend auth + gated registration to M1** so document routes are protected early, even while using synthetic data. Multi-business workspace SaaS remains out of scope ([Decisions log](Decisions-log)).

Epics [#14](https://github.com/felipe0328/supplylens/issues/14)–[#20](https://github.com/felipe0328/supplylens/issues/20) are parent issues for hierarchy only—they stay **off** the Kanban. Work tasks use project field `Phase` and GitHub milestones.

## M1 — Auth & gated registration

**Milestone:** [M1 - Auth & gated registration](https://github.com/felipe0328/supplylens/milestone/1)  
**Epic:** [#14](https://github.com/felipe0328/supplylens/issues/14) · Tasks [#21](https://github.com/felipe0328/supplylens/issues/21)–[#28](https://github.com/felipe0328/supplylens/issues/28)

**Goal:** Backend-only authentication so only accepted users can use private APIs.

**Success criteria:**

- User model with roles `admin` | `operator` and statuses including `pending`, `accepted`, `expired`, `rejected` (as needed)
- Register creates `pending`; login fails until admin accept
- Pending older than 48h → status `expired` (row kept); re-register same email reuses row → `pending`
- Short-lived JWT access + DB-backed opaque refresh (rotate on use, revoke on logout)
- Bootstrap first admin for local/dev
- Document upload/complete/delete routes require auth

## M2 — Document extraction worker

**Milestone:** [M2](https://github.com/felipe0328/supplylens/milestone/2) · Epic [#15](https://github.com/felipe0328/supplylens/issues/15) · Tasks [#29](https://github.com/felipe0328/supplylens/issues/29)–[#31](https://github.com/felipe0328/supplylens/issues/31)

**Goal:** Claim processing jobs and extract text/tables from digital PDFs.

**Success criteria:**

- Worker entrypoint with lease/claim and retry
- pdfplumber (or equivalent) extraction for selectable-text PDFs
- Document/job status updates on success and failure; unsupported types marked for manual review

## M3 — Review & confirm purchases

**Milestone:** [M3](https://github.com/felipe0328/supplylens/milestone/3) · Epic [#16](https://github.com/felipe0328/supplylens/issues/16) · Tasks [#32](https://github.com/felipe0328/supplylens/issues/32)–[#33](https://github.com/felipe0328/supplylens/issues/33)

**Goal:** Turn extraction output into human-confirmed purchase records.

**Success criteria:**

- Purchase / revision models with provenance-friendly fields
- Review API to edit and explicitly confirm; unconfirmed data is not “approved” for reports

## M4 — Simple pricing policy

**Milestone:** [M4](https://github.com/felipe0328/supplylens/milestone/4) · Epic [#17](https://github.com/felipe0328/supplylens/issues/17) · Task [#34](https://github.com/felipe0328/supplylens/issues/34)

**Goal:** Deterministic cost + margin sell-price estimate.

**Success criteria:**

- Thin policy path produces a labeled estimate from confirmed costs
- No private retailer formulas in repo; synthetic numbers only in public tests

## M5 — Purchase reports

**Milestone:** [M5](https://github.com/felipe0328/supplylens/milestone/5) · Epic [#18](https://github.com/felipe0328/supplylens/issues/18) · Task [#35](https://github.com/felipe0328/supplylens/issues/35)

**Goal:** Expose metrics over approved purchases.

**Success criteria:**

- Metrics API reads only confirmed/approved purchase facts
- No LLM required for any report number

## M6 — Search, RAG & optional LLM

**Milestone:** [M6](https://github.com/felipe0328/supplylens/milestone/6) · Epic [#19](https://github.com/felipe0328/supplylens/issues/19) · Tasks [#36](https://github.com/felipe0328/supplylens/issues/36)–[#39](https://github.com/felipe0328/supplylens/issues/39)

**Goal:** Learning milestone for retrieval and grounded answers **after** purchase facts exist.

**Success criteria (in order):**

1. Passage index + Postgres FTS
2. Question API returns cited passages without LLM
3. Optional LLM adapter; answers grounded only in those passages
4. Local embeddings experiment; compare hybrid vs keyword (learning, not a blocker for earlier steps)

No-LLM document Q&A path remains complete.

## M7 — Hardening & later

**Milestone:** [M7](https://github.com/felipe0328/supplylens/milestone/7) · Epic [#20](https://github.com/felipe0328/supplylens/issues/20) · [#40](https://github.com/felipe0328/supplylens/issues/40)

**Goal:** Capture post-core hardening and explicit out-of-MVP items so they do not leak into M1–M6.

**Success criteria:**

- Out-of-MVP list stays visible and unscheduled as core work
- Hardening / catalog depth / richer policies / real-data ops tracked here when ready

## Board hygiene

- Kanban: work tasks only; Phase iteration set (e.g. `M1 — Auth`)
- Views: “Kanban”, “M1 Auth focus”, “Backlog by phase”, “Backlog”
- Do not add epic parent cards to the project board
