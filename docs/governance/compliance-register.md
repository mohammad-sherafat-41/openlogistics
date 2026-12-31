# Initial Market Compliance Register

**Status:** Open discovery register — not a legal opinion or operating authorization  
**Last reviewed:** 2026-12-31  
**Applies to:** Iran, Iraq, Bahrain, Kuwait, Oman, Qatar, Saudi Arabia, UAE, Kazakhstan, Kyrgyzstan, Tajikistan, Turkmenistan and Uzbekistan.

## 1. Control principles

1. No country or corridor is marked legally approved by inclusion in this register.
2. Legal obligations depend on the platform's contracting entity, role, customer/provider location, goods, route, data subjects, data location, payment flow and transaction nexus.
3. Country counsel and relevant licensed operators must validate each control before the relevant feature is enabled.
4. Screen counterparties, beneficial owners, banks, carriers, vessels, insurers, goods and routes where required by applicable sanctions and export-control regimes. Maintain evidence and escalation records.
5. The platform is not a bank, payment institution, customs authority, freight carrier, insurance underwriter or customs broker unless separately licensed and approved.
6. Maintain an auditable record of source, reviewer, effective date, decision, expiry/review date and affected product capabilities.

## 2. Cross-market control register

| ID | Risk / control area | Initial assessment | Required control / evidence | Owner | Gate |
|---|---|---|---|---|---|
| CMP-001 | Sanctions and restricted parties | High; especially Iran-linked parties, banks, shipping and technology/services | Jurisdictional applicability analysis; list screening; beneficial ownership; vessel/carrier/insurer checks; goods and end-use review; license/exception evidence; transaction-level audit and escalation | Legal / Compliance | Before account activation, quote, booking, payment or shipment |
| CMP-002 | Financial services and payment licensing | High / unknown by market | Confirm platform role; use licensed PSP/acquirer/bank; validate merchant eligibility, settlement path, KYC/KYB, AML, chargebacks and FX; no custody or transfer of funds without authorization | Legal / Finance | Before any payment or payout feature |
| CMP-003 | Customs declaration and broker authorization | Country- and office-specific | Current tariff/HS data; document checklist; authorized declarant/broker; customs access approval; evidence of filing and release; exception workflow | Customs Operations | Before customs integration or clearance claim |
| CMP-004 | Freight forwarding / carrier / transport licensing | Country- and service-specific | Determine whether platform is intermediary, agent, broker or principal; confirm local licenses, liability, insurance and subcontracting terms | Legal / Operations | Before offering regulated transport services |
| CMP-005 | Personal data protection | Applies across all markets; exact rules differ | Data inventory, controller/processor roles, lawful basis, notices, rights handling, retention, access controls, breach process and processor agreements | Privacy / Security | Before collecting production personal data |
| CMP-006 | Cross-border data transfer and localization | Material; explicit localization/transfer rules exist in some markets | Country transfer assessment, hosting map, transfer mechanism/consent where required, vendor/subprocessor review, localization design and documented approval | Privacy / Security | Before cross-border production processing |
| CMP-007 | Trade controls, export controls and restricted goods | High / product- and route-specific | HS classification, origin, end-use/end-user, prohibited/restricted goods, licenses, dual-use review and broker confirmation | Trade Compliance | Before publishing/quoting a restricted cargo or route |
| CMP-008 | Tax, VAT, customs duty and platform commissions | Country-specific | Determine tax registration, invoicing, withholding, VAT/GST, customs value treatment, commission taxation and permanent establishment | Tax / Finance | Before invoicing or revenue collection |
| CMP-009 | Consumer / commercial contracts and e-signatures | Country-specific | Contracting entity, governing law, language, enforceability, e-signature rules, liability caps, claims and dispute resolution | Legal | Before contract/booking acceptance |
| CMP-010 | Insurance and claims | Role and jurisdiction-specific | Clarify whether platform arranges or underwrites cover; licensed insurer/broker, policy wording, exclusions, evidence, claims SLA and liability | Legal / Operations | Before insurance or claims product launch |
| CMP-011 | Cybersecurity and incident reporting | Country-specific obligations and customer contracts | Security baseline, incident response, breach assessment, notification matrix, evidence retention, vendor security and recovery test | Security / Privacy | Before production data and integrations |
| CMP-012 | Localization, accessibility and language | Country and customer-segment specific | Arabic/Persian/Russian/other language review, RTL support, legally required notices, accessibility and customer support coverage | Product / Operations | Before public launch |
| CMP-013 | Record retention and audit | Customs, tax, finance and privacy retention periods may conflict | Retention schedule by record type and country; legal hold; deletion/anonymization; immutable audit events; export capability | Legal / Security | Before production records |
| CMP-014 | Third-party API and government-system access | No public API assumed | Written permission, technical specification, credentials, terms of use, data-sharing agreement, rate limits and support contact | Integration Owner | Before connection or automated filing |
| CMP-015 | AI and automated decisions | Varies by jurisdiction and use case | Human review for legally/materially significant decisions; data minimization; model/vendor assessment; explainability, evaluation and appeal path | Product / Legal / AI Governance | Before AI decision support in regulated workflow |

## 3. Country-specific discovery entries

### Iran — highest-priority legal gate

- **Sanctions:** The US OFAC Iran program is extensive and changes frequently. Applicability is not determined solely by nationality or cargo origin; it can depend on US persons, US nexus, designated persons/entities, financial institutions, sectors, goods, services, vessels and counterparties. Non-US parties may also face secondary-sanctions exposure. Obtain counsel for every intended transaction model and keep current screening sources.
- **Payments and banking:** Do not assume international card, bank transfer, acquiring, payout, FX or settlement availability. Do not route around restrictions. No provider or payment flow is approved in this register.
- **Shipping and logistics:** Apply enhanced screening to shipper, consignee, beneficial owner, carrier, vessel, insurer, port, cargo, origin/destination and service provider where applicable.
- **eTIR:** UNECE announced a national customs-system connection in May 2024; a subsequent UNECE report recorded that the eTIR National Application was installed but not activated for daily use, with Iran describing a move toward a tailored domestic system. Require current written confirmation from the relevant customs authority, carrier and guarantee chain for each route.
- **Data and technology:** Review applicable local rules, vendor access, hosting, encryption, cross-border transfers, software/service restrictions and any sanctions implications before enabling cloud, AI, mapping, communications or support providers.
- **Release gate:** Written local and relevant international sanctions/export-control advice, provider/bank acceptance, counterparty screening, route approval and data/technology review.

### Iraq

- **Customs:** The Ministry of Finance describes the ASYCUDA modernization project, including electronic declarations, e-manifests, payment, release and integration with government bodies. The Ur Portal describes a service for manifests, bills of lading, declarations, supporting documents, inspection, valuation and release.
- **Access:** The portal indicates that company registration, sector licensing, customs authorization and/or broker authorization may be required. Confirm current prerequisites and availability with the competent authority; do not infer a general public API.
- **Release gate:** Border-office-specific process map, broker authorization, document and HS requirements, customs-system access approval and tested integration agreement.

### GCC — Bahrain, Kuwait, Oman, Qatar, Saudi Arabia and UAE

- **Customs:** GCC common customs law and unified procedures provide a shared framework, but national customs administrations, ports, taxes, exemptions, free zones, permits, restricted goods and operational processes remain country-specific.
- **Data:** Saudi PDPL has implementing and transfer regulations. UAE federal PDPL includes cross-border transfer provisions; free-zone regimes may differ. Bahrain, Kuwait, Oman and Qatar require individual local privacy-law and transfer assessments.
- **Payments:** Confirm local PSP/acquirer license, merchant onboarding, settlement currencies, KYC/KYB, AML, chargeback and payout coverage separately for each country.
- **Release gate:** Country-specific customs, tax, privacy, payments and licensing review; identify exact emirate/free zone or other subnational jurisdiction where relevant.

### Kazakhstan

- **Data localization:** Official legal text describes storage of personal data in a database located in Kazakhstan. Confirm current amendments, scope, exemptions, cross-border access and hosting requirements with local counsel.
- **Transit:** Validate eTIR status and border-pair availability. UNECE's November 2026 update reported Kazakhstan's interconnection was scheduled for late November 2026; do not assume it completed without confirmation.
- **Release gate:** Local data-hosting decision, customs/transport permissions, eTIR/guarantee-chain confirmation and tax/payment review.

### Kyrgyzstan, Tajikistan, Turkmenistan and Uzbekistan

- **Transit:** UNECE reported operational eTIR interconnections in 2026 for Kyrgyzstan, Tajikistan, Turkmenistan and Uzbekistan. The platform must still validate route-specific customs offices, authorized carriers, guarantee chain, national procedures and exceptions.
- **Data and digital services:** Complete separate local assessments for privacy, localization, cybersecurity, electronic documents/signatures, government data access and retention. Do not infer one Central Asian legal regime.
- **Trade and payments:** Confirm customs procedures, permits, FX/payment provider coverage, local invoicing and settlement arrangements per country and contracting entity.
- **Release gate:** Country counsel, route/operator confirmation, data-transfer approval and licensed payment/provider evidence.

## 4. Mandatory product controls

The following controls should be reflected in the product architecture and backlog:

- Country and route capability registry with states: unknown, under_review, approved, restricted or blocked; reviewer, evidence URI, effective date and expiry.
- Counterparty screening checkpoints before onboarding approval, quote acceptance, booking, payment and shipment release.
- Configurable restricted-goods and route rules; never treat an HS code alone as sufficient sanctions or export-control clearance.
- Payment provider registry with country, license, supported currencies, merchant categories, settlement and approval status.
- Country-specific data residency and transfer policy, including processor/subprocessor inventory.
- Document requirement rules keyed by country, route, mode, cargo class, customs procedure and effective date.
- Human approval and audit trail for compliance overrides; no silent bypass.
- Kill switch to suspend a country, route, provider, cargo category or payment rail without deleting historical records.
- Periodic rescreening and legal-source review; retain the exact list/source version used for each decision.

## 5. Approval workflow

1. Product identifies the proposed country, route, customer role, service and data/payment flows.
2. Legal/Compliance performs jurisdiction, sanctions, trade-control and licensing review.
3. Customs Operations validates declarations, documents, brokers, border offices and permits.
4. Privacy/Security approves hosting, data access, transfer, retention and vendors.
5. Finance validates tax, PSP, acquiring, FX, settlement and invoicing.
6. Operations confirms carrier, insurance, support, claims and incident procedures.
7. Product Owner records a written go/no-go decision with scope and expiry.
8. Engineering enables only approved capabilities using country/route/provider flags.

## 6. Evidence and source register

Reviewed 2026-12-31. The sources below are starting points; counsel must confirm current law, applicability and amendments.

| Source | Relevance |
|---|---|
| [OFAC — Iran Sanctions Program](https://ofac.treasury.gov/sanctions-programs-and-country-information/iran-sanctions) | Current US Iran sanctions framework, legal authorities and advisories |
| [OFAC — Notice to Foreign Financial Institutions, 5 October 2026](https://ofac.treasury.gov/media/937091/download) | Recent notice concerning foreign financial institutions conducting business with Iran |
| [Iraq Ministry of Finance — ASYCUDA](https://www.mof.gov.iq/en/asycuda) | Iraqi customs modernization and electronic workflows |
| [Iraq Ur Portal — ASYCUDA customs service](https://ur.gov.iq/index/show-eservice/51048/10041/cat) | Customs declaration, documentation, broker and company prerequisites |
| [UAE ICP — GCC Customs Union](https://icp.gov.ae/en/customs-union-for-gcc/) | GCC common customs framework |
| [Abu Dhabi Customs — GCC Unified Guide](https://www.adcustoms.gov.ae/Policies-and-Regulations/GCC-Unified-Guide-for-Customs-Procedures) | Unified customs procedures and first point of entry |
| [Saudi SDAIA — PDPL guidance](https://dgp.sdaia.gov.sa/wps/portal/pdp/knowledgecenter/details/PDPLCP) | Saudi personal-data processing and international transfer framework |
| [UAE AI Office — Personal Data Protection Law](https://ai.gov.ae/personal-data-protection-law/) | UAE privacy rights and cross-border transfer overview |
| [Kazakhstan government — Personal Data Law](https://www.gov.kz/org/aqmola/documents/details/176880?lang=en) | Kazakhstan personal-data storage rule; confirm current consolidated text |
| [UNECE — eTIR](https://unece.org/transport/etir) | International eTIR system and country interconnection |
| [UNECE — Iran eTIR announcement](https://unece.org/media/transport/TIR/press/390848) | Iran customs-system connection announcement in May 2024 |
| [UNECE — 2024 TIR Working Party report](https://unece.org/sites/default/files/2024-11/ECE-TRANS-WP30-334e_0.pdf) | Notes eTIR National Application in Iran was not activated for daily use at that time |
| [UNECE — Central Asia eTIR update, 12 November 2026](https://etir.org/unece-presents-etir-progress-regional-meeting-national-trade-facilitation-committees-central-asia) | Reported operational connections in four Central Asian countries and planned Kazakhstan connection |
 
## 7. Current approval state

All 13 country entries remain **under review / not approved for production**. No payment rail, customs integration, data-hosting location, route, provider or regulated service is authorized by this register.
