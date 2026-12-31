# OpenLogistics Business Glossary

**Status:** Baseline terminology — confirm with product, operations and legal reviewers  
**Related:** #15, #19

Use these terms consistently in product copy, API schemas, events, database naming and support documentation. Where a market or partner uses a different term, preserve the original external label as metadata while mapping to the canonical term below.

| Term | Canonical meaning | Distinction / usage |
|---|---|---|
| Marketplace | Digital environment connecting buyers and logistics service providers | OpenLogistics facilitates discovery and transaction workflows; it is not automatically the carrier or contracting party |
| Buyer | Organization requesting a logistics service | Usually a shipper or authorized trader |
| Shipper | Party that tenders cargo for transport | May differ from buyer, seller or consignee |
| Trader | Organization coordinating a cross-border sale or purchase | May act as buyer, seller or authorized agent; authority must be explicit |
| Provider | Organization offering a logistics service | Umbrella term for forwarder, carrier, warehouse, broker or other provider |
| Freight forwarder | Provider coordinating transport and related logistics services | May subcontract one or more carriers |
| Carrier | Party undertaking physical transport under an applicable contract | May operate the transport asset or subcontract where permitted |
| Warehouse operator | Provider responsible for an agreed storage or handling service | Custody and handling milestones require attributable evidence |
| Customs broker | Authorized professional or organization assisting with customs processes | Platform workflow does not itself grant customs representation authority |
| Consignee | Party designated to receive the cargo | May acknowledge delivery; does not necessarily own the cargo |
| RFQ (Request for Quotation) | Buy-side request describing required logistics service and asking eligible providers for offers | A request is not a booking or proof of provider commitment |
| RFQ publication | Making a validated RFQ available to eligible targeted providers | Publication is subject to eligibility and moderation rules |
| Quote / Quotation | Provider's commercial offer in response to an RFQ | Includes price, currency, scope, inclusions, exclusions, validity and service assumptions |
| Quote version | Immutable revision of a provider quote | A revision creates a new version; it must not silently rewrite a prior submitted or accepted version |
| Negotiation | Controlled exchange to clarify or change commercial offer terms | Every material counter-offer and response is retained |
| Award | Buyer's selection of a quote under marketplace rules | Award is the decision that leads to booking creation; one accepted quote per RFQ unless split-award is enabled |
| Booking | Commercial commitment created from an accepted quote and its terms snapshot | Booking is distinct from the physical shipment and may precede operational execution |
| Booking confirmation | Confirmation that the booking can proceed under required provider/operational conditions | Exact confirmation rules must be defined by product and contract policy |
| Order | Internal or participant-facing commercial/operational instruction linked to a booking | Does not replace the booking's accepted commercial snapshot |
| Shipment | Identifiable movement of cargo through one or more transport legs | May be created from an order; has operational lifecycle and tracking events |
| Consignment | Cargo entrusted for transport under a particular transport arrangement/document | External standards and jurisdictions may define this term differently; do not use as a synonym for shipment without context |
| Cargo | Goods being stored, handled or transported | Described by type, quantity, dimensions, weight, packaging and handling constraints |
| Handling unit | Physical/logistical unit used to handle cargo, such as a pallet, container or package | Not necessarily equal to a commercial line item |
| Transport leg | One segment of a shipment's journey with a mode, origin, destination and assigned provider | A shipment may contain multiple ordered legs |
| Route | Planned sequence of locations and legs between origin and destination | A route plan is not proof that movement occurred |
| Milestone | Named business or operational checkpoint in a workflow | Examples: pickup, departure, arrival, customs hold, release and delivery |
| Tracking event | Time-stamped report of an observed shipment status or location | Includes source and evidence/provenance; may be delayed or duplicated |
| ETA (Estimated Time of Arrival) | Current estimate of arrival time | Must expose source/freshness and uncertainty where available; never present a stale estimate as confirmed |
| Proof of delivery (POD) | Evidence that delivery occurred under the defined acceptance process | May include recipient acknowledgement, timestamp, location and controlled document/image evidence |
| Exception | Deviation, risk or interruption requiring attention | Examples include delay, damage, missing cargo, customs hold or failed delivery |
| Claim | Formal request for remedy or investigation related to a transaction or shipment | Must be linked to relevant evidence and handled under applicable terms and law |
| Dispute | Contested issue between parties | May concern service, evidence, responsibility or financial records |
| Document | Stored business file or structured record with owner, type, classification, access and retention metadata | Binary content and metadata are governed separately |
| Incoterms | Standardized trade terms published by the International Chamber of Commerce | Use the applicable edition and validate the term and named place; do not infer risk transfer from a shorthand label |
| HS code | Harmonized System goods classification code | Classification and local tariff extensions require qualified review |
| Lane | Defined origin-to-destination market corridor, optionally constrained by mode/service | Store normalized locations and preserve partner-specific identifiers |
| Mode | Transport mode such as road, sea, air or rail | Multimodal shipments contain multiple legs with potentially different modes |
| Capacity | Provider-declared ability to serve a defined demand | A declaration is not a confirmed reservation until accepted/assigned |
| Provider verification | Review of provider identity, authority, capability and required evidence | Verification is scoped and time-sensitive; it is not a guarantee of service quality |
| Tenant | Security and data-isolation boundary for an organization or customer account | Tenant context must be enforced on every tenant-owned read/write |
| Organization | Legal or operational entity represented in the platform | An organization may have branches and multiple user memberships |
| Membership | Relationship between a user and an organization/tenant | Membership status and role assignments determine access |
| Audit record | Append-only record of a material action or decision | Includes actor, tenant, action, resource, time and appropriately redacted change/evidence reference |
| Commission | Marketplace fee calculated under a versioned commercial rule | Calculation must be reproducible and traceable; accounting treatment is market-specific |
| Settlement | Process of fulfilling a financial obligation between parties | OpenLogistics must not custody funds or provide regulated payment services without authorization |
| RPO | Recovery Point Objective | Maximum targeted data-loss interval after a disruption |
| RTO | Recovery Time Objective | Target time to restore a service after disruption |
| SLI | Service Level Indicator | Quantitative measure of service behavior |
| SLO | Service Level Objective | Target value/range for an SLI over a defined window |

## Naming rules

1. Use **RFQ**, **Quote**, **Booking**, **Order**, **Shipment**, **ShipmentLeg** and **TrackingEvent** as distinct canonical concepts.
2. Do not call an RFQ a booking, a booking a shipment, or a shipment leg a shipment.
3. Use **provider** as the umbrella actor; use the specific provider type when business rules differ.
4. Use **buyer** for the marketplace purchasing role and **shipper** for the cargo/transport role. They may refer to the same organization but are not synonyms.
5. Use **consignee** for the receiving party and **carrier** for the transport provider.
6. Use **status** for a resource's current lifecycle state and **event** for an immutable observation or recorded business occurrence.
7. Use **award** for quote selection and **acceptance** for the explicit command/result according to the relevant API contract.
8. Keep external identifiers and original terms alongside normalized internal identifiers; do not discard partner terminology.

## Review note

This glossary is a product baseline, not legal advice or a substitute for jurisdiction-specific definitions. Resolve conflicting definitions with product, operations and legal owners before freezing API/database contracts.
