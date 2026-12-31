# OpenLogistics End-to-End Journeys

**Status:** Discovery baseline — validate with pilot customers and providers  
**Related:** #15, #1, #17, #19  
**Primary outcome:** a controlled, auditable RFQ-to-delivery marketplace transaction.

## 1. Journey conventions

- Every action is performed by an authenticated actor in an active organization context, unless a journey explicitly describes a controlled external participant.
- The platform checks tenant scope, membership, permission, resource state and required evidence before changing state.
- Commercial booking and operational shipment are separate concepts. An accepted quote creates a booking; operations then creates or associates an order/shipment according to the approved domain rules.
- State changes are auditable. Retryable commands are idempotent.
- Time values are stored in UTC and displayed in the user's selected locale/timezone.
- Country-specific customs, payment and document requirements remain configurable and require local validation.

## 2. Main journey: RFQ to delivery

### Actors
Buyer (shipper or authorized trader), marketplace, verified provider (forwarder/carrier/warehouse as applicable), operations, assigned operational partners and consignee.

### Preconditions
1. Buyer organization is active and user has RFQ-create permission.
2. Provider organization is approved for the relevant service category and has active capabilities for the requested lane/mode.
3. Required reference data (countries, locations, currency, units, transport mode and service types) is available.
4. Marketplace policy defines publication, targeting, quote validity and award behavior.

### Steps and state changes

| Step | Actor | Action | Expected state/result |
|---|---|---|---|
| 1 | Buyer | Drafts request with origin, destination, cargo, dates, mode and service requirements | RFQ = draft |
| 2 | Platform | Validates completeness, reference data and buyer authorization | Invalid input remains draft with field-level errors |
| 3 | Buyer | Submits request for publication | RFQ = submitted |
| 4 | Platform / operations | Applies eligibility and moderation policy | RFQ = published, or held with reason |
| 5 | Platform | Targets eligible providers by capability, lane, mode and permission | Eligible providers receive a minimal notification |
| 6 | Provider | Reviews request and submits a quote with price components, inclusions, exclusions, validity and transit estimate | Quote = submitted, versioned |
| 7 | Buyer | Compares quotes and requests clarification/counter-offer if needed | Quote versions and negotiation history retained |
| 8 | Buyer | Selects a valid quote and confirms award | Quote = accepted; RFQ = awarded; booking created with immutable terms snapshot |
| 9 | Operations / provider | Confirms execution details and assigns operational parties | Booking = confirmed; order/shipment created or linked according to approved workflow |
| 10 | Assigned partner | Records pickup and transport milestones with source/time/evidence | Shipment lifecycle and event timeline updated |
| 11 | Broker / authorized party | Records customs-related status and attaches permitted evidence where applicable | Clearance milestone recorded; no unsupported legal conclusion |
| 12 | Carrier / consignee / operations | Records arrival and delivery confirmation | Shipment = delivered after required proof/authorization |
| 13 | Finance / platform | Calculates applicable invoice/commission records | Traceable financial records linked to booking; settlement remains subject to market/legal scope |
| 14 | Buyer / operations | Reviews completion and raises issue if needed | Case closed or claim/support workflow opened |

### Alternate and failure paths
- **Validation failure:** return field-level errors; do not publish partial or invalid data.
- **No eligible provider:** retain RFQ in a visible no-match state; explain missing capability or invite buyer to revise route, mode, dates or service.
- **Provider declines or does not respond:** preserve decline/timeout reason; retarget only under policy and within RFQ validity.
- **Quote expires:** prevent acceptance; allow a new version or fresh quote request.
- **Concurrent award:** enforce one accepted quote per RFQ unless split-award is explicitly enabled; only one competing command may succeed.
- **Permission revoked:** reject subsequent action and audit the authorization failure without leaking resource details.
- **Booking confirmation failure:** preserve accepted quote snapshot and expose a recoverable pending/failed confirmation state; retry safely.
- **Operational delay/customs hold:** create an exception with responsible party, reason, next action and expected update; notify authorized parties.
- **Delivery discrepancy:** capture proof and discrepancy details; do not mark the claim resolved solely because delivery was acknowledged.

### Success metrics
Qualified RFQ-to-valid-quote rate; time to first valid quote; quote-to-booking conversion; booking confirmation rate; shipment visibility coverage; on-time delivery rate; exception/dispute rate; repeat buyer rate.

## 3. Cancellation journey

### Actors
Requesting buyer or provider, counterparty, marketplace/operations and finance when a financial record exists.

### Preconditions
- Resource is in a cancellable state under the applicable terms.
- Requesting actor has cancellation permission.
- Cancellation reason and effective time are captured.
- Any accepted quote/booking terms and market-specific cancellation policy are available.

### Steps
1. Actor opens the RFQ or booking and requests cancellation with a reason.
2. Platform validates actor, resource state, cutoff/terms and whether counterparty acknowledgement is required.
3. If RFQ is not yet awarded, publication/targeting is stopped and providers are notified; RFQ becomes cancelled.
4. If booking is already accepted, platform evaluates contractual notice/approval requirements and records pending or confirmed cancellation.
5. Assigned operational parties stop or safely wind down work according to the approved process.
6. Finance records any permitted cancellation fee, credit or adjustment as a separate traceable record; existing posted records are not overwritten.
7. Platform notifies authorized parties and retains the audit trail.

### Failure and alternate paths
- Non-cancellable state: reject with policy reason and provide a support/claim route.
- Counterparty does not respond: follow an explicit timeout/escalation policy; do not silently assume consent.
- Shipment already in transit: cancellation request becomes an operational stop/return/diversion exception, not deletion of shipment history.
- Financial dispute: preserve original records and create a linked dispute/adjustment workflow.

### Success metrics
Cancellation request processing time; percentage resolved within policy; cancellations after dispatch; cancellation-related disputes; completeness of reason and financial evidence.

## 4. Delay and exception journey

### Actors
Carrier/forwarder/warehouse/broker, operations, buyer, consignee and support.

### Preconditions
A booking or shipment exists; actor is assigned or has permission to report the event.

### Steps
1. Assigned party submits a delay/exception event with event code, occurrence time, location where applicable, source and supporting evidence.
2. Platform authenticates the source, checks assignment and validates event schema/time.
3. Duplicate event submissions are handled idempotently; original evidence is retained.
4. Shipment timeline is updated and an exception case is opened or updated.
5. Platform identifies responsible party, severity, next action and requested update time according to configured policy.
6. Authorized parties are notified with only the information they may access.
7. Responsible party provides a revised plan/ETA and subsequent milestones.
8. Operations or authorized party resolves the exception with reason and evidence; unresolved cases escalate to support/claims.

### Failure and alternate paths
- Untrusted or unassigned source: reject or quarantine for review; do not alter canonical shipment state.
- Conflicting timestamps/statuses: retain source event and route conflict to reconciliation; do not silently reorder authoritative history.
- No updated ETA: show ETA as unavailable/stale rather than fabricate one.
- Customs hold: record a hold and required action; only competent/authorized actors may record clearance.
- No response: escalate based on severity and configured service window.

### Success metrics
Time from exception occurrence to platform visibility; time to first response; time to resolution; stale-event rate; duplicate-event rate; percentage of exceptions with owner and next action.

## 5. Dispute and claim journey

### Actors
Buyer, provider, consignee where relevant, support/claims operator, compliance reviewer and finance operator.

### Preconditions
A transaction or shipment exists; claimant has permission to raise a case; evidence handling and retention policy is configured.

### Steps
1. Claimant opens a case linked to the booking, order, shipment or document and selects a category (damage, shortage, delay, service mismatch, billing or other).
2. Platform records a unique case reference, description, requested remedy, timestamps and initial evidence.
3. Platform checks access, required fields and duplicate/open-case rules.
4. Counterparty is notified and given a configured response window.
5. Each party submits statements and evidence; access is restricted to case participants and authorized reviewers.
6. Support triages, records findings and escalates legal, compliance or financial issues when required.
7. Authorized reviewer records an outcome, rationale, evidence references and any appeal/next-step rights.
8. Any financial remedy is represented by a separate authorized adjustment/credit/debit record; original invoice or ledger entries remain immutable.
9. Parties are notified; case is closed only when the required resolution and acknowledgement criteria are met.

### Failure and alternate paths
- Insufficient evidence: request more information and keep the case in an awaiting-evidence state.
- Counterparty non-response: apply documented escalation/decision policy; record attempts.
- Conflicting evidence: preserve both versions and route to an authorized reviewer.
- Suspected fraud or sanctions concern: restrict access as needed and escalate to compliance; do not expose investigation details broadly.
- Appeal: reopen or create a linked appeal record according to policy; preserve the original decision.

### Success metrics
Time to acknowledgement and resolution; cases by category/lane/provider; evidence completeness; appeal rate; repeat incident rate; financial adjustment traceability.

## 6. Cross-journey state and event rules

- Every state transition has an allowed source state, actor permission, preconditions, emitted event and audit record.
- Invalid transitions fail closed and return stable, non-sensitive error codes.
- RFQ, Quote, Booking and Shipment histories are append-only for material business events.
- Quote acceptance snapshots provider, buyer, currency, price breakdown, inclusions, exclusions, validity and applicable terms.
- Cancellation never deletes the original transaction or its event history.
- Shipment exception states are represented explicitly and do not overwrite the underlying lifecycle without a defined transition.
- External callbacks are authenticated, signature-checked where supported, timestamp-validated and idempotent.
- Notifications are asynchronous and must not be treated as proof that a business action succeeded.

## 7. Open product decisions

| Decision | Needed before | Owner |
|---|---|---|
| Pilot lanes, modes and cargo categories | MVP scope approval | Product owner / commercial |
| RFQ publication moderation and no-match behavior | RFQ implementation | Product + operations |
| Quote validity defaults and negotiation limits | Quote implementation | Product + commercial |
| Split-award support | Booking implementation | Product + finance |
| Cancellation cutoffs and fee policy per market | Booking pilot | Legal + commercial |
| Delay severity and escalation windows | Operations pilot | Operations |
| Claim categories, response windows and appeal rights | Claims implementation | Legal + support |
| Evidence retention and access rules | Document implementation | Security + legal |
| Which milestones require external proof | Shipment lifecycle | Operations |

Do not treat unresolved policy questions as implementation defaults without explicit owner approval.
