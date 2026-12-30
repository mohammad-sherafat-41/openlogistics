# Dependency Graph and Execution Order

## Global gates
- P0 discovery and architecture (#1) must establish the MVP, data model, security boundaries and phase gates before domain implementation.
- Platform foundations (#11) run in parallel with P0; API bootstrap (#21), CI (#66), local environment (#67), database conventions (#68), observability (#69) are prerequisites for feature work.
- Authentication/tenant controls (#22-#25) are release blockers before exposing any tenant-owned module.
- Reference data (#27) and provider onboarding (#28-#30) precede service catalog and RFQ publication.
- Marketplace flow is the first vertical product slice: catalog (#31) -> RFQ (#35) -> provider targeting (#36) -> quote (#37) -> negotiation/award (#38) -> matching (#40) -> booking (#41) -> commission (#42).
- Note: #32-#34 are duplicate issues created during initial batching; they are marked duplicate and should not be implemented.
- Orders/shipments begin after booking: order (#44) -> shipment (#45) -> legs/planning (#46) -> lifecycle/exceptions (#47) -> operations UI (#48).
- Tracking depends on shipment IDs and canonical lifecycle: tracking events (#49) -> GPS (#50) and ETA/geofence (#51); documents (#52) and partner webhooks (#53) can proceed alongside; tracking UI (#54) consumes these APIs.
- Finance depends on booking snapshots and Money primitives: Money (#55) -> invoices (#56), PSP/settlement (#57), reconciliation/ledger (#58); trade data (#59) depends on reference data and document access.
- Cross-cutting workflows: contracts (#60) depend on parties/booking; notifications (#61) consume domain/outbox events; support/claims (#62) depend on shipment and document evidence.
- Frontend shell (#63) is prerequisite for portal journeys (#26, #30, #39, #43, #48, #54, #64, #65).
- AI (#72-#75) depends on stable domain APIs, governed data access, documents (#52) and observability (#69).
- Blockchain (#76-#78) is gated by a validated multi-party use case and consortium participation; it is not an MVP dependency.
- Globalization (#79-#81) follows validated regional product flows and security/compliance review.

## Phase execution sequence

### P0 — Foundation
1. #15 personas/journeys, #16 market matrix, #17 MVP boundaries.
2. #18 ADR/C4 diagrams, #19 domain/state machines, #20 threat model/SLO.
3. #66 repository governance, #67 local environment, #68 database, #21 API bootstrap.
4. #69 observability baseline, #82 dependency/risk/phase-gate pack.

### P1 — Marketplace MVP
1. #22 identity -> #23 tenant isolation -> #24 organization/membership -> #25 authorization.
2. #27 reference data -> #28 provider profile -> #29 verification -> #30 onboarding UI.
3. #31 service catalog -> #35 RFQ -> #36 targeting -> #37 quote -> #38 negotiation/award.
4. #40 matching -> #41 booking -> #42 commission -> #43 booking/commission UI.
5. #63 frontend shell -> #26 identity/org UI -> #39 RFQ/quote UI -> #64 role-based workspace.
6. #70 staging deployment and #71 backup/security gates before pilot.

### P2 — Execution
1. #44 order -> #45 shipment -> #46 legs/planning -> #47 lifecycle/exceptions.
2. #60 contracts, #61 notifications and #62 claims/support integrate as applicable.
3. #48 operations control tower and #65 map component.

### P3 — Visibility
1. #49 canonical tracking -> #50 GPS/IoT -> #51 ETA/geofence.
2. #52 documents and #53 partner webhook integration.
3. #54 tracking/document UI; #69 observability and #71 resilience are required.

### P4 — Finance and trade
1. #55 Money/pricing -> #56 billing -> #57 PSP/settlement -> #58 reconciliation.
2. #59 customs/trade workflows after market-specific compliance review.

### P5 — Intelligence and trust
1. #72 AI governance/gateway -> #73 document extraction -> #74 bounded agents -> #75 prediction evaluation.
2. #76 blockchain use-case/governance -> #77 gateway contract -> #78 Fabric POC only after explicit go decision.

### P6 — Global readiness
1. #79 country configuration -> #80 residency/multi-region design -> #81 load/resilience/global readiness.
2. Production launch in each country requires local legal, operational, provider and support readiness approval.

## Critical path
P0 scope/domain/security -> identity/tenant/authorization -> provider verification/reference data -> RFQ/quote/award -> booking/commission -> order/shipment -> tracking/documents -> operational acceptance and regional pilot.

## Parallel work
CI/local developer experience, frontend shell, reference data, UX discovery and vendor integration contracts can proceed in parallel when interfaces are agreed. Do not parallelize dependent implementation by guessing unpublished schemas.
