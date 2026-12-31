# Product Roadmap

## P0 — Discovery and foundations
Product discovery, stakeholder interviews, lane/market research, legal/compliance assumptions, domain model, architecture decisions, UX prototypes, threat model, engineering standards and backlog baseline.

**Exit gate:** approved MVP boundary and pilot-lane decision; reviewed architecture/domain/security baseline; no unresolved critical legal or security blocker; dependency and risk pack accepted by product and technical owners.

## P1 — Marketplace Core
Authentication, tenant/org onboarding, provider profiles and verification, reference data, service catalog, RFQ, quotation, comparison, award/booking, commission preview, admin and notifications.

**Exit gate:** tenant isolation and authorization proven; verified-provider restriction enforced; complete RFQ-to-booking scenario and immutable quote snapshot tested; audit and idempotency evidence accepted by product, security and operations.

## P2 — Booking and Operations
Orders, shipment model, transport legs, provider assignment, milestones, exception handling, contracts and operations control view.

**Exit gate:** booking-to-shipment and multi-leg operations proven; authorized milestones and exception workflows auditable; operational users accept recovery and escalation paths.

## P3 — Visibility and Integrations
Tracking timeline, GPS/partner adapters, webhooks, documents, proof of delivery, notification channels and partner API onboarding.

**Exit gate:** event provenance/freshness, webhook authentication/idempotency, document authorization/retention and partner outage recovery demonstrated.

## P4 — Finance and Trade
Invoices, multi-currency pricing, commission ledger, PSP adapter/sandbox, settlement instructions, reconciliation, customs/trade metadata and broker integration.

**Exit gate:** decimal money and auditable adjustments; licensed PSP and settlement model approved; country-specific trade/customs controls reviewed and accepted.

## P5 — Intelligence and Trust
AI-assisted document extraction, provider matching, ETA prediction and bounded operations assistant. Blockchain POC only for validated multi-party evidence use cases.

**Exit gate:** measurable benefit, governed data access, evaluation results and human approval controls. Blockchain requires a separate validated use case, consortium participation and explicit go decision.

## P6 — Regional and Global Scale
Localization, country configuration, regional deployments/data residency, partner ecosystem, performance, resilience, compliance automation and operational maturity.

**Exit gate:** country-by-country legal, provider, data, support and operational readiness; load, resilience, recovery and localization evidence; explicit launch approval.

## Cross-phase scope rules

- The initial pilot is limited to one approved lane and the modes/providers validated for it; see docs/product/mvp.md.
- Market inclusion in discovery documents is not production authorization.
- No payment custody, customs filing, legal/compliance decision automation, AI autonomy or blockchain is implied by the roadmap.
- Phase advancement requires evidence and Product Owner approval, not calendar completion.
- A phase may remain blocked while legal, security, provider or operational evidence is outstanding.
