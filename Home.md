# SupplyLens

SupplyLens turns supplier purchase PDFs into reviewable, traceable purchase and product data—and suggested sell prices—for a small retailer. The core workflow must work **without an LLM**; search, RAG, and optional LLM answers are intentional later learning milestones.

This wiki is the living **scope and planning** source of truth for the MVP. Detailed product and technical specs still live in the repository docs.

## Wiki pages

| Page | Purpose |
| --- | --- |
| [[MVP Scope]] | In MVP / Out of MVP / Later |
| [[MVP Plan]] | Phases M1–M7, goals, and success criteria |
| [[Auth design]] | Gated registration, roles, JWT + opaque refresh |
| [[Decisions log]] | Short ADRs for locked product choices |

## Repository docs

- [MVP Definition](https://github.com/felipe0328/supplylens/blob/main/docs/SupplyLens-MVP-Definition-v0.1.md)
- [Architecture](https://github.com/felipe0328/supplylens/blob/main/docs/SupplyLens-Architecture-v0.1.md)
- [Document upload & storage architecture](https://github.com/felipe0328/supplylens/blob/main/docs/document-upload-storage-architecture.md)

## Project & milestones

- [Project board](https://github.com/users/felipe0328/projects/4) — tasks only (epics stay as GitHub parent issues)
- [Milestones](https://github.com/felipe0328/supplylens/milestones) — M1 Auth through M7 Hardening
- Temporary tracking issue: [#41](https://github.com/felipe0328/supplylens/issues/41) (superseded by this wiki once reviewed)

## Guardrails

- Keep real supplier data, credentials, customer information, and private pricing formulas **out** of the wiki and public repo.
- Use synthetic fixtures for development and portfolio demos.
- Optional AI output is always a suggestion; confirmed purchase facts and deterministic calculations remain the source of truth.
