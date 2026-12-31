# Initial Market and Regulatory Capability Matrix

**Status:** Discovery baseline — not legal, tax, customs, sanctions or payment advice  
**Last reviewed:** 2026-12-31  
**Scope:** Iran, Iraq, the six GCC member states, and the five Central Asian states  
**Decision rule:** Inclusion means discovery scope only, not approval to operate, transact, store data or provide regulated services.

## 1. Executive summary

The first commercial discovery perimeter is Iran, Iraq and the GCC, with Central Asia treated as a connected land-corridor expansion area. Build one configurable country capability model, but do not assume one regional legal or operational profile.

- **Iran:** high legal, sanctions, banking, counterparty and shipping due-diligence exposure. No payment, financial institution, carrier or customer relationship should be enabled without jurisdiction-specific legal review and provider approval.
- **Iraq:** customs digitization is progressing through ASYCUDA and the Ur portal. Integration must be adapter-based and confirmed with the competent authority; a published e-service does not imply a public API.
- **GCC:** a common customs framework exists, but country-level tax, permits, free-zone, data, payment and operational requirements remain distinct.
- **Central Asia:** road/rail corridors and TIR/eTIR are important capabilities. eTIR deployment is country- and route-specific; verify live interconnection and guarantee-chain support before promising paperless transit.
- **Payments:** treat local currency, FX, acquiring, settlement and payout as country/provider capabilities. The platform must not hold or transmit customer funds as an unlicensed financial service.
- **Data:** classify personal, commercial, shipment, customs and financial data separately. Country-specific localization and cross-border transfer checks are release gates.

## 2. Country capability matrix

Planning baseline. Language, currency and time zone are configuration defaults; confirm them against current country standards before production. English is a working language for many cross-border interactions but is not assumed to be a legally sufficient customer language.

| Market | Languages to support | Currency | Time zone baseline | Units | Principal transport modes | Discovery / operational notes |
|---|---|---|---|---|---|---|
| Iran | Persian; English; Arabic where required | IRR | Asia/Tehran (UTC+03:30) | Metric; local customs tariff/HS classification | Road, rail, air, sea, multimodal | Sanctions and banking review is a hard gate. UNECE reported Iran connected its customs system to eTIR in May 2024; a later UNECE record states the eTIR National Application was installed but not activated for daily use and Iran intended a tailored domestic system. Do not claim live eTIR availability without route/operator confirmation. |
| Iraq | Arabic, Kurdish; English for international operations | IQD | Asia/Baghdad (UTC+03:00) | Metric; HS classification | Road, rail, air, sea, multimodal | Official Ur portal describes ASYCUDA electronic manifest, bill of lading, declaration, inspection, valuation and release workflows. Confirm registration, broker authorization, document requirements and integration access per border/customs center. |
| Bahrain | Arabic; English | BHD | Asia/Bahrain (UTC+03:00) | Metric; HS classification | Road, sea, air | GCC customs framework applies; confirm national import restrictions, VAT/tax, free-zone and local data requirements. |
| Kuwait | Arabic; English | KWD | Asia/Kuwait (UTC+03:00) | Metric; HS classification | Road, sea, air | GCC customs framework applies; confirm national customs portal, permits, payment rails and privacy requirements. |
| Oman | Arabic; English | OMR | Asia/Muscat (UTC+04:00) | Metric; HS classification | Road, sea, air | GCC customs framework applies; confirm national customs portal, port/land-border workflows, permits and local data requirements. |
| Qatar | Arabic; English | QAR | Asia/Qatar (UTC+03:00) | Metric; HS classification | Road, sea, air | GCC customs framework applies; confirm national customs portal, restricted goods, tax, payments and local data requirements. |
| Saudi Arabia | Arabic; English | SAR | Asia/Riyadh (UTC+03:00) | Metric; HS classification | Road, rail, sea, air | GCC customs framework applies. PDPL and its implementing/transfer regulations apply to personal-data processing, including specified conditions for transfers outside the Kingdom. Confirm ZATCA/customs, tax, permits, payment provider and data-transfer controls. |
| United Arab Emirates | Arabic; English | AED | Asia/Dubai (UTC+04:00) | Metric; HS classification | Road, rail, sea, air | GCC customs framework applies. Federal PDPL includes rules for cross-border personal-data transfer; free zones may have separate regimes. Identify the specific emirate, free zone and controller/processor roles before launch. |
| Kazakhstan | Kazakh, Russian; English for international operations | KZT | Asia/Almaty / Asia/Qostanay (UTC+05:00 baseline after 2024 national time change; validate region) | Metric; HS classification | Road, rail, air; Caspian sea links | Personal-data storage/localization requirements require local hosting and transfer review. UNECE reported eTIR interconnection was planned for late November 2026; verify actual production status and each corridor before claiming availability. |
| Kyrgyzstan | Kyrgyz, Russian; English for international operations | KGS | Asia/Bishkek (UTC+06:00) | Metric; HS classification | Road, rail, air | UNECE reported eTIR interconnection operating in Central Asia in 2026. Confirm the specific border pair, authorized carrier and guarantee chain. |
| Tajikistan | Tajik, Russian; English for international operations | TJS | Asia/Dushanbe (UTC+05:00) | Metric; HS classification | Road, rail, air | UNECE reported eTIR interconnection operating in Central Asia in 2026. Confirm national customs, transit guarantees, border process and data-transfer conditions. |
| Turkmenistan | Turkmen, Russian; English for international operations | TMT | Asia/Ashgabat (UTC+05:00) | Metric; HS classification | Road, rail, air; Caspian sea links | UNECE reported eTIR operations involving Turkmenistan and the Caspian corridor in 2026. Confirm route permissions, carrier eligibility, guarantees and border procedures. |
| Uzbekistan | Uzbek, Russian; English for international operations | UZS | Asia/Tashkent (UTC+05:00) | Metric; HS classification | Road, rail, air | UNECE reported eTIR interconnection operating in Central Asia in 2026. Confirm route-specific use, customs procedures, permits and local data obligations. |

## 3. Regional capability implications

### 3.1 Customs and trade documentation

The canonical data model should support, at minimum:

- Commercial invoice, packing list, certificate of origin, transport document / bill of lading, delivery order, customs declaration and permits/certificates.
- HS code, goods description, origin, customs value, gross/net weight, packages, container, vehicle, seal and consignee/importer identifiers.
- Incoterms version and named place, customs procedure, transit guarantee, border/customs office and broker authorization.
- Country-specific required/conditional/optional document rules with effective dates and source evidence.
- Document versions, issuer, signature/verification status, expiry, access policy and audit trail.

Do not encode country requirements as one static global checklist. Use effective-dated country/route rules and allow a customs broker or authorized operator to confirm the final declaration.

### 3.2 Transport and corridor model

Support road, rail, sea, air and multimodal journeys without assuming every mode is available on every country pair. Model legs, border crossings, transshipment, port/terminal, customs office, carrier, subcontractor, equipment, milestones and exception handling independently.

TIR/eTIR should be an optional transit capability with country, route, customs office, guarantee-chain and carrier eligibility checks. It is not a substitute for import/export declarations, local permits, customs inspection or other legal requirements.

### 3.3 Identity, language, currency and units

- Use ISO 3166-1 country codes, ISO 4217 currency codes, IANA time-zone identifiers and BCP 47 language tags.
- Store monetary amounts as decimal values with explicit currency; never use floating-point arithmetic for financial amounts.
- Store timestamps in UTC and render them using the relevant IANA time zone.
- Store measurement value and unit explicitly; do not assume metric display implies a single customs tariff or conversion rule.
- Keep translated labels separate from canonical domain codes.

### 3.4 Payments and settlement

No payment provider or bank is approved by this discovery document. For each country, record provider legal entity, license, supported merchant/customer types, currencies, acquiring and payout coverage, settlement currency, fees, FX source, chargebacks, refund rules, KYC/KYB, sanctions screening, data location, API availability and contract status.

Until a licensed provider and legal route are approved, OpenLogistics should only record commercial payment instructions/statuses and should not custody funds, execute transfers or represent that settlement is available.

## 4. Initial market sequencing hypothesis

This is a discovery hypothesis, not a launch approval:

1. **Validate first:** one or two narrowly defined Iran–Iraq or GCC trade lanes with named shippers, verified providers, brokers and a complete document checklist. Iran-related counterparties and payment paths require legal approval before any activation.
2. **GCC expansion:** select one country and one corridor at a time; do not treat GCC customs union membership as blanket authorization for every product, service, tax or data flow.
3. **Central Asia corridor validation:** prioritize route pairs with confirmed carrier capacity, border operations and TIR/eTIR guarantee support. Verify Kazakhstan's late-2026 eTIR status before using it as a product promise.
4. **No global launch claim:** country onboarding remains gated by legal, customs, provider, payment, data and support readiness.

## 5. Open questions and required evidence

| ID | Question / unknown | Required owner | Evidence required before go-live |
|---|---|---|---|
| MKT-01 | Which exact pilot origin/destination lanes and cargo classes have committed demand? | Product / Commercial | Named customer interviews, shipment samples, volume and willingness-to-pay evidence |
| MKT-02 | Which legal entity contracts with each shipper, provider and broker? | Legal / Finance | Entity structure, contracts, tax and licensing review |
| MKT-03 | Which customs data can be submitted or retrieved electronically in each target country and border office? | Customs Operations / Integration | Official API/EDI specification, access approval, test credentials and authority/broker confirmation |
| MKT-04 | Which documents and permits are mandatory for each HS code, mode, origin and destination? | Customs Broker / Compliance | Current tariff, regulator guidance and broker sign-off |
| MKT-05 | Which carriers and guarantee chains support TIR/eTIR on the exact route? | Transport Operations | Current UNECE/guarantee-chain confirmation and carrier authorization |
| MKT-06 | What are the permitted payment, acquiring, payout and FX routes for each contracting entity and currency? | Legal / Finance | Written counsel opinion and provider onboarding/contract approval |
| MKT-07 | Where may personal, shipment, customs and financial data be stored and transferred? | Privacy / Security | Country legal matrix, data-flow map, transfer mechanism and hosting decision |
| MKT-08 | Which language, customer support hours and dispute venue are required? | Product / Operations | Customer and partner validation; contract review |
| MKT-09 | What insurance, liability, customs-broker and freight-forwarder licenses are required for each service role? | Legal / Operations | Local counsel and regulator/insurer confirmation |
| MKT-10 | What taxes, invoicing rules and permanent-establishment risks apply to platform fees and commissions? | Tax / Finance | Country tax advice and approved billing model |

## 6. Sources and evidence notes

Sources reviewed on 2026-12-31. They establish selected regulatory or infrastructure facts, not a complete legal opinion:

- [Iraq Ministry of Finance — ASYCUDA project](https://www.mof.gov.iq/en/asycuda): rollout status, electronic customs workflows and integrations.
- [Iraq Ur Portal — ASYCUDA customs service](https://ur.gov.iq/index/show-eservice/51048/10041/cat): manifest, bill of lading, declaration, supporting documents and broker authorization process.
- [UAE Federal Authority — GCC Customs Union](https://icp.gov.ae/en/customs-union-for-gcc/): customs union effective date, common external tariff framework and exemptions.
- [Abu Dhabi Customs — GCC unified customs guide](https://www.adcustoms.gov.ae/Policies-and-Regulations/GCC-Unified-Guide-for-Customs-Procedures): common law and unified procedures at first points of entry.
- [Saudi SDAIA — Personal Data Protection Law guidance](https://dgp.sdaia.gov.sa/wps/portal/pdp/knowledgecenter/details/PDPLCP): PDPL scope and cross-border transfer framework.
- [UAE AI Office — Personal Data Protection Law](https://ai.gov.ae/personal-data-protection-law/): federal privacy rights and cross-border transfer overview.
- [Kazakhstan government — personal data protection](https://www.gov.kz/org/aqmola/documents/details/176880?lang=en): statutory text describing storage of personal data in a database located in Kazakhstan; obtain local counsel's current interpretation.
- [UNECE — eTIR](https://unece.org/transport/etir): eTIR system and interconnection model.
- [UNECE — Iran eTIR interconnection, 10 May 2024](https://unece.org/media/transport/TIR/press/390848): announcement of Iran's customs-system interconnection.
- [UNECE — Working Party report, 2024](https://unece.org/sites/default/files/2024-11/ECE-TRANS-WP30-334e_0.pdf): notes the eTIR National Application was installed in Iran but not activated for daily use at that time.
- [UNECE — Central Asia eTIR status, 12 November 2026](https://etir.org/unece-presents-etir-progress-regional-meeting-national-trade-facilitation-committees-central-asia): reports interconnections for Kyrgyzstan, Tajikistan, Turkmenistan and Uzbekistan and a planned Kazakhstan connection for late November 2026.
- [OFAC — Iran Sanctions Program](https://ofac.treasury.gov/sanctions-programs-and-country-information/iran-sanctions): current US sanctions framework and advisories. Applicability depends on persons, entities, goods, services, jurisdictions and transaction nexus; obtain qualified counsel.

## 7. Decision status

- Market coverage: **discovery scope only**.
- Legal/regulatory clearance: **not approved**.
- Customs integration: **not approved**; country/office access evidence required.
- Payments and settlement: **not approved**; licensed provider and legal review required.
- Data hosting/transfers: **not approved**; country-specific assessment required.
- Production operation: **not authorized by this document**.


## 6. Country review ownership and evidence checklist

The following assignments are role-based placeholders until named people are assigned. Every row remains open and requires review before launch.

| Market | Open question / go-live blocker | Owner role | Minimum evidence to close | Review date |
|---|---|---|---|---|
| Iran | Sanctions applicability, bank/provider eligibility, customs/eTIR live status, data and technology transfer | Legal / Sanctions Compliance + Customs Operations | Written transaction-specific counsel opinion; provider acceptance; current counterparty and route screening; customs/guarantee-chain confirmation; data-flow approval | 2026-12-31 baseline; recheck before every pilot |
| Iraq | ASYCUDA access, authorized broker, required documents and border-center readiness | Customs Operations / Integration | Current authority/broker process; access authorization; API/EDI specification or approved manual process; test evidence by customs center | 2026-12-31 baseline; review before pilot |
| Bahrain | National customs, tax, privacy, PSP coverage and permits | GCC Market Lead / Local Counsel | Current customs/tax guidance, privacy assessment, licensed PSP coverage and named broker/carrier evidence | 2026-12-31 baseline; before country activation |
| Kuwait | National customs, tax, privacy, PSP coverage and permits | GCC Market Lead / Local Counsel | Current customs/tax guidance, privacy assessment, licensed PSP coverage and named broker/carrier evidence | 2026-12-31 baseline; before country activation |
| Oman | Port/land-border workflows, customs, tax, privacy and PSP coverage | GCC Market Lead / Local Counsel | Current customs/port guidance, privacy assessment, licensed PSP coverage and named broker/carrier evidence | 2026-12-31 baseline; before country activation |
| Qatar | National customs, tax, privacy, PSP coverage and permits | GCC Market Lead / Local Counsel | Current customs/tax guidance, privacy assessment, licensed PSP coverage and named broker/carrier evidence | 2026-12-31 baseline; before country activation |
| Saudi Arabia | ZATCA customs/tax requirements, PDPL transfer mechanism, PSP and licensing | GCC Market Lead / Saudi Counsel / Privacy | Current ZATCA guidance; PDPL and transfer assessment; provider license/contract; broker and carrier evidence | 2026-12-31 baseline; before country activation |
| UAE | Emirate/free-zone selection, customs, federal/free-zone privacy regime and PSP coverage | GCC Market Lead / UAE Counsel / Privacy | Identified emirate and free zone; applicable customs and privacy rules; data transfer assessment; provider license/contract | 2026-12-31 baseline; before country activation |
| Kazakhstan | Data localization, customs/transport permissions and actual eTIR readiness | Central Asia Market Lead / Kazakhstan Counsel | Hosting/data assessment; current customs and route permission; written eTIR/guarantee-chain confirmation | 2026-12-31 baseline; recheck eTIR status before pilot |
| Kyrgyzstan | Route-specific eTIR use, customs/broker process, data and payment rules | Central Asia Market Lead / Local Counsel | Customs-office and guarantee-chain confirmation; carrier authorization; data and payment review | 2026-12-31 baseline; before route activation |
| Tajikistan | Route-specific eTIR use, customs/broker process, data and payment rules | Central Asia Market Lead / Local Counsel | Customs-office and guarantee-chain confirmation; carrier authorization; data and payment review | 2026-12-31 baseline; before route activation |
| Turkmenistan | Transit permissions, Caspian/land route rules, customs, guarantees and local service restrictions | Central Asia Market Lead / Local Counsel | Written route/permit confirmation; carrier and guarantee-chain approval; customs and data review | 2026-12-31 baseline; before route activation |
| Uzbekistan | Route-specific eTIR use, customs/broker process, data and payment rules | Central Asia Market Lead / Local Counsel | Customs-office and guarantee-chain confirmation; carrier authorization; data and payment review | 2026-12-31 baseline; before route activation |

## 7. Source evidence by market

- **Iran:** [UNECE eTIR connection announcement](https://unece.org/media/transport/TIR/press/390848) and [UNECE 2024 Working Party report](https://unece.org/sites/default/files/2024-11/ECE-TRANS-WP30-334e_0.pdf); [OFAC Iran sanctions program](https://ofac.treasury.gov/sanctions-programs-and-country-information/iran-sanctions).
- **Iraq:** [Ministry of Finance ASYCUDA project](https://www.mof.gov.iq/en/asycuda) and [Ur Portal ASYCUDA service](https://ur.gov.iq/index/show-eservice/51048/10041/cat).
- **Bahrain, Kuwait, Oman, Qatar, Saudi Arabia and UAE:** [GCC Customs Union](https://icp.gov.ae/en/customs-union-for-gcc/) and [GCC Unified Guide](https://www.adcustoms.gov.ae/Policies-and-Regulations/GCC-Unified-Guide-for-Customs-Procedures); Saudi [SDAIA PDPL guidance](https://dgp.sdaia.gov.sa/wps/portal/pdp/knowledgecenter/details/PDPLCP); UAE [Personal Data Protection Law overview](https://ai.gov.ae/personal-data-protection-law/).
- **Kazakhstan:** [Government legal text on personal-data storage](https://www.gov.kz/org/aqmola/documents/details/176880?lang=en) and [UNECE Central Asia eTIR update](https://etir.org/unece-presents-etir-progress-regional-meeting-national-trade-facilitation-committees-central-asia).
- **Kyrgyzstan, Tajikistan, Turkmenistan and Uzbekistan:** [UNECE Central Asia eTIR update, 12 November 2026](https://etir.org/unece-presents-etir-progress-regional-meeting-national-trade-facilitation-committees-central-asia); validate country-specific customs, data and payment rules separately.

## 8. Decision status

- Market coverage: **discovery scope only**.
- Legal/regulatory clearance: **not approved**.
- Customs integration: **not approved**; country/office access evidence required.
- Payments and settlement: **not approved**; licensed provider and legal review required.
- Data hosting/transfers: **not approved**; country-specific assessment required.
- Production operation: **not authorized by this document**.
