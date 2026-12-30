# System Architecture

## Decision summary
Use a domain-modular application as the initial deployment unit. Preserve boundaries so high-throughput or independently operated domains can be extracted later. Avoid premature microservices, Kubernetes and blockchain operational overhead before business validation.

## Logical layers
- Experience: public web, customer/provider portals, responsive mobile client.
- Edge: CDN/WAF, API gateway/reverse proxy, rate limits.
- Identity: OIDC-compatible identity provider; application authorization.
- Application: use cases, commands/queries, validation and orchestration.
- Domain: aggregates, entities, value objects, policies and domain events.
- Infrastructure: PostgreSQL, object storage, cache, queues, external adapters.
- Integration: REST, webhooks, EDI and partner adapters.
- Data/AI: analytics projections, document extraction and prediction.
- Trust: audit trail; optional permissioned ledger for selected proofs.

## Initial deployment
One TypeScript/NestJS modular backend, one React/Next.js web app, PostgreSQL with PostGIS, S3-compatible object storage, Redis only for demonstrated cache/queue needs. Background workers may be separate processes from the same codebase. Introduce Kafka/Redpanda when event volume, replay or independent consumers justify it; begin with a durable outbox and a simple broker/queue if appropriate.

## Domain modules
Identity, Tenancy, Organizations, Providers, Reference Data, Catalog, RFQ, Quotes, Matching, Booking, Orders, Shipments, Planning, Tracking, Documents, Contracts, Commission, Billing, Payments, Customs, Warehouse, Notifications, Support, Audit, Analytics, Integrations, AI and Blockchain.

## Data ownership
A module owns its tables and write rules. Cross-module reads use application interfaces or read projections; no uncontrolled writes into another module's tables. Use schema/module boundaries and explicit migrations. Split databases only when service extraction is justified.

## Eventing
Domain events are emitted through a transactional outbox. Event envelope includes eventId, eventType, schemaVersion, occurredAt, tenantId, aggregateId, correlationId, causationId and payload. Consumers are idempotent, retry boundedly and route poison messages to a dead-letter mechanism. Do not publish secrets or unnecessary personal data.

## API conventions
REST JSON under /api/v1; OpenAPI generated/validated in CI. Consistent error envelope, pagination, filtering, sorting, idempotency keys for commands, request correlation IDs and deprecation policy. Webhooks are signed, retried and replay-protected.

## Multi-tenancy
Every tenant-owned row includes tenant_id. Tenant context is derived from authenticated membership, never trusted from arbitrary client input. Enforce tenant scope in repositories/services and consider PostgreSQL row-level security as defense in depth. Test cross-tenant access for every module.

## Resilience
Timeouts, bounded retries with jitter, circuit breakers for unstable external dependencies, graceful degradation, health/readiness endpoints, backup restore tests and documented recovery procedures.

## Security
Threat modeling, least privilege, secure defaults, validation at boundaries, secret manager, encryption, audit logs, dependency scanning and secure file handling.

## Observability
Structured logs, metrics, traces, correlation IDs, business KPIs, dashboards and alerts. Never log credentials, full payment details or sensitive document contents.

## Deployment evolution
Local Compose for development; managed container runtime for early environments; Kubernetes only when scale, availability, tenancy or operational team justify it. Multi-region active-active is not an MVP requirement; define regional data residency and recovery architecture during P0.
