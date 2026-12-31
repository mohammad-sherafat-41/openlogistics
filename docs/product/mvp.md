# OpenLogistics MVP Boundary and Pilot Plan

**Status:** Proposed scope — Product Owner approval required  
**Version:** 0.1  
**Last reviewed:** 2026-12-31  
**Related:** P0 Epic #1; Issues #15, #16, #17  
**Decision rule:** This document defines a bounded proposal for validation. It does not authorize commercial operation, payment processing, customs filing or launch in any country.

## 1. Product outcome

Prove that a shipper/trader can publish a qualified freight request, receive a valid offer from a verified logistics provider, award that offer, and follow the resulting booking/shipment through a small set of manually evidenced milestones.

The MVP is successful when a controlled pilot can complete the RFQ-to-booking workflow and provide reliable shipment status without requiring the platform to become a carrier, customs broker, bank, insurer or autonomous decision-maker.

## 2. Pilot corridor and mode decision

### Recommended first pilot candidate

**Candidate A — Saudi Arabia (Riyadh) ↔ United Arab Emirates (Dubai), road freight.**

Rationale:
- It provides a bounded cross-border road-freight workflow inside the GCC framework.
- It limits the first product slice to one transport mode and a small set of operational actors.
- It avoids making Iran-linked payment, counterparty or shipping activity a prerequisite for the first technical pilot.
- It still requires country-specific customs, tax, provider licensing, insurance, data and border-process validation; GCC membership does not remove these obligations.

**Status:** Recommended candidate only. There is no confirmed customer demand, contracted carrier, customs-broker approval or legal go-live clearance in the repository evidence. The Product Owner must approve the candidate and the Commercial/Operations owners must validate real participants before it becomes a committed pilot.

### Deferred candidate corridors

| Candidate | Mode | Why deferred | Re-entry condition |
|---|---|---|---|
| Iran ↔ Iraq | Road | Sanctions, banking, counterparty, customs, border and provider checks create material legal/operational gates | Written transaction-specific legal review, provider/bank acceptance, route and carrier approval, customs/broker validation |
| Iraq ↔ UAE | Road / multimodal | Additional border/transshipment, customs and provider coordination; no committed lane evidence | Named shipper, broker and carrier; route economics; customs and insurance validation |
| Kazakhstan ↔ Uzbekistan | Road / rail | Country-specific customs/data obligations and route-level eTIR readiness must be verified | Current customs/guarantee-chain confirmation, named providers and customer demand |

Do not publish any deferred corridor as available in the product. They remain discovery candidates only.

## 3. MVP personas

| Priority | Persona | MVP responsibility | Owner |
|---|---|---|---|
| P0 | Shipper / authorized trader | Create RFQ, compare offers, award and track own booking | Product / Buyer Experience |
| P0 | Verified freight forwarder / provider | Maintain capability profile, receive eligible RFQs, quote and manage awarded work | Provider Operations |
| P0 | Marketplace operator | Review provider onboarding, moderate RFQs, handle exceptions and support | Marketplace Operations |
| P1 | Carrier / assigned transport partner | Confirm assignment and submit manual milestones/evidence | Transport Operations |
| P1 | Consignee | View explicitly shared shipment status and acknowledge delivery | Buyer Experience |
| P1 | Compliance reviewer | Place/release a documented hold after appropriate review | Compliance |
| P2 | Finance operator | Review invoice/commission preview and reconciliation metadata | Finance |

A persona is not an authorization grant. Every action must be enforced by tenant-scoped membership and explicit permissions.

## 4. Included capabilities

| ID | Capability | Priority | Rationale | Acceptance scenario | Owner |
|---|---|---|---|---|---|
| MVP-01 | Organization registration and membership | P0 | Establish accountable business actors | A user can create/join an organization and only access its tenant-scoped resources | Identity / Platform |
| MVP-02 | Manual provider onboarding and verification | P0 | Prevent unverified supply from receiving live RFQs | Operator records required evidence, reviewer, decision, reason and expiry; only approved providers are eligible | Provider Operations / Compliance |
| MVP-03 | Reference data and lane/mode capability | P0 | Make RFQs and offers comparable | User selects supported locations, road mode, currency and units from controlled reference data | Product / Data |
| MVP-04 | Service catalog and provider capability profile | P0 | Expose eligible service supply | Approved provider publishes service, lane, equipment/capacity statement and validity; no capacity guarantee is implied | Provider Operations |
| MVP-05 | RFQ draft, validation, publication and expiry | P0 | Core buyer demand workflow | Authorized shipper creates a complete road-freight RFQ; invalid/missing fields block publication with actionable errors | Buyer Experience |
| MVP-06 | Provider targeting and notifications | P0 | Route qualified demand to eligible supply | Only providers matching lane, mode, service and permissions are notified; notification is not proof of delivery | Marketplace Operations |
| MVP-07 | Versioned quotes and comparison | P0 | Enable transparent buyer choice | Provider submits price components, currency, inclusions, exclusions, validity and transit estimate; buyer compares eligible quotes | Provider / Buyer Experience |
| MVP-08 | Clarification and limited negotiation | P1 | Resolve commercial questions without building a complex chat product | Buyer requests clarification; provider submits a new quote version; history remains auditable | Product / Provider Operations |
| MVP-09 | Award and immutable booking snapshot | P0 | Create a reliable commercial commitment | Buyer accepts one valid quote; concurrent award attempts cannot create duplicate accepted offers; terms are snapshotted | Marketplace / Backend |
| MVP-10 | Basic order and shipment record | P1 | Bridge booking to execution | Confirmed booking creates/links order and shipment with parties, route, cargo and assigned provider | Operations / Backend |
| MVP-11 | Manual milestone and exception timeline | P1 | Provide minimum useful visibility | Authorized assigned party records pickup, border/customs hold, in-transit, arrival, delivery or exception with source/time/evidence | Transport Operations |
| MVP-12 | Basic document metadata and controlled attachments | P1 | Keep transaction evidence accessible | Authorized participant attaches and versions a document; access is tenant/role scoped and audited | Documents / Security |
| MVP-13 | Audit history and operational support | P0 | Preserve trust and investigate failures | Material actions, decisions and state changes are attributable, timestamped and searchable by authorized staff | Platform / Security |
| MVP-14 | Basic notification templates | P1 | Keep actors informed of required actions | Authorized recipients receive status/action notifications without confidential data leakage | Product / Operations |
| MVP-15 | Commission calculation preview | P2 | Validate monetization without operating payment rails | Platform calculates a versioned, explainable commission preview linked to booking; no collection or payout occurs | Finance / Product |

## 5. Explicit exclusions from MVP

- Direct customs declarations, customs brokerage or authority decisions.
- Custody, transfer, collection or payout of customer funds; integrated live payment rails.
- Automated FX, escrow, lending, insurance underwriting or financial guarantees.
- Full warehouse inventory, yard, dock and workforce management.
- GPS/IoT hardware integration, predictive ETA or guaranteed real-time tracking.
- AI-based provider ranking, document decisions or autonomous operational actions.
- Blockchain, tokenization or distributed-ledger infrastructure.
- Multi-region active-active deployment and country-specific production hosting.
- Every country, route, mode, cargo class or provider category.
- Automated dispute adjudication, legal advice or sanctions clearance.

These exclusions may be reconsidered only through evidence-backed scope change and a phase gate.

## 6. Pilot operating constraints

- One road-freight corridor candidate; no automatic enablement of other country pairs.
- A small, manually verified cohort: proposed target of 2–5 providers and 1–3 shippers for a controlled pilot. These are planning targets, not existing commitments.
- Human review for provider approval, compliance holds, quote award exceptions and shipment disputes.
- Manual operational milestones are acceptable; every milestone must identify actor, source, timestamp and evidence where required.
- Use test/sandbox data until legal, customs, insurance, privacy and provider gates are approved.
- No live payment, customs filing, production shipment or customer launch is authorized by this MVP document.

## 7. North-star and guardrail metrics

Metrics must be defined in analytics before the pilot. Initial formulas:

| Metric | Definition | Initial target / guardrail | Owner |
|---|---|---|---|
| Qualified RFQ coverage | Qualified published RFQs receiving at least one valid quote ÷ all qualified published RFQs | Establish baseline; investigate any sustained decline | Product |
| Time to first valid quote | Median elapsed time from RFQ publication to first valid provider quote | Baseline in pilot; segment by lane/provider | Marketplace Operations |
| Quote-to-booking conversion | RFQs awarded ÷ RFQs with at least one valid quote | Baseline; no arbitrary target before pilot evidence | Product / Commercial |
| Provider verification coverage | Active providers with current approved evidence ÷ all active providers | 100% for providers receiving pilot RFQs | Provider Operations / Compliance |
| Booking confirmation rate | Awarded bookings confirmed by required parties ÷ all awarded bookings | Baseline; every failure reason recorded | Operations |
| Milestone visibility coverage | Pilot shipments with all required manual milestones ÷ pilot shipments | 100% of required milestones recorded or explicitly marked unavailable | Transport Operations |
| On-time delivery | Shipments delivered by agreed delivery window ÷ delivered shipments with valid delivery window | Measure only after window definition and sufficient sample | Operations |
| Exception response time | Median time from exception creation to first accountable response | Baseline and severity segmentation | Operations |
| Repeat shipper rate | Pilot shippers creating another qualified RFQ within the defined observation window ÷ eligible pilot shippers | Track; set target after first cohort | Commercial |
| Safety guardrail | Confirmed unauthorized cross-tenant access or unreviewed sanctions/compliance bypass | Zero tolerance; any occurrence pauses affected workflow | Security / Compliance |

Do not publish GMV, net revenue or conversion as meaningful performance claims until sample size, definitions, and data completeness are adequate.

## 8. Phase gates and exit evidence

### P0 — Discovery and approval
Exit only when:
- Personas/journeys, market matrix, MVP boundary, architecture, domain/state model and threat/SLO baseline are reviewed.
- Pilot corridor candidate, mode, cargo scope, provider criteria and exclusions are explicitly approved by Product Owner.
- Legal, customs, privacy, payment and insurance risks have owners and evidence plans.
- P0 child issues have review evidence and the parent Epic gate is approved.

### P1 — Marketplace core
Exit only when:
- Organization membership and tenant isolation tests pass.
- Provider onboarding and verification decisions are auditable.
- Qualified RFQ → eligible provider → versioned quote → award → immutable booking snapshot works end-to-end.
- Role/authorization and negative-path tests pass.
- No production payment or customs-filing capability is implied.

### P2 — Basic execution
Exit only when:
- Booking produces an order/shipment with correct parties and assignment.
- Manual milestones and exceptions are attributable, auditable and idempotent.
- Required document access is tenant/role scoped.
- Operations can demonstrate pickup-to-delivery and delay/hold handling.

### P3 — Visibility and partner integration
Exit only when:
- Partner callbacks are authenticated, idempotent and replay-safe.
- Tracking/document workflows meet security and availability targets.
- Partner contracts, data sharing and support ownership are approved.

### P4 — Finance and trade
Exit only when:
- Country-specific tax/accounting rules are approved.
- Licensed PSP and settlement partners are contracted and tested in sandbox.
- Commission, invoice and reconciliation evidence is auditable.
- No unlicensed custody or transfer of funds occurs.

### P5 — Intelligence and trust
Exit only when:
- AI use cases have data permissions, evaluation thresholds, human-approval boundaries and monitoring.
- Blockchain is considered only for a validated multi-party use case with governance and cost evidence; otherwise it remains excluded.

### P6 — Regional/global readiness
Exit only when:
- Each country/route has legal, customs, data, payment, provider, insurance and support approval.
- Localization, residency, security, performance, restore and incident-response evidence passes.
- Product Owner approves a country-specific launch decision.

## 9. Product decisions requiring explicit approval

| Decision | Current proposal | Approval owner | Status |
|---|---|---|---|
| First pilot corridor | Riyadh ↔ Dubai, road freight | Product Owner | Pending |
| First mode | Road only | Product Owner | Pending |
| Pilot provider cohort | 2–5 manually verified providers | Provider Operations | Proposed |
| Pilot shipper cohort | 1–3 shippers | Commercial | Proposed |
| Iran-related lanes | Deferred until written legal/provider clearance | Legal / Product Owner | Gate required |
| Live payments and customs filing | Excluded from MVP | Product Owner / Legal | Proposed exclusion |
| AI and blockchain | Deferred beyond MVP | Product Owner | Proposed exclusion |

## 10. Approval record

No Product Owner approval is recorded in this version. Record approver, decision, date, exact corridor, cargo scope, mode and any conditions before treating this boundary as frozen.
