# Domain Model and Data Contracts

## Core aggregates
- Tenant: id, slug, legalName, countryCode, status, settings.
- Organization: id, tenantId, type, registration identifiers, verification status.
- Membership: userId, organizationId, role assignments, status.
- ProviderProfile: organizationId, providerTypes, serviceModes, lanes, verification.
- ServiceOffer: providerId, mode, origin/destination coverage, capacity, constraints.
- RFQ: buyerId, cargo, route, requestedMode, dates, requirements, status, expiresAt.
- Quote: rfqId, providerId, version, currency, priceLines, exclusions, validity, transitEstimate, status.
- Booking: rfqId, acceptedQuoteVersion, buyer/provider, termsSnapshot, status.
- Order: bookingId, commercial status, references.
- Shipment: orderId, cargo, parties, legs, milestones, status.
- ShipmentLeg: sequence, mode, origin, destination, assignedProvider, planned/actual times.
- TrackingEvent: shipmentId, eventCode, location, occurredAt, source, evidenceRef.
- Document: ownerType/id, documentType, objectKey, checksum, version, classification, retention.
- CommissionRule: market, service/mode, basis, rate/fixed amount, effective interval.
- Invoice: party, currency, line items, tax metadata, status.
- AuditRecord: actor, tenant, action, resource, timestamp, correlationId, redacted diff.

## Shared conventions
Use UUID/ULID identifiers; UTC timestamps stored consistently; ISO country/currency codes; decimal monetary values with explicit currency and precision; never use floating point for money. Units must be explicit. Preserve original external references and normalized internal identifiers.

## Relationships and invariants
Tenant owns organizations/users/configuration. Organizations participate in RFQs, quotes, bookings and shipments through explicit party roles. Booking references an immutable accepted quote snapshot. Shipment may contain ordered legs. Documents have owner and access policy. Financial entries reference business source records and are adjusted through compensating entries.

## Data governance
Classify data (public, internal, confidential, restricted), define retention/deletion rules, minimize personal data and separate analytics projections from operational writes. Country-specific legal requirements must be configurable and reviewed.
