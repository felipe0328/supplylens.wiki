# Decisions log

Short ADRs for locked MVP choices. Product detail remains in [MVP Definition](https://github.com/felipe0328/supplylens/blob/main/docs/SupplyLens-MVP-Definition-v0.1.md); engineering ADRs may also live under `docs/decisions/` in the repo.

---

## ADR-W1: Single shared data store

**Status:** Accepted  
**Context:** Architecture contemplates multi-business workspaces. MVP is one retailer learning/portfolio app.  
**Decision:** All accepted users see the same documents, purchases, and policies. No `workspace_id` tenancy in MVP.  
**Consequences:** Simpler auth and queries; SaaS isolation is explicitly later / out of MVP.

---

## ADR-W2: Gated open registration

**Status:** Accepted  
**Context:** Need private access without building invite/OAuth infrastructure.  
**Decision:** Email + password register → `pending`; admin accept/reject; pending expires to `expired` after 48h without deleting the row; same email reuses the row.  
**Consequences:** Admin bootstrap required; spam accounts possible but cannot log in until accepted.

---

## ADR-W3: Auth-first delivery order

**Status:** Accepted  
**Context:** Architecture build-order slice 7 put auth late (real-data readiness). Upload/storage already exists.  
**Decision:** Implement backend auth as **M1** before extraction worker and review. Protect document routes early even with synthetic data.  
**Consequences:** Slight reorder vs architecture doc; multi-tenant workspace work still deferred.

---

## ADR-W4: Thin pricing now, generalize later

**Status:** Accepted  
**Context:** Full policy engine (fees, FX, tax, allocation) is valuable but heavy.  
**Decision:** Ship a small deterministic cost + margin estimate in M4; keep richer versioned policies for later.  
**Consequences:** Reports and UI must label estimates clearly; private retailer formulas stay out of the public repo.

---

## ADR-W5: RAG as a learning path after purchase facts

**Status:** Accepted  
**Context:** RAG/LLM are required learning goals but must not block core purchase workflow.  
**Decision:** Order: confirmed purchases → FTS passages → cited answers without LLM → optional grounded LLM → later embeddings/hybrid. No-LLM path always works; AI never auto-confirms.  
**Consequences:** M6 depends on M2/M3 (and ideally M5 metrics remaining DB-true); retrieval quality work is scheduled, not premature.

---

## ADR-W6: JWT access + opaque refresh

**Status:** Accepted  
**Context:** Need session logout/revoke without only relying on short JWT expiry.  
**Decision:** Short-lived JWT access tokens; refresh tokens opaque and stored in DB; rotate on use; revoke on logout.  
**Consequences:** Refresh table and rotation races must be tested; stolen refresh limited by rotation.

---

## Supersedes

Tracking issue [#41](https://github.com/felipe0328/supplylens/issues/41) held these decisions until the wiki existed. Prefer this page + [[MVP Scope]] / [[MVP Plan]] / [[Auth design]] going forward.
