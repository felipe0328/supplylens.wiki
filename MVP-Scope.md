# MVP Scope

Locked product scope for the SupplyLens learning / portfolio MVP. Do not reopen these boundaries unless explicitly decided.

## In MVP

- **Auth (backend first):** email + password; open register → `pending`; admin accept before login; roles `admin` | `operator`.
- **Document upload & storage:** digital PDF upload intent → private object storage (MinIO/R2-style) → complete upload → processing job (already largely in place).
- **Extraction worker:** digital PDFs with selectable text via deterministic tools (e.g. pdfplumber); image-only/scanned PDFs preserved, marked unsupported for automatic extraction, routed to manual review.
- **Review & confirm purchases:** editable drafts with provenance; human confirmation required before purchase facts are trusted.
- **Simple pricing:** small cost + margin sell-price estimate first; generalize the policy engine later.
- **Purchase reports:** metrics over **approved** purchase records only.
- **Search / RAG / optional LLM (after facts exist):**
  1. Index document passages + Postgres full-text search
  2. Question API returning cited passages **without** an LLM
  3. Optional LLM answers grounded only in retrieved passages
  4. Later: local embeddings / hybrid retrieval comparison
- **Single shared store:** all accepted users see the same business data (not multi-tenant SaaS).
- **Synthetic data** for development and demos.

## Out of MVP

Tracked in [#40](https://github.com/felipe0328/supplylens/issues/40):

- Payments / cash events
- Stock receipt / inventory
- Sales / POS / demand forecasting
- OCR for scanned or image-only PDFs
- Multi-business SaaS admin and workspace isolation
- OAuth / email invites / magic links
- Auto-approve AI suggestions into confirmed data
- Unrestricted agents or arbitrary SQL over production data

## Later (post-core / learning)

- Product catalog matching beyond the minimal confirm path
- Generalized, versioned calculation policies (beyond thin cost+margin)
- Embeddings + hybrid retrieval evaluation
- Frontend product UI beyond the Vite starter
- Hardening for real-data readiness (backups, ops README, safer demo)
- Optional private acceptance of real retailer data **only after** auth and privacy guardrails are solid

## Non-negotiable principles

1. Core path works with **no LLM**.
2. Money, quantities, validation, provenance, and policy math stay **deterministic and auditable**.
3. AI never silently becomes confirmed business data.
