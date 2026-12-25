# CR-IS-CAT-03C: Initial standards-to-catalogue mapping register

| Field | Value |
|---|---|
| Parent CR | CR-IS-CAT-03C |
| Catalogue baseline | `ff60035f8e3315f25e4b84588d3cfe8c591e4256` |
| Source snapshot | Domain indexes read at the baseline commit |
| Status | Initial mapping; exact edition and clause pins remain open |
| Author | Emmanuel A. Otchere |
| Date | 2026-12-25 |

## 1. Purpose and interpretation

This register records the first standards-to-catalogue alignment pass against the CR-03B baseline. It is deliberately conservative. A record-name match is a starting point; final mapping requires inspection of the source specification and the complete catalogue record, including its definition, parent, relationships and evidence.

The register does not claim standards conformance of an existing record, prove vendor implementation, or authorise entity admission. The exact specification edition/release, clause/section and retrieval date must be pinned before a row is accepted as final. Vendor implementation corroboration is reserved for CR-03D.

Mapping outcomes in this initial register are provisional:
- **Direct candidate:** apparent responsibility correspondence; semantic and clause review remains required.
- **Broader candidate:** existing parent or platform may encompass the construct.
- **Partial candidate:** only part of the construct appears represented.
- **No identified record:** no matching record was identified in the relevant baseline indexes during this pass; this is not proof of absence.
- **Classification review:** an existing record's concrete type or boundary requires scrutiny.

## 2. Mobile network and 3GPP mapping

The 3GPP specification families below are the starting points. The exact release and edition must be captured from the official 3GPP specification archive when the detailed clause-level review is completed.

| Standards source / construct | Baseline catalogue record | Domain / type / level | Initial outcome | Required review |
|---|---|---|---|---|
| TS 23.501: 5G System architecture | `dea:information-system-component-mobile-core-network-epc-5gc` | Core Operations / ApplicationComponent / F0 | Broader candidate | Determine whether the parent record explicitly covers 5GC and EPC boundaries or conflates generations |
| TS 23.502: AMF responsibility | `dea:information-system-component-access-and-mobility-management-function-amf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Compare AMF responsibility and parent decomposition with exact TS 23.501/23.502 clauses |
| TS 23.502: SMF responsibility | `dea:information-system-component-session-management-function-smf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Confirm session-management implementation boundary and parent |
| TS 23.501: UPF responsibility | `dea:information-system-component-user-plane-function-upf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Confirm user-plane implementation boundary; distinguish network function from interface |
| TS 23.501: NRF responsibility | `dea:information-system-component-network-repository-function-nrf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Confirm repository/discovery responsibility and implementation boundary |
| TS 23.501 and TS 23.503: PCF responsibility | `dea:information-system-component-policy-control-function-pcf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Separate policy control from policy rules and SBI service operations |
| TS 23.501: UDM responsibility | `dea:information-system-component-unified-data-management-udm-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Distinguish UDM from UDR data repository responsibilities |
| TS 23.501: UDR responsibility | `dea:information-system-component-unified-data-repository-udr-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Inspect data repository scope and relation to UDM |
| TS 23.501: AUSF responsibility | `dea:information-system-component-authentication-server-function-ausf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Confirm authentication responsibility; distinguish security function from generic IAM |
| TS 23.501: NEF responsibility | `dea:information-system-component-network-exposure-function-nef-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Separate exposure function implementation from APIs and external service contracts |
| TS 23.501: NSSF responsibility | `dea:information-system-component-network-slice-selection-function-nssf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Confirm slice-selection responsibility and avoid conflation with slice management/orchestration |
| TS 23.501: CHF responsibility | `dea:information-system-component-charging-function-chf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Distinguish 5GC charging function from BSS mediation, billing and payment processing |
| TS 23.203: EPC PCC / PCRF | `dea:information-system-component-policy-and-charging-rules-function-pcrf-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Verify EPC-specific scope and avoid conflating PCRF with 5GC PCF |
| TS 23.203 and TS 32-series: charging architecture | `dea:information-system-component-mobile-core-network-epc-5gc-charging-function`; `dea:information-system-component-mobile-core-network-epc-5gc-charging-function-online-charging-component` | Core Operations / ApplicationComponent / F1-F2 | Broader/partial candidate | Determine whether online charging, CHF and charging data functions are correctly separated |
| TS 32-series: charging data and mediation boundary | `dea:information-system-component-telecom-business-support-system-bss-mediation-charging`; `dea:information-system-component-telecom-business-support-system-bss-mediation-charging-mediation-component` | Core Operations / ApplicationComponent / F1-F2 | Partial candidate | Separate network charging generation, charging data collection, mediation and BSS rating/billing |
| TS 29-series: SBI specifications | No separate APC asserted | N/A | Not an APC construct by default | SBI APIs, service operations and interface specifications must not be admitted as components merely because a network function exposes them |
| O-RAN architecture: O-RU, O-DU, O-CU, RIC and related constructs | No record match established in this initial pass | N/A | No identified record / classification review | Search all baseline records and determine which are software components, hardware/infrastructure, interfaces or services |

**Mobile finding:** The baseline already contains named APC records for a significant set of 5GC functions, including AMF, SMF, UPF, NRF, PCF, UDM, UDR, AUSF, NEF, NSSF and CHF, as well as EPC PCRF. This materially changes the initial gap hypothesis: CR-03C must validate these existing mappings and their semantic boundaries before any new mobile-core candidate is considered. The existence of an APC record with a 3GPP-like name is not proof of standards conformance or a qualifying vendor implementation.

The domain index does not show separate APC records for every 3GPP construct. That is not a gap conclusion. The detailed review must inspect the complete index and records and distinguish non-APC constructs, parent-level coverage and true omissions.

## 3. Payment networks and processing

The following existing records were identified in the Core Operations baseline. Applicable standards include EMVCo specifications, CPMI publications, ISO 20022 and PCI SSC standards within their respective scopes. Exact specification identifiers and editions must be added before final acceptance.

| Standards / construct family | Baseline catalogue record | Domain / type / level | Initial outcome | Required review |
|---|---|---|---|---|
| Card payment network and scheme processing | `dea:information-system-component-card-payment-network` | Core Operations / ApplicationComponent / F0 | Broader candidate | Distinguish scheme/network institution, network operating system and software implementation platform |
| Card authorisation, clearing and settlement | `dea:information-system-component-card-payment-network-authorization-clearing-settlement` | Core Operations / ApplicationComponent / F1 | Broader candidate | Separate authorisation, clearing and settlement system boundaries |
| Card authorisation implementation | `dea:information-system-component-card-payment-network-authorization-clearing-settlement-auth-component` | Core Operations / ApplicationComponent / F2 | Partial candidate | Determine whether Auth Component is sufficiently specific and whether it conflates authorisation with broader processing |
| Payment processing platform | `dea:information-system-component-payment-processing-platform` | Core Operations / ApplicationComponent / F0 | Broader candidate | Compare scheme, issuer, acquirer, processor and orchestration boundaries |
| Checkout and wallet | `dea:information-system-component-payment-processing-platform-checkout-wallet` | Core Operations / ApplicationComponent / F1 | Partial candidate | Checkout and wallet may be distinct systems; inspect component definition and decomposition |
| Payment tokenisation | `dea:information-system-component-payment-processing-platform-payments-tokenization-component` | Core Operations / ApplicationComponent / F2 | Direct candidate | Compare with EMV payment tokenisation scope; distinguish token service from token data and protocol |
| Core banking payments and financial messaging | `dea:information-system-component-core-banking-system-payments-financial-messaging` | Core Operations / ApplicationComponent / F1 | Partial candidate | Separate payment execution from messaging and format processing |
| SEPA | `dea:information-system-component-core-banking-system-payments-financial-messaging-sepa-component` | Core Operations / ApplicationComponent / F2 | Classification review | SEPA is a scheme/area and rule framework; determine what implementation responsibility this record actually represents |
| ERP payment execution and formats | `dea:information-system-component-enterprise-resource-planning-erp-system-financial-accounting-payment-engine-component`; `dea:information-system-component-enterprise-resource-planning-erp-system-financial-accounting-payment-format-component` | Core Operations / ApplicationComponent / F2 | Partial candidate | Distinguish enterprise payment initiation and file/message generation from payment network processing |
| Instant payment / account-to-account infrastructure | No distinct record match established in this pass | N/A | No identified record | Search for scheme, clearing and settlement systems under alternate names before recording a gap |

**Payment finding:** Existing records provide meaningful coverage signals for card networks, processing platforms, authorisation, tokenisation, core banking and enterprise payment execution. They do not yet establish complete issuer/acquirer, switching, instant-payment, clearing or settlement system coverage. The key task is boundary resolution, not adding more generic payment components.

PCI SSC evidence is limited to security requirements and controls. It must not be used as the source of a payment-system taxonomy.

## 4. Financial-market infrastructure and financial messaging

Relevant authority families include CPMI and IOSCO publications, FIX specifications, ISDA materials, ISO 20022 and SWIFT standards. Their scopes differ: principles and regulatory guidance, trading protocols, derivatives models, message definitions and messaging-network services must not be conflated.

| Standards / construct family | Baseline catalogue record | Domain / type / level | Initial outcome | Required review |
|---|---|---|---|---|
| Financial messaging network | `dea:information-system-component-financial-messaging-network` | Partner Integration / IntegrationComponent / F0 | Classification review | It is explicitly an IntegrationComponent, not an APC; assess its responsibility against the metamodel and avoid forced reclassification |
| Financial messaging connectivity | `dea:information-system-component-financial-messaging-network-messaging-connectivity` | Partner Integration / IntegrationComponent / F1 | Classification review | Distinguish network connectivity, message processing, standards management and payment execution |
| Financial messaging standards component | `dea:information-system-component-financial-messaging-network-messaging-connectivity-standards-component` | Partner Integration / IntegrationComponent / F2 | Not an APC construct by default | Standards and message definitions are not application components; inspect what implementation responsibility the record asserts |
| Energy trading and scheduling | `dea:information-system-component-energy-trading-scheduling-component` | Core Operations / ApplicationComponent / F3 | Narrower candidate, domain-specific | Energy trading is not evidence of securities trading, exchange or capital-markets coverage |
| ERP financial settlement | `dea:information-system-component-enterprise-resource-planning-erp-system-financial-accounting-settlement-component` | Core Operations / ApplicationComponent / F2 | Partial candidate | Enterprise accounting settlement is not equivalent to securities settlement, CCP clearing or payment-system settlement |
| Trading venue / exchange platform | No distinct record match established in this pass | N/A | No identified record | Search for exchange, venue, order book and matching engine concepts |
| Order and execution management | No distinct capital-markets record match established in this pass | N/A | No identified record | Distinguish capital-markets OMS/EMS from generic enterprise order management |
| Market data platform | No distinct record match established in this pass | N/A | No identified record | Search for market data feed, normalisation, distribution and reference data systems |
| CCP, clearing and securities settlement | No distinct record match established in this pass | N/A | No identified record | Search beyond generic settlement and claims clearinghouse terms |
| Custody and collateral systems | No distinct record match established in this pass | N/A | No identified record | Search for custody, securities servicing, collateral management and optimisation systems |

**Financial-market finding:** The initial index scan identifies financial messaging as an IntegrationComponent and identifies energy trading and enterprise settlement records, but no distinct securities-market infrastructure APC was established in this pass. This is the strongest discovery lead for CR-03D, subject to a complete semantic search of all baseline records. It is not yet a confirmed gap.

## 5. Digital commerce

Relevant sources include W3C web/payment specifications, GS1 product and supply-chain standards, OASIS UBL and UN/CEFACT trade data. These sources provide semantics, identifiers, documents and interface context; vendor-system evidence remains necessary to establish implementation boundaries.

| Standards / construct family | Baseline catalogue record | Domain / type / level | Initial outcome | Required review |
|---|---|---|---|---|
| E-commerce platform | `dea:information-system-component-e-commerce-platform` | Customer Experience / ApplicationComponent / F0 | Broader candidate | Determine system boundary and platform responsibilities |
| Commerce and orders | `dea:information-system-component-e-commerce-platform-commerce-orders` | Customer Experience / ApplicationComponent / F1 | Broader candidate | Compare product, order, cart and checkout responsibilities |
| Product catalogue | `dea:information-system-component-e-commerce-platform-commerce-orders-catalog-component` | Customer Experience / ApplicationComponent / F2 | Direct candidate | Compare GS1 product identification and product data standards without equating identifiers with a catalogue system |
| Composable Commerce API | `dea:information-system-component-e-commerce-platform-composable-commerce-api` | Customer Experience / ApplicationComponent / F1 | Classification review | Determine whether it is an implementation component, an API contract, an Integration Interface or an Information System Service |
| Projection component | `dea:information-system-component-e-commerce-platform-composable-commerce-api-projection-component` | Customer Experience / ApplicationComponent / F2 | Classification review | Inspect whether this is a software component or an implementation detail of an API projection pattern |

**Commerce finding:** The baseline includes an e-commerce platform, commerce/order grouping, catalogue component and a Composable Commerce API declared as an APC. The latter classification must be reviewed directly against the metamodel and record content. W3C, GS1, UBL and UN/CEFACT constructs must not be translated mechanically into component records.

## 6. Enterprise system coverage

The baseline contains enterprise platform families including ERP, CRM, core banking, claims management, EHR, IAM, ITSM, data warehousing and supply-chain visibility. The standards sources listed in the parent CR provide architecture and control context, not a complete enterprise application taxonomy.

The initial review therefore records enterprise coverage as **broad baseline presence; standards mapping not yet granular**. Detailed mappings should be restricted to standards that actually define the relevant system or subsystem boundary. A general security, architecture or modelling standard cannot prove the existence or completeness of an ERP, CRM, HR, procurement or supply-chain component family.

## 7. Priority findings and CR-03D vendor research leads

| Priority | Finding | Why it matters | CR-03D research lead |
|---|---|---|---|
| P1 | Capital-markets system families are not yet represented by a distinct mapped APC in this first pass | Existing energy trading, financial messaging and generic settlement are not equivalent to securities-market infrastructure | Exchange/trading venue, OMS/EMS, market data, CCP/clearing, securities settlement, custody and collateral platforms |
| P1 | 3GPP 5GC function records already exist for many named functions | Avoid duplicate admission and validate semantic correspondence first | Ericsson, Nokia, Samsung Networks and other independent mobile network system providers |
| P1 | Payment records cover several broad system and processing concepts | Resolve scheme, issuer, acquirer, processor and orchestration boundaries | Visa, Mastercard, FIS, Fiserv, ACI Worldwide, Worldline and Adyen; compare genuinely distinct systems |
| P2 | Financial messaging is classified as IntegrationComponent | Messaging network and connectivity are not automatically APCs | SWIFT and independent financial messaging / integration platform implementations, with classification held separate |
| P2 | Composable Commerce API is classified as ApplicationComponent | Risk of API/interface/service versus implementation component conflation | Shopify, Adobe Commerce, Salesforce Commerce Cloud, commercetools and SAP Commerce Cloud |
| P2 | Telecom network charging and BSS mediation/charging both exist | Similar labels may hide distinct charging data and business processing responsibilities | Ericsson, Nokia, Huawei, Amdocs and other independent network/BSS implementations |

Vendor names are research leads only. No three-vendor corroboration is claimed in this register. CR-03D must establish the exact product/system, version, architecture evidence and comparable implementation responsibility for each candidate.

## 8. Open work required before CR-03C completion

1. Inspect complete record files for every mapped canonical ID, including definitions, parentage, relationships, evidence and conformance state.
2. Retrieve the exact applicable 3GPP release and edition for each specification cited; add clause, section, figure or table references.
3. Complete the O-RAN mapping against the entire baseline, separating software, hardware/infrastructure and interface constructs.
4. Complete semantic searches across all ten indexes for financial-market terms and synonyms before confirming any absence.
5. Resolve the scope and classification of Financial Messaging Network and Composable Commerce API without reclassifying them in this CR.
6. Inspect the payment network and processing records for overlap among authorisation, clearing, settlement, payment execution and tokenisation.
7. Pin the relevant CPMI, IOSCO, FIX, ISDA, ISO 20022, SWIFT, EMVCo, W3C, GS1, OASIS and UN/CEFACT publication identifiers and editions.
8. Record source retrieval dates and immutable references.
9. Generate the final mapping and gap register with explicit confidence and limitations.

## 9. Governance

This register is a research artefact under CR-IS-CAT-03C. It does not change entity records, IDs, types, names, lifecycle, taxonomy or schema. Any correction or admission requires a separate governed CR with evidence and impact analysis.

TM Forum and TM Forum-derived sources are excluded. No source claim may depend on them.

---

End of initial CR-IS-CAT-03C mapping register.
