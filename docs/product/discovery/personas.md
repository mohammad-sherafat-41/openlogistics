# OpenLogistics Personas

**Status:** Discovery baseline — requires product-owner and market-participant validation  
**Related:** #15, #1  
**Scope:** Marketplace MVP and the operational roles required to complete an RFQ-to-delivery transaction.

## 1. Persona model

OpenLogistics is a multi-sided B2B marketplace. A person may hold more than one role, but authorization must be granted through an active organization membership and explicit permissions. A persona describes business goals; it is not itself an authorization grant.

| Persona | Organization context | Primary goal | Main platform outcomes |
|---|---|---|---|
| Shipper | Cargo owner / exporter / importer | Move cargo reliably with predictable cost and service | Create RFQ, compare quotes, award, monitor shipment |
| Trader | Trading company acting for buyer or seller | Coordinate cross-border movement and commercial parties | Create/manage RFQs, share shipment information, coordinate parties |
| Freight forwarder | Logistics service provider | Source capacity and coordinate multimodal transport | Discover RFQs, quote, confirm bookings, manage legs |
| Carrier | Road, sea, air or rail operator | Sell available transport capacity and execute assigned work | Publish capabilities, quote/accept assignments, report milestones |
| Warehouse operator | Warehouse / terminal / handling provider | Offer storage and handling services | Publish facilities/capabilities, quote, confirm appointments and handling |
| Customs broker | Licensed or authorized brokerage organization | Coordinate customs documentation and clearance | Review assigned cases, request documents, record clearance milestones |
| Consignee | Receiving organization / named delivery party | Receive cargo and confirm delivery condition | View permitted shipment details, coordinate receipt, acknowledge delivery |
| Marketplace operator | OpenLogistics operations | Keep marketplace safe, usable and operational | Moderate providers, resolve workflow exceptions, support participants |
| Finance operator | Platform or participant finance team | Maintain traceable commercial and financial records | Review invoices, commission records and reconciliation status |
| Compliance reviewer | Platform or participant compliance function | Identify and manage regulatory and counterparty risk | Review evidence, apply holds, record decisions and rationale |

## 2. Goals, permissions and boundaries

Permissions below are capability-level expectations, not a final RBAC matrix. The authorization design must map each capability to scoped permissions and verify tenant/organization membership on every request.

### Shipper
- **Goals:** find qualified providers, compare total cost and transit estimates, reduce uncertainty, retain evidence.
- **Expected capabilities:** manage own organization profile; create, edit and publish RFQs; invite/target eligible providers where permitted; compare quotes; request clarification; award one quote unless split-award is explicitly enabled; view own bookings and shipment milestones; raise support cases.
- **Boundaries:** cannot read another buyer's RFQs or private quotes; cannot edit a provider's quote; cannot mark operational milestones on behalf of a carrier without an authorized evidence workflow.

### Trader
- **Goals:** coordinate seller, buyer, forwarder and consignee across borders; maintain a coherent view of commercial and transport status.
- **Expected capabilities:** create or manage RFQs when authorized by the contracting organization; maintain party references; share selected shipment information with explicitly authorized counterparties.
- **Boundaries:** acting for another legal entity requires an explicit relationship/mandate; visibility is limited to assigned transactions and shared fields.

### Freight forwarder
- **Goals:** receive relevant opportunities, construct reliable multimodal offers, coordinate subcontractors and preserve quote assumptions.
- **Expected capabilities:** maintain provider capabilities and lanes; view RFQs targeted to the provider; submit versioned quotes; clarify scope; manage awarded bookings and assigned shipment legs.
- **Boundaries:** cannot see competing providers' private quotes; cannot alter an accepted quote snapshot; cannot access shipments outside its assignment or authorized collaboration.

### Carrier
- **Goals:** offer available capacity, receive executable assignments and report transport progress.
- **Expected capabilities:** maintain modes, equipment/capacity and service coverage; quote or accept assigned work; submit pickup, transit, exception and delivery evidence.
- **Boundaries:** capacity declarations are not guaranteed reservations until booking/assignment rules confirm them; carrier users cannot modify buyer commercial terms.

### Warehouse operator
- **Goals:** offer storage, cross-docking and cargo-handling services with clear appointment and custody records.
- **Expected capabilities:** maintain facility/service capability; quote eligible requests; manage authorized warehouse appointments and handling milestones.
- **Boundaries:** access is limited to cargo and appointments assigned to the warehouse; custody evidence must be attributable and auditable.

### Customs broker
- **Goals:** coordinate clearance tasks and identify missing or inconsistent trade documents.
- **Expected capabilities:** access assigned clearance cases; request permitted documents; record submission, query, hold and release milestones; attach evidence under document policy.
- **Boundaries:** platform workflow support does not confer legal authority to represent a party; customs decisions remain with the competent authority and authorized professionals.

### Consignee
- **Goals:** know expected arrival, prepare receiving capacity and confirm receipt or report discrepancies.
- **Expected capabilities:** view shipment data explicitly shared with the consignee; coordinate delivery; acknowledge receipt and submit permitted proof/exception records.
- **Boundaries:** no access to unrelated RFQs, provider pricing or internal operational notes unless expressly shared.

### Marketplace operator
- **Goals:** maintain provider quality, resolve operational friction and protect marketplace integrity.
- **Expected capabilities:** review provider onboarding evidence; moderate listings; assist with support and exception workflows; inspect audit history according to role.
- **Boundaries:** privileged access must be least-privilege, time-bounded where feasible and audited; operators must not silently alter commercial records or impersonate participants.

### Finance operator
- **Goals:** reconcile commercial obligations and provide traceable financial status.
- **Expected capabilities:** view permitted invoices, commission calculations, adjustments and reconciliation records; create authorized financial documents.
- **Boundaries:** no custody of funds or regulated payment activity is implied; posted financial records are not silently overwritten.

### Compliance reviewer
- **Goals:** assess counterparty, transaction and document risks and preserve decision evidence.
- **Expected capabilities:** review assigned cases, record outcome/reason/evidence, apply or recommend holds under policy and escalate unresolved issues.
- **Boundaries:** access is limited to data required for review; a review flag is not a legal determination unless issued by the competent authority.

## 3. Shared user needs and failure paths

All personas need:
- Clear status, next action, responsible party and timestamps.
- Transparent price scope, currency, inclusions, exclusions and quote validity.
- Explicit ownership and access rules for documents and commercial records.
- Recoverable workflows for delayed responses, rejected documents, cancellations and disputes.
- Notifications that do not disclose confidential information to unauthorized recipients.
- Auditability for material changes, approvals, assignments and state transitions.

Common failure conditions:
- Provider is unverified, inactive or not eligible for the requested lane/mode.
- Required RFQ fields or cargo details are missing or inconsistent.
- Quote expires or is revised while the buyer is reviewing it.
- A participant loses membership or permission during a workflow.
- Booking confirmation fails or is submitted more than once.
- Shipment is delayed, damaged, held by customs or cannot be delivered.
- Document is missing, invalid, inaccessible or contains sensitive information.
- External partner callback is duplicated, late, forged or unavailable.

## 4. MVP prioritization

**Primary MVP actors:** shipper/trader buyer, verified freight forwarder/provider, marketplace operator.

**Supporting actors:** carrier and consignee participate in operational visibility; finance and compliance roles are initially limited to controlled review workflows.

**Deferred or constrained:** full warehouse inventory management, customs filing, regulated payment custody, automated legal/compliance decisions and autonomous dispute adjudication.

## 5. Validation questions

The product owner must validate:
1. Whether a trader can act as buyer, seller, agent or all three, and what evidence establishes authority.
2. Which provider types may quote directly versus through a forwarder.
3. Whether a consignee needs an account for MVP or can use a controlled, expiring shared view.
4. Which operational milestones require carrier/warehouse evidence and which may be recorded by operations.
5. Which marketplace-operator actions require dual approval.
6. Which initial lanes and transport modes are commercially supported at pilot launch.

## 6. Success measures

Instrument these only after definitions and data sources are agreed:
- Percentage of qualified RFQs receiving at least one valid quote.
- Median time from RFQ publication to first valid quote.
- Quote-to-booking conversion.
- Percentage of bookings with a verified provider and complete commercial snapshot.
- Shipment visibility coverage and milestone freshness.
- Exception and dispute rate, segmented by lane and provider type.
- Repeat shipper rate and verified active-provider rate.

No numeric target is asserted until baseline data and pilot lanes are approved.
