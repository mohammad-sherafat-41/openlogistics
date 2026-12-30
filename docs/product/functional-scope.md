# Functional Scope and Module Boundaries

## Foundation
1. Identity & Access: authentication, sessions, MFA hooks, roles, permissions.
2. Tenant & Organization: companies, branches, memberships, invitations, tenant settings.
3. Provider Onboarding: provider profile, service capabilities, lanes, documents, verification review.
4. Reference Data: countries, ports, airports, currencies, units, modes, Incoterms, cargo categories.

## Marketplace
5. Service Catalog: service offers, lanes, schedules, capacity declarations.
6. RFQ: draft, validation, publication, targeting, expiry and cancellation.
7. Quotation: versioned quotes, price components, exclusions, validity and negotiation.
8. Matching: provider eligibility and ranking with explainable rules.
9. Booking: quote acceptance, booking confirmation and commercial snapshot.
10. Commission: configurable rules and auditable calculations.

## Execution
11. Order: order lifecycle and commercial references.
12. Shipment: shipment, legs, parties, cargo and handling units.
13. Transport Planning: route, mode, milestones, assignments.
14. Tracking: events, GPS/IoT adapters, ETA and proof of delivery.
15. Documents: secure object storage, metadata, versions, access and retention.
16. Exceptions & Claims: delays, damage, missing cargo, disputes and resolution.
17. Warehouse: locations, inventory, handling and appointments (later phase).

## Business services
18. Contracts: templates, terms, signature integration.
19. Billing: invoices, credit/debit notes, receivables/payables.
20. Payments & Settlement: PSP adapters, reconciliation, payout instruction (regulated provider only).
21. Customs & Trade: trade data, HS code, Incoterms and broker workflow.
22. Notifications: email/SMS/push/in-app preferences and templates.
23. Support: tickets, communications and escalation.
24. Analytics: operational metrics, financial reporting and data export.

## Platform capabilities
25. Partner Integration: API keys/OAuth clients, webhooks, EDI adapters.
26. Audit: append-only business audit records.
27. AI: bounded tools, evaluation, human approval and model observability.
28. Blockchain: optional permissioned proof registry and gateway.
29. Admin: feature flags, configuration, moderation and operational controls.

Each module issue must define domain ownership, files, public interfaces, migrations, events, authorization, observability, tests, docs and rollout/rollback.
