# Acceptance Criteria and Definition of Done

## Universal Definition of Done
- Scope and behavior documented.
- Acceptance criteria demonstrably met.
- Unit and integration tests added.
- Authorization and tenant-isolation tests added.
- API/OpenAPI and event schemas updated.
- Database migration and rollback strategy supplied.
- Logs, metrics and traces added for critical paths.
- Errors are safe and actionable.
- Security/dependency checks pass.
- No secrets or sensitive payloads in logs.
- Accessibility and localization checked where UI changes.
- Documentation and runbooks updated.
- CI green and reviewed pull request merged only after approval.

## P0 acceptance
Approved personas, journey maps, glossary, context/container diagrams, domain boundaries, threat model, data classification, architecture decisions, MVP scope, release plan, measurable SLO proposal and prioritized backlog.

## P1 acceptance
A shipper organization can onboard, a provider can be verified, a buyer can publish an RFQ, eligible providers can submit versioned quotes, buyer can compare and accept one quote, booking is created with immutable terms snapshot, commission is calculated and all actions are tenant-isolated and audited.

## P2 acceptance
Accepted booking becomes an order and shipment; shipment legs/providers can be assigned; lifecycle transitions are validated; operational milestones and exceptions are recorded; authorized parties see correct status.

## P3 acceptance
Tracking events can arrive from manual and partner adapters; duplicate callbacks are idempotent; documents are securely uploaded/versioned/access-controlled; notifications are delivered/retried; partner webhooks are signed.

## P4 acceptance
Invoices and commission calculations reconcile to source bookings; multi-currency values preserve currency and precision; payment actions use sandbox/authorized PSP adapters; reconciliation and adjustment trails are auditable; trade data and broker workflows are permissioned.

## P5 acceptance
AI capabilities meet agreed evaluation thresholds and human-approval rules. Blockchain POC passes governance, privacy, security, failure and cost criteria; otherwise a signed off-chain proof design is accepted instead.

## P6 acceptance
Regional configuration, localization, operational dashboards, load tests, restore drills, security assessment, support runbooks and partner onboarding process are complete.
