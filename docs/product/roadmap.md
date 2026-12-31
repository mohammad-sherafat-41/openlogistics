# Product Roadmap

**Status:** Proposed phase plan; phase advancement requires evidence and Product Owner approval.

## P0 — Discovery and product approval

**Outcome:** approved, bounded MVP and implementation-ready foundations.

- Personas and end-to-end journeys (#15).
- Initial market and regulatory capability matrix (#16).
- MVP boundary, pilot corridor/mode, priorities, metrics and phase gates (#17).
- Architecture decisions/C4 (#18), domain invariants/state machines (#19), threat model/data classification/SLO (#20).
- Platform foundations and engineering gates (#21, #66-#69).
- Dependency/risk/phase-gate pack (#82), after its documented prerequisites are complete.

**Exit gate:** Product Owner approves the pilot corridor, mode, cargo scope, personas, included/excluded capabilities and success measures. Legal, customs, data, payment and insurance blockers have owners and evidence plans. P0 documentation and architecture reviews are recorded.

## P1 — Marketplace Core

**Outcome:** a controlled buyer-to-provider marketplace transaction.

- Identity, tenant isolation, organizations and authorization (#22-#25).
- Reference data and provider profile/verification (#27-#29).
- Service catalog, RFQ, targeting, quotes, negotiation and award (#31, #35-#38).
- Matching, booking and commission preview (#40-#42).
- Frontend shell and buyer/provider workspaces (#63, #26, #39, #43, #64).

**Exit gate:** tenant/role isolation tests pass; verified providers can receive eligible RFQs; buyers can compare valid quotes and award one; booking terms are immutable and auditable; no unresolved P0 security blocker.

## P2 — Booking and Operations

**Outcome:** confirmed bookings can be executed and exceptions handled.

- Orders, shipments, legs, planning and lifecycle/exceptions (#44-#47).
- Contracts, notifications, support/claims as approved (#60-#62).
- Operations control tower and map component (#48, #65).

**Exit gate:** demonstrate pickup-to-delivery for the approved pilot; milestones, assignments, exceptions and evidence are auditable; operations ownership and runbooks are approved.

## P3 — Visibility and Integrations

**Outcome:** trusted shipment visibility and partner connectivity.

- Canonical tracking, GPS/IoT and ETA/geofence (#49-#51).
- Documents and partner webhooks (#52-#53).
- Tracking/document UI (#54); observability and resilience gates remain required (#69, #71).

**Exit gate:** partner integrations are authenticated, idempotent and monitored; data-sharing and support contracts are approved.

## P4 — Finance and Trade

**Outcome:** auditable commercial records and authorized payment/trade workflows.

- Money/pricing, invoices, PSP/settlement adapters and reconciliation (#55-#58).
- Customs/trade metadata and broker workflow (#59).

**Exit gate:** country-specific tax/legal approvals, licensed provider contracts, sandbox evidence, ledger/reconciliation controls and financial audit trail are complete. No unlicensed fund custody or transfer.

## P5 — Intelligence and Trust

**Outcome:** bounded, evaluated automation only where it creates measurable value.

- AI governance/gateway, document extraction, bounded agents and prediction evaluation (#72-#75).
- Blockchain use-case/governance, gateway contract and optional Fabric POC (#76-#78).

**Exit gate:** AI has data permissions, evaluation thresholds, human approval and monitoring. Blockchain requires a validated multi-party use case and explicit go decision.

## P6 — Regional and Global Readiness

**Outcome:** country-by-country operationally supported expansion.

- Country configuration (#79).
- Data residency and multi-region design (#80).
- Load, resilience and global readiness (#81).

**Exit gate:** legal, customs, tax, privacy, payment, provider, insurance, support, security and operational approval for each country/route. No blanket global launch.

## Delivery rules

- Do not advance by calendar alone; require evidence and Product Owner approval.
- Keep a modular monolith until independent scaling/ownership justifies extraction.
- Keep country/route capabilities disabled until their compliance register gates are closed.
- AI and blockchain are not MVP dependencies.
- Production deployment and live integrations require separate approved operational issues.
