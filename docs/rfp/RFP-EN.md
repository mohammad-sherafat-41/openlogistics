# OpenLogistics — Request for Proposal
**Document:** OL-RFP-001 | **Version:** 1.0 | **Date:** 2026-12-30  
**Product:** Global Logistics Marketplace | **Delivery:** Phased

## 1. Overview
OpenLogistics is a multi-sided digital marketplace connecting shippers, traders, manufacturers, freight forwarders, carriers, warehouses, customs brokers and regional logistics partners. It enables discovery, quotation, comparison, booking, contracting, shipment execution, tracking and settlement workflows. It is inspired by modern TMS and logistics marketplace capabilities such as oTMS, while remaining an independent globally extensible product.

## 2. Objectives
- Connect cargo demand with verified logistics capacity.
- Enable RFQ, quotations, bidding, comparison, negotiation and booking.
- Manage orders, shipments, multimodal transport and operational events.
- Provide visibility, ETA, documents and proof of delivery.
- Support commission, invoicing and settlement workflows through authorized providers.
- Improve trust, auditability and automation through data, AI and selective blockchain.

## 3. Geographic Strategy
Build global-ready foundations from day one. Initial commercial markets: Iran, Iraq, GCC and Central Asia. Subsequent expansion: Turkey, Caucasus, Russia/Eurasia, followed by Europe, Africa, the Americas and East/Southeast Asia. Countries, languages, currencies, time zones, units, regulations and payment methods must be configurable.

## 4. Marketplace Participants
Shippers, consignees, traders, manufacturers, freight forwarders, carriers, trucking companies, shipping lines, airlines, rail operators, warehouses, customs brokers, insurance providers, logistics agents, marketplace operators and support/compliance staff.

## 5. Functional Scope
1. Identity, organizations, branches, roles and permissions.
2. Provider onboarding, verification and compliance documents.
3. Service catalog, RFQ, bidding, negotiation and booking.
4. Pricing rules, surcharges and marketplace commissions.
5. Orders, contracts, shipments, transport plans and execution.
6. Road, sea, air, rail and multimodal freight; FTL/LTL and FCL/LCL.
7. GPS/IoT tracking, checkpoints, events, ETA and proof of delivery.
8. Secure document management, versioning, signatures and hashes.
9. Invoicing, receivables, authorized payment integrations, settlement and reconciliation.
10. Customs, HS codes, Incoterms, trade documents and broker integrations.
11. Warehouse, inventory, inbound/outbound, cross-docking and dock scheduling.
12. Notifications, support, claims, disputes and resolution.
13. Dashboards, reporting, analytics and partner APIs/EDI.
14. AI-assisted document extraction, carrier matching, ETA/pricing prediction and operations assistant.
15. Permissioned blockchain for selected multi-party proofs, not as a database for all business data.

## 6. Architecture
API-first, domain-oriented, multi-tenant, event-driven, cloud-native, observable and secure-by-design. Start with a modular monolith with strict domain boundaries; extract independently deployable services only where independent scaling, ownership or release cadence justifies the cost.

Reference stack: TypeScript/NestJS, React/Next.js, PostgreSQL/PostGIS, Redis, S3-compatible object storage, OpenSearch where justified, Kafka/Redpanda at proven scale, REST/OpenAPI and internal gRPC where useful, Docker, Kubernetes when operationally justified, Terraform/OpenTofu, OpenTelemetry/Prometheus/Grafana. Go/Python for specialized workloads. Hyperledger Fabric is subject to consortium governance and a successful proof of concept.

## 7. Distributed Systems and Integrations
Design for multi-region readiness, data residency, asynchronous retries, idempotency, transactional outbox, saga workflows, circuit breakers, versioned APIs/events, partner adapters for GPS/IoT/ERP/EDI/customs/payment and temporary connectivity loss.

## 8. Security and Compliance
OIDC/OAuth2, MFA, RBAC/ABAC, tenant isolation, encryption in transit/at rest, secrets management, audit trails, rate limiting, secure file handling, backups, disaster recovery, SAST/DAST/dependency scanning, penetration testing and jurisdiction-specific privacy, trade and sanctions reviews. The platform does not replace licensed banking, insurance or customs authorities.

## 9. Initial Non-functional Targets
Validate during discovery: 99.9% availability for critical services; ordinary read API P95 under 500ms; capacity targets determined through workload modeling and load tests; RPO/RTO set by data criticality and business impact. Figures such as 100,000 daily orders and 1,000 events/second are planning hypotheses, not unconditional delivery guarantees.

## 10. Phased Delivery
P0 Discovery, requirements, domain model, UX, architecture and risks. P1 marketplace core and onboarding. P2 booking, orders and transport operations. P3 tracking, documents and partner integrations. P4 finance, commissions and trade. P5 selected AI and blockchain capabilities. P6 regional/global expansion, hardening and optimization. Detailed schedules must be dependency- and capacity-based.

## 11. Acceptance
Each phase requires a Definition of Done, automated tests, appropriate security/performance tests, documentation, demonstration and written acceptance. End-to-end coverage must span organization onboarding, RFQ, quotations, provider selection, booking, order, tracking, delivery and commission calculation. Tenant isolation, authorization, idempotency and auditability are release blockers.

## 12. Deliverables
Source code, architecture/domain/API documentation, database migrations, automated tests and QA reports, IaC, CI/CD, runbooks, threat model, user/admin guides, deployment guide, training and knowledge transfer. Repositories and infrastructure accounts remain under client control.

## 13. Contract
Master Services Agreement plus phase-specific SOWs, SLA, NDA and DPA where applicable. Milestone payments are conditional on acceptance. Custom IP, documentation and infrastructure ownership transfer to the client; OSS licenses must be disclosed. Scope changes require approved Change Requests. Warranty, support, vendor exit and knowledge transfer must be explicit.

## 14. Vendor Submission
Relevant references, architecture, delivery plan, team, QA/security approach, deployment plan, phase-level pricing, infrastructure/third-party costs, risks, dependencies, SLA and work samples.

## 15. Evaluation
Architecture 20%, logistics/marketplace experience 20%, distributed systems 15%, security/scalability 10%, blockchain 10%, AI 5%, team 10%, cost/schedule 10%.

## 16. Initial Exclusions
Fleet ownership, direct operation of transport lines, unlicensed custody of funds, proprietary cryptocurrency, replacement of official customs systems, unlicensed insurance underwriting and guaranteed launch operations in every country.

**Execution source of truth:** versioned repository documentation and GitHub Issues. Every capability must have an owner, dependencies, acceptance criteria and tests.
