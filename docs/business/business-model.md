# Business Model and Core Workflows

## Marketplace model
OpenLogistics operates a multi-sided marketplace. It may monetize through transaction commission, provider subscriptions, qualified lead fees, value-added visibility/document services and enterprise integrations. Pricing and revenue recognition require legal/accounting review per market.

## Roles
- Buyer side: shipper, trader, manufacturer, consignee.
- Supply side: forwarder, carrier, warehouse, broker, agent.
- Platform: marketplace admin, operations, finance, compliance, support.

## Core RFQ-to-delivery workflow
1. Buyer creates a shipment request with origin, destination, cargo, dates, mode and service requirements.
2. Platform validates required fields and eligibility.
3. Eligible providers receive the RFQ according to lane, mode, capacity and permissions.
4. Providers submit versioned quotes with validity, inclusions, exclusions, surcharges and transit estimate.
5. Buyer compares quotes and may request clarification/counter-offer.
6. Buyer accepts a quote; the system creates a booking and immutable commercial snapshot.
7. Operations creates/updates shipment legs, assigns providers and records milestones.
8. Documents and events are attached with access controls and audit history.
9. Delivery is confirmed; exceptions/claims are recorded.
10. Finance calculates invoice/commission and initiates permitted settlement workflow.

## State model
RFQ: draft -> submitted -> published -> quoting -> awarded | cancelled | expired.
Quote: draft -> submitted -> revised -> accepted | rejected | withdrawn | expired.
Booking: pending_confirmation -> confirmed -> cancelled.
Shipment: planned -> booked -> pickup_pending -> in_transit -> customs_hold (optional) -> out_for_delivery -> delivered; exception states are modeled separately.
Financial records: draft -> issued -> partially_paid -> paid | disputed | voided. Never mutate posted financial records silently; use reversals/adjustments.

## Business invariants
- One accepted quote per RFQ unless split-award is explicitly enabled.
- Quote acceptance snapshots terms, currency, validity and price breakdown.
- State transitions are authorized and audited.
- All writes are tenant-scoped.
- External callbacks are authenticated and idempotent.
- Marketplace commission is versioned and traceable.
- No payment custody unless legally authorized and explicitly in scope.
