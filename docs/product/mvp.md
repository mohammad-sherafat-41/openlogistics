# OpenLogistics MVP Boundary and Phase Gates

**Status:** Proposed product baseline — requires explicit product-owner approval  
**Related:** #17, parent epic #1, market matrix and compliance register  
**Decision date:** 2026-12-31  
**Release principle:** prove one controlled, auditable B2B logistics transaction before expanding geography, automation or ecosystem scope.

## 1. Product outcome

The MVP must prove that a qualified business buyer can request a logistics service, receive and compare eligible provider quotations, award one quote, confirm a booking, and follow the resulting shipment through delivery or a recorded exception.

The MVP is a transaction workflow, not a global logistics operating system. It does not claim that every country, carrier, customs authority, payment rail or transport mode is integrated.

## 2. Pilot-market and lane hypothesis

The market matrix covers Iran, Iraq, the six GCC member states and five Central Asian states for discovery only. No country, lane, provider, payment rail or customs integration is approved for production.

### Candidate corridors for validation

| Candidate | Modes to validate | Why it is a candidate | Evidence required before selection |
|---|---|---|---|
| Iraq ↔ UAE | Road and sea, including multimodal handoff | Regional trade and port/land transport make it a useful cross-border workflow candidate | Named shipper and consignee; broker-confirmed document list; verified forwarder/carrier capacity; route and border/port process; written legal, customs and data review |
| UAE ↔ Saudi Arabia | Road | A bounded GCC land corridor can validate provider matching, road milestones and cross-border handoff | Named demand; licensed/eligible providers; current customs and tax requirements; route permissions; privacy and contracting review |
| Iran ↔ Iraq | Road; sea only if commercially evidenced | Relevant to regional trade discovery but carries heightened sanctions, banking, counterparty and technology/service risk | Transaction-specific sanctions/export-control advice; named counterparties and beneficial owners; carrier/insurer/bank acceptance; customs and route evidence; data/technology transfer approval |

**Selection rule:** do not activate a lane because it appears commercially attractive or because a country is listed in the market matrix. Product and Commercial must validate actual demand; Legal/Compliance, Customs Operations, Privacy/Security and Operations must provide written evidence for the exact route, cargo class, service and contracting model. Select one initial lane for the first controlled pilot. A second lane is optional only after the first lane meets its exit criteria.

The initial transport-mode hypothesis is **road first**, with **sea as a conditional second mode** where the selected lane and named providers support it. Air and rail are out of MVP unless customer evidence demonstrates they are essential to the first pilot and the phase scope is formally revised. Multimodal support in the domain model must not be interpreted as a promise to operate every combination.

## 3. MVP personas

### Primary actors
- **Buyer (shipper or authorized trader):** creates RFQs, reviews quotations, awards one offer and monitors its booking/shipment.
- **Verified logistics provider:** initially a freight forwarder and/or carrier with approved organization profile, service mode and lane capability; reviews targeted RFQs and submits versioned quotations.
- **Marketplace operator:** reviews provider evidence, manages publication exceptions and supports transaction workflow without silently changing commercial terms.

### Supporting actors
- **Consignee:** receives explicitly shared shipment visibility and can acknowledge delivery where the workflow requires it.
- **Customs broker:** participates in assigned document/clearance coordination, without the platform claiming authority to file or clear goods.
- **Finance/compliance reviewer:** performs controlled review of commercial records and risk flags; no fund custody or autonomous compliance decisions.

A user can hold multiple business roles only through explicit organization membership and permission. A persona is not an authorization grant.

## 4. Included capabilities

| Priority | Capability | MVP acceptance scenario | Owner role |
|---|---|---|---|
| P0 | Product, market and legal baseline | Product boundary, candidate lane evidence and phase gates reviewed | Product Owner |
| P0 | Architecture and domain contracts | Context, module boundaries, aggregates, state transitions and trust boundaries documented | Technical Lead |
| P0 | Security and data governance | Threats, data classes, retention, tenant boundaries and SLO proposal reviewed | Security / Privacy |
| P1 | Identity and organization | User signs in and acts within an active organization membership | Identity / Platform |
| P1 | Tenant authorization and audit | Cross-tenant reads/writes are denied; sensitive actions are audited | Security / Platform |
| P1 | Provider onboarding and verification | Unapproved provider cannot receive/submit a quote; approval decision is traceable | Provider Operations |
| P1 | Reference data | Country, location, currency, unit, mode and service values are normalized and versioned | Domain / Data |
| P1 | Service catalog | Approved provider publishes service, lane, mode and capability constraints | Marketplace |
| P1 | RFQ | Buyer drafts, validates, submits and publishes a complete service request | Marketplace |
| P1 | Provider targeting | Only eligible providers receive the minimum RFQ information needed to decide whether to quote | Marketplace |
| P1 | Quotation | Provider submits versioned price, currency, inclusions, exclusions, validity and transit estimate | Marketplace |
| P1 | Clarification and award | Buyer compares offers, requests clarification and accepts one valid quote | Marketplace |
| P1 | Booking snapshot | Accepted quote terms are immutable and booking creation is idempotent | Booking |
| P1 | Basic shipment visibility | Authorized parties see planned/recorded milestones and exception status | Operations |
| P1 | Notifications | Participants receive permission-safe in-app/email notifications for material workflow events | Platform |
| P1 | Admin/support controls | Operators review providers and help resolve workflow exceptions with audit trail | Operations |
| P1 | Commission preview | Platform can calculate and explain a proposed fee; no settlement custody | Finance |
| P1 | Operational and security evidence | Relevant tests, logs, metrics, backup and recovery evidence support controlled pilot | Platform / SRE |

## 5. Explicit exclusions

The following are not MVP commitments:

- Public self-service launch across all countries or unrestricted provider access.
- Every road, sea, air and rail route, live carrier capacity feed or universal multimodal optimization.
- Direct customs filing, automated customs clearance, tariff/legal classification decisions or government API integrations without approved access.
- Payment custody, wallet, escrow, money transmission, payout execution, FX dealing or any regulated financial service without a separately approved licensed model.
- Automated sanctions clearance, legal advice, autonomous claim adjudication or compliance overrides.
- Full warehouse inventory/WMS, fleet telematics, IoT hardware management or guaranteed real-time GPS.
- Predictive ETA, autonomous agent actions or AI-based provider ranking in production.
- Blockchain, tokenization, smart contracts or distributed-ledger infrastructure.
- Global data residency automation, multi-region active-active deployment or country-specific production certification.
- Unbounded public APIs, EDI catalogue or bespoke integrations for every partner.

Manual, documented operations may support the controlled pilot where lawful and auditable. Manual processing must not bypass required legal, security or provider approvals.

## 6. Commercial and operating constraints

1. OpenLogistics is a marketplace/workflow facilitator unless the approved contract explicitly establishes another role.
2. Providers remain responsible for their licensed services, capacity and operational evidence.
3. Booking records preserve the accepted commercial snapshot; subsequent changes are explicit amendments or compensating records.
4. Financial values use decimal amounts with explicit currency and documented rounding. No floating-point money.
5. The platform records payment instructions/status only until Legal and Finance approve a licensed provider and permitted flow.
6. Country, route, cargo and provider capabilities use explicit states such as unknown, under_review, approved, restricted and blocked.
7. No transaction proceeds through a blocked control. A human override requires a permitted policy, authorized reviewer, rationale and audit record.
8. Data access is tenant-scoped and least-privilege; notifications disclose only authorized information.

## 7. North-star and guardrail metrics

### North-star
**Qualified RFQ-to-valid-quote rate:** percentage of eligible, published RFQs receiving at least one valid provider quote before expiry.

Definition: numerator = eligible published RFQs with one or more valid submitted quotes; denominator = all eligible published RFQs that reached expiry or were otherwise closed under the measurement policy. Exclude test/demo records and report no-match, buyer cancellation and provider withdrawal separately.

### Supporting metrics
- Time from publication to first valid quote (median and p90).
- Quote-to-booking conversion.
- Booking confirmation rate and duplicate-booking prevention rate.
- Percentage of bookings with verified provider and complete immutable commercial snapshot.
- Shipment milestone coverage and freshness.
- On-time delivery rate, once planned/actual timestamp semantics are agreed.
- Exception rate, time to first response and time to resolution.
- Provider verification lead time and verified active-provider rate.
- Repeat buyer rate and support/dispute rate.

### Guardrails
- Cross-tenant authorization failures and confirmed data leakage: zero tolerated.
- Unapproved provider quote/booking: zero tolerated.
- Accepted quote snapshot mutation: zero tolerated.
- Unreviewed high-severity legal/security risk on an active lane: zero tolerated.
- Duplicate processing of an idempotent booking/financial command: zero tolerated.
- Report denominators, missing data and freshness; do not hide low sample sizes.

Numeric targets are intentionally not invented. Product Owner and pilot operators must set targets after baseline and customer validation.

## 8. Phase exit gates

Calendar time or completion of a code task alone does not advance a phase. Every gate requires evidence and explicit Product Owner approval.

| Phase | Exit evidence required | Approval roles |
|---|---|---|
| P0 — Discovery and foundations | Personas/journeys reviewed; one pilot lane hypothesis selected or documented as blocked; MVP scope approved; ADR/C4/domain/state models complete; threat model and data classification reviewed; no unresolved critical P0 legal/security blocker; backlog and dependencies consistent | Product Owner, Technical Lead, Legal/Compliance, Security/Privacy, Operations |
| P1 — Marketplace MVP | Tenant isolation and authorization tests pass; provider verification enforced; complete RFQ-to-quote-to-award-to-booking scenario passes; quote snapshot immutable; idempotency and audit proven; operational pilot users accept workflow | Product Owner, Security, Marketplace/Operations, Technical Lead |
| P2 — Booking and operations | Booking-to-order/shipment flow proven; multi-leg model and valid transitions tested; assigned-party milestones and exception handling audited; operations can manage failed/delayed shipments | Product Owner, Operations, Technical Lead |
| P3 — Visibility and integrations | Tracking provenance and freshness visible; duplicate/replayed callbacks safe; document access and retention enforced; partner outage/retry/DLQ recovery demonstrated | Product Owner, Integration Owner, Security, Operations |
| P4 — Finance and trade | Decimal money and reproducible ledger; invoice/adjustment audit; licensed PSP sandbox and settlement controls; country-specific customs/trade/legal review approved | Product Owner, Finance, Legal/Compliance, Security |
| P5 — Intelligence and trust | Stable APIs/data permissions; AI evaluation and human approval; measurable benefit over baseline; model/vendor risks accepted. Blockchain requires a separate validated multi-party use case and consortium decision | Product Owner, AI Governance, Security, Legal |
| P6 — Regional and global scale | Country-by-country legal/provider/support approval; data residency/transfer and recovery tests; load/resilience evidence; localization and operational readiness sign-off | Executive/Product Owner, Legal, Security, SRE, Regional Operations |

## 9. P0/P1 release blockers

The following must remain visible as blockers until evidence is attached:
- Contracting entity and legal role for the platform and each participant.
- Exact pilot lane, cargo class, named counterparties and route permissions.
- Applicable sanctions/export-control assessment, especially for Iran-linked transactions.
- Customs broker authorization, required documents and government-system access.
- Licensed payment provider and lawful settlement path if any payment feature is proposed.
- Country data storage and cross-border transfer assessment.
- Provider identity, license, insurance and service capability evidence.
- Incident, claims, support coverage and dispute terms for the pilot.

## 10. Decision log and open approvals

| Decision | Current proposal | Status | Required approver |
|---|---|---|---|
| MVP transaction | RFQ → versioned quote → single award → booking snapshot → basic shipment visibility | Proposed | Product Owner |
| Initial market scope | Iraq, GCC and Iran discovery; Central Asia corridor discovery | Discovery only | Product Owner / Legal |
| First pilot lane | Candidate list in §2; select exactly one after evidence review | Open | Product + Commercial + Legal + Operations |
| Initial mode | Road first; sea conditional; air/rail deferred absent evidence | Proposed | Product Owner / Operations |
| Provider access | Controlled, verified providers only | Proposed | Provider Operations / Compliance |
| Payments | No custody or execution; commission preview only | Proposed | Legal / Finance |
| AI and blockchain | Excluded from MVP | Proposed | Product Owner |
| Public launch | Not authorized by this document | Not approved | Executive / Legal / Operations |

**Approval record:** no product-owner sign-off is asserted by this document. Record approver, decision, scope, date, evidence links and expiry in the project decision log before treating the MVP boundary as frozen.
