# CR-IS-CAT-03C Completion: Standards Mapping and Baseline Evidence Register

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03C-COMPLETION |
| **Issue** | #24 |
| **Catalogue baseline** | `ff60035f8e3315f25e4b84588d3cfe8c591e4256` |
| **Initial mapping merge** | `283f3a2d3a7c2e2fe92d2423238aed2c5eb0e983` |
| **Retrieval date** | 2026-12-28 |
| **Status** | Research evidence register |

## 1. Evidence rules

- All catalogue identifiers and paths below refer to the CR-03B immutable baseline.
- The CR-03C initial mapping is retained as a prior research artefact, not treated as final.
- Official standards are evidence of architecture, system categories, functions, protocols, message models and interfaces only within their stated scope.
- A standard does not prove that a named catalogue record is a conformant implementation.
- A no-match is not a confirmed gap.
- No TM Forum or TM Forum-derived source is used.
- No catalogue entity is added, renamed, reclassified or changed by this register.

## 2. Baseline index scan

The following ten indexes were fetched at commit `ff60035f8e3315f25e4b84588d3cfe8c591e4256` and searched using domain synonyms and canonical names:

| Domain | Index path | Search families |
|---|---|---|
| AI Native | `entities/v1-alpha/components/ai-native/index.yaml` | RAN analytics, intelligent controller, AI platform |
| Core Operations | `entities/v1-alpha/components/core-operations/index.yaml` | mobile core, EPC, 5GC, network functions, payment, card, banking, trading, order, ERP, claims, settlement |
| Customer Experience | `entities/v1-alpha/components/customer-experience/index.yaml` | commerce, e-commerce, catalogue, orders, API, product |
| Data and Analytics | `entities/v1-alpha/components/data-and-analytics/index.yaml` | Near-RT RIC, Non-RT RIC, RAN, market data, warehouse, analytics |
| Development Platform | `entities/v1-alpha/components/development-platform/index.yaml` | platform and infrastructure terms |
| Employee Experience | `entities/v1-alpha/components/employee-experience/index.yaml` | ITSM, HR, employee, service management |
| Integration | `entities/v1-alpha/components/integration/index.yaml` | interface, integration, protocol, messaging |
| Observability | `entities/v1-alpha/components/observability/index.yaml` | telemetry and monitoring terms |
| Partner Integration | `entities/v1-alpha/components/partner-integration/index.yaml` | financial messaging, clearinghouse, supply chain |
| Security | `entities/v1-alpha/components/security/index.yaml` | IAM, identity, authentication |

The search families included: mobile core, EPC, 5GC, AMF, SMF, UPF, NRF, PCF, UDM, UDR, AUSF, NEF, NSSF, CHF, PCRF, RAN, O-RAN, Near-RT RIC, Non-RT RIC, O-CU, O-DU, O-RU, exchange, trading venue, order book, matching engine, OMS, EMS, market data, reference data, CCP, central counterparty, clearing, CSD, securities settlement, custody, collateral, trade repository, financial messaging, card payment, payment processor, issuer, acquirer, switch, instant payment, A2A, tokenisation, SEPA, e-commerce, composable commerce, API, catalogue, inventory, ERP, CRM, banking, EHR, claims, IAM, ITSM, data warehouse, procurement, HR and supply chain.

This is a reproducible index search description, not a claim that every lexical synonym captures every semantic equivalent. Record-level review was then performed for the key matches listed below.

## 3. Record inspection register

| Record family | Canonical identifier | Inspected files | Key evidence |
|---|---|---|---|
| Mobile Core Network | `dea:information-system-component-mobile-core-network-epc-5gc` | `entities/v1-alpha/components/core-operations/components/information-system-component-mobile-core-network-epc-5gc/component.yaml`; matching README | F0 ApplicationComponent; contains charging, mobility/session, policy and subscriber-data groups; README describes vendor-neutral EPC/5GC system class. |
| AMF | `dea:information-system-component-access-and-mobility-management-function-amf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-access-and-mobility-management-function-amf-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| SMF | `dea:information-system-component-session-management-function-smf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-session-management-function-smf-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| UPF | `dea:information-system-component-user-plane-function-upf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-user-plane-function-upf-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| NRF | `dea:information-system-component-network-repository-function-nrf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-network-repository-function-nrf-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| PCF | `dea:information-system-component-policy-control-function-pcf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-policy-control-function-pcf-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| UDM | `dea:information-system-component-unified-data-management-udm-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-unified-data-management-udm-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| UDR | `dea:information-system-component-unified-data-repository-udr-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-unified-data-repository-udr-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| AUSF | `dea:information-system-component-authentication-server-function-ausf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-authentication-server-function-ausf-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| NEF | `dea:information-system-component-network-exposure-function-nef-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-network-exposure-function-nef-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| NSSF | `dea:information-system-component-network-slice-selection-function-nssf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-network-slice-selection-function-nssf-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| CHF | `dea:information-system-component-charging-function-chf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-charging-function-chf-component/component.yaml` and README | Active F2 ApplicationComponent; apc facet. |
| PCRF | `dea:information-system-component-policy-and-charging-rules-function-pcrf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-policy-and-charging-rules-function-pcrf-component/component.yaml` and README | Active F2 ApplicationComponent. README cites TS 23.401 and lists Ericsson EPC, Nokia EPC, Huawei CloudEPC and Mavenir EPC. Dedicated TS 23.203 PCC source edition is not pinned here. |
| Near-RT RIC | `dea:information-system-component-near-real-time-ran-intelligent-controller-near-rt-ric-compon` | `entities/v1-alpha/components/data-and-analytics/components/dea:information-system-component-near-real-time-ran-intelligent-controller-near-rt-ric-compon/component.yaml`; matching README | Active F2 ApplicationComponent, but `component_kind: data`; README calls it telco network-function archetype. |
| Non-RT RIC | `dea:information-system-component-non-real-time-ran-intelligent-controller-non-rt-ric-componen` | `entities/v1-alpha/components/data-and-analytics/components/dea:information-system-component-non-real-time-ran-intelligent-controller-non-rt-ric-componen/component.yaml`; matching README | Active F2 ApplicationComponent, but `component_kind: data`; README calls it telco network-function archetype. |
| Card Payment Network | `dea:information-system-component-card-payment-network` | `entities/v1-alpha/components/core-operations/components/information-system-component-card-payment-network/component.yaml`; matching README | F0 APC; contains one F1 Authorization, Clearing & Settlement group. |
| Card Authorization, Clearing & Settlement | `dea:information-system-component-card-payment-network-authorization-clearing-settlement` | `entities/v1-alpha/components/core-operations/components/information-system-component-card-payment-network-authorization-clearing-settlement/component.yaml` and README | F1 APC group; only child is Auth Component. |
| Card Auth Component | `dea:information-system-component-card-payment-network-authorization-clearing-settlement-auth-component` | `entities/v1-alpha/components/core-operations/components/information-system-component-card-payment-network-authorization-clearing-settlement-auth-component/component.yaml` and README | F2 APC composite with seven F3 atomic children. |
| Payment Processing Platform | `dea:information-system-component-payment-processing-platform` | `entities/v1-alpha/components/core-operations/components/information-system-component-payment-processing-platform/component.yaml`; matching README | F0 APC; contains checkout/wallet, payments and subscription/billing/payouts groups. |
| Core Banking Payments & Financial Messaging | `dea:information-system-component-core-banking-system-payments-financial-messaging` | `entities/v1-alpha/components/core-operations/components/information-system-component-core-banking-system-payments-financial-messaging/component.yaml` and README | F1 APC component group; only child is SEPA Component. |
| Financial Messaging Network | `dea:information-system-component-financial-messaging-network` | `entities/v1-alpha/components/partner-integration/components/information-system-component-financial-messaging-network/component.yaml`; matching README | F0 IntegrationComponent/igc; README text calls it generic application system, creating a wording inconsistency. |
| Financial Messaging Connectivity | `dea:information-system-component-financial-messaging-network-messaging-connectivity` | `entities/v1-alpha/components/partner-integration/components/information-system-component-financial-messaging-network-messaging-connectivity/component.yaml` and README | F1 IntegrationComponent/igc. |
| Financial Messaging Standards Component | `dea:information-system-component-financial-messaging-network-messaging-connectivity-standards-component` | `entities/v1-alpha/components/partner-integration/components/information-system-component-financial-messaging-network-messaging-connectivity-standards-component/component.yaml` and README | F2 IntegrationComponent/igc; message standards are not APCs. |
| Order Management System | `dea:information-system-component-order-management-system` | `entities/v1-alpha/components/core-operations/components/information-system-component-order-management-system/component.yaml`; matching README | F2 APC. README scope is order capture, orchestration, fulfilment and acknowledgement, not securities OMS/EMS. |
| Composable Commerce API | `dea:information-system-component-e-commerce-platform-composable-commerce-api` | `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-composable-commerce-api/component.yaml`; matching README | F1 APC component group under E-Commerce Platform. Definition says it realizes API behaviour; it is not itself described as an API contract. |
| Composable Commerce API Projection Component | `dea:information-system-component-e-commerce-platform-composable-commerce-api-projection-component` | `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-composable-commerce-api-projection-component/component.yaml` and README | F2 APC composite; six F3 atomic descendants. |
| Mobile Core Charging Function group | `dea:information-system-component-mobile-core-network-epc-5gc-charging-function` | `entities/v1-alpha/components/core-operations/components/information-system-component-mobile-core-network-epc-5gc-charging-function/component.yaml` and README | Active F1 APC group under Mobile Core Network; required child is Online Charging Component. |
| Online Charging Component | `dea:information-system-component-mobile-core-network-epc-5gc-charging-function-online-charging-component` | `entities/v1-alpha/components/core-operations/components/information-system-component-mobile-core-network-epc-5gc-charging-function-online-charging-component/component.yaml` and README | Active F2 APC composite under Charging Function group. |
| BSS Mediation & Charging group | `dea:information-system-component-telecom-business-support-system-bss-mediation-charging` | `entities/v1-alpha/components/core-operations/components/information-system-component-telecom-business-support-system-bss-mediation-charging/component.yaml` and README | Active F1 APC group under Telecom BSS. |
| BSS Mediation Component | `dea:information-system-component-telecom-business-support-system-bss-mediation-charging-mediation-component` | `entities/v1-alpha/components/core-operations/components/information-system-component-telecom-business-support-system-bss-mediation-charging-mediation-component/component.yaml` and README | Active F2 APC composite under BSS Mediation & Charging. |
| Payment Tokenization Component | `dea:information-system-component-payment-processing-platform-payments-tokenization-component` | `entities/v1-alpha/components/core-operations/components/information-system-component-payment-processing-platform-payments-tokenization-component/component.yaml` and README | Active F2 APC composite under Payment Processing Platform Payments group. |
| SEPA Component | `dea:information-system-component-core-banking-system-payments-financial-messaging-sepa-component` | `entities/v1-alpha/components/core-operations/components/information-system-component-core-banking-system-payments-financial-messaging-sepa-component/component.yaml` and README | Active F2 APC composite under Core Banking Payments & Financial Messaging. Its definition describes a component implementing functions allocated to SEPA behaviour; it does not itself prove that SEPA as a scheme is a system. |
| ERP Payment Engine Component | `dea:information-system-component-enterprise-resource-planning-erp-system-financial-accounting-payment-engine-component` | `entities/v1-alpha/components/core-operations/components/information-system-component-enterprise-resource-planning-erp-system-financial-accounting-payment-engine-component/component.yaml` and README | Active F2 APC composite under ERP Financial Accounting. |
| ERP Payment Format Component | `dea:information-system-component-enterprise-resource-planning-erp-system-financial-accounting-payment-format-component` | `entities/v1-alpha/components/core-operations/components/information-system-component-enterprise-resource-planning-erp-system-financial-accounting-payment-format-component/component.yaml` and README | Active F2 APC composite under ERP Financial Accounting. Distinct from payment execution and network processing. |
| ERP Settlement Component | `dea:information-system-component-enterprise-resource-planning-erp-system-financial-accounting-settlement-component` | `entities/v1-alpha/components/core-operations/components/information-system-component-enterprise-resource-planning-erp-system-financial-accounting-settlement-component/component.yaml` and README | Active F2 APC composite under ERP Financial Accounting. Enterprise accounting settlement is not securities settlement. |
| Energy Trading & Scheduling Component | `dea:information-system-component-energy-trading-scheduling-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-energy-trading-scheduling-component/component.yaml` and README | Active F3 APC, utilities industry archetype. Not a securities exchange or trading venue. |
| Commerce & Orders group | `dea:information-system-component-e-commerce-platform-commerce-orders` | `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-commerce-orders/component.yaml` and README | Active F1 APC group under E-Commerce Platform. |
| Commerce Catalogue Component | `dea:information-system-component-e-commerce-platform-commerce-orders-catalog-component` | `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-commerce-orders-catalog-component/component.yaml` and README | Active F2 APC composite under Commerce & Orders. |
| Claims Clearinghouse | `dea:information-system-component-claims-clearinghouse-component` | `entities/v1-alpha/components/partner-integration/components/dea:information-system-component-claims-clearinghouse-component/component.yaml`; matching README | F3 APC; explicitly healthcare claims clearinghouse, not financial-market CCP. |

## 4. Exact source pins and claim boundaries

| Source ID | Exact version/status | Source URL | Relevant section or construct | What it supports | What it does not support |
|---|---|---|---|---|---|
| 3GPP-23501 | TS 23.501 V18.12.0, Rel-18 | https://www.etsi.org/deliver/etsi_ts/123500_123599/123501/18.12.00_60/ts_123501v181200p.pdf | Clause 6, 5GS architecture and NF architecture | 5GC system and NF architecture | Vendor product implementation or APC certification |
| 3GPP-23502 | TS 23.502 V18.14.0, Rel-18 | https://www.etsi.org/deliver/etsi_ts/123500_123599/123502/18.14.00_60/ts_123502v181400p.pdf | 5GS procedures | NF interactions and procedures | Procedures as components |
| 3GPP-23503 | TS 23.503 V18.12.0, Rel-18 | https://www.etsi.org/deliver/etsi_ts/123500_123599/123503/18.12.00_60/ts_123503v181200p.pdf | Policy and charging control framework | PCF and policy-control semantics | EPC PCRF release mapping or payment platform taxonomy |
| 3GPP-23401 | TS 23.401 V19.6.0, Rel-19 | https://www.etsi.org/deliver/etsi_ts/123400_123499/123401/19.6.00_60/ts_123401v196000p.pdf | EPS/EPC scope and architecture | EPC system and procedures | 5GC NF mapping |
| 3GPP-29500 | TS 29.500 V18.10.0, Rel-18 | https://www.etsi.org/deliver/etsi_ts/129500_129599/129500/18.10.00_60/ts_129500v181000p.pdf | Clauses 4.1 and 4.2 | NF services and SBIs | Treating service/API contracts as APCs |
| ORAN-104301 | ETSI TS 104 301 V7.0.0, 2026-10 | https://www.etsi.org/deliver/etsi_ts/104300_104399/104301/07.00.00_60/ts_104301v070000p.pdf | Clauses 6, 8 and 9 | Near-RT RIC platform, interfaces and API procedures | Automatic classification of xApps or interfaces as APCs |
| ORAN-103982 | ETSI TS 103 982 V14.0.0, 2026-03 | https://www.etsi.org/deliver/etsi_ts/103900_103999/103982/14.00.00_60/ts_103982v140000p.pdf | Clauses 3.1, 5.1 and 5.3.1 to 5.3.6 | O-RAN architecture, Non-RT RIC and Near-RT RIC logical functions, O-CU-CP, O-CU-UP, O-DU and O-RU | A complete independent APC boundary or product conformance |
| ORAN-104230 | ETSI TS 104 230 V10.0.0, 2026-02 | https://www.etsi.org/deliver/etsi_ts/104200_104299/104230/10.00.00_60/ts_104230v100000p.pdf | Clauses 5 to 10, R1 use cases and service requirements | R1-related service requirements and use cases | Non-RT RIC architecture definition |
| PFMI-2012 | CPMI-IOSCO PFMI, April 2012 | https://www.bis.org/publications/principles-financial-market-infrastructures | Principles 5, 6, 8, 9, 11, 16 and 24 | FMI types and risk responsibilities | Vendor software product taxonomy |
| FIX-LATEST | FIX Latest, EP284 as shown by official archive on 2026-12-28 | https://archive.fixtrading.org/online-specification/ | Pre-trade, market data and securities reference data message definitions | Trading message semantics | OMS, EMS, exchange or data platform implementation |
| ISO20022-MSG | Official catalogue, message sets last updated 2026-03-19 | https://www.iso20022.org/iso-20022-message-definitions | pacs Payments Clearing and Settlement; pain Payments Initiation | Payment message definitions | Payment system or processor implementation |
| EMV-3DS | Protocol and Core Functions v2.3.1.1, 2023-05-30 | https://www.emvco.com/documents-search/?post_id=90915&type=specifications | 3DS protocol and core functions | Authentication protocol semantics | Card scheme, issuer ACS or acquirer implementation |
| W3C-PR | Payment Request API Recommendation 2022-09-08 | https://www.w3.org/TR/2022/REC-payment-request-20220908/ | Payment Request API | Browser payment request interface | Commerce platform APC |
| GS1-EPCIS | EPCIS 2.0.1, 2025-07-01 | https://ref.gs1.org/standards/epcis/archive | Visibility event data | Supply-chain event model | Supply-chain visibility platform implementation |
| OASIS-UBL | UBL 2.4, OASIS Standard, 2024-06-20 | https://docs.oasis-open.org/ubl/os-UBL-2.4/UBL-2.4.html | Order, Invoice, Despatch Advice and reusable business objects | Business document semantics | ERP, order management or commerce system implementation |
| HL7-FHIR | FHIR R5 5.0.0, 2023-03-26, Trial Use | https://hl7.org/fhir/R5/ | Healthcare data exchange resources and REST API | EHR interoperability semantics | EHR system implementation or component decomposition |

## 5. Detailed domain findings

### 5.1 Mobile network and O-RAN

1. The mobile core F0 APC record is a vendor-neutral EPC/5GC system class with four required groups: charging, mobility/session, policy control and subscriber data management.
2. Active F2 APC records exist for AMF, SMF, UPF, NRF, PCF, UDM, UDR, AUSF, NEF, NSSF and CHF. Their README files describe vendor-neutral telco network-function archetypes and cite 3GPP TS 23.501 as the normative source. They list Ericsson, Nokia, Mavenir, Samsung and Huawei 5G Core as vendor implementation leads; these remain unverified product leads for CR-03D.
3. The PCRF F2 APC record exists. Its README cites TS 23.401, now pinned to V19.6.0, and lists EPC implementation leads. The dedicated TS 23.203 PCC architecture edition and clauses remain unpinned and are not counted as a completed mapping.
4. TS 29.500 clauses 4.1 and 4.2 distinguish NF services and service-based interfaces from the NF itself.
5. Both Near-RT RIC and Non-RT RIC APC records exist in Data and Analytics. Their `component_kind: data` facets appear misaligned with their README definition as telecom network-function archetypes. This is an unresolved record-level facet alignment issue, not a reason to edit the record here.
6. ETSI TS 104 301 V7.0.0 specifies Near-RT RIC platform architecture, xApps and external interfaces. Its clauses 8 and 9 make interface and API boundaries explicit.
7. ETSI TS 103 982 V14.0.0 describes the O-RAN architecture, including Non-RT RIC as a logical function in the SMO framework and the Near-RT RIC architecture. ETSI TS 104 230 V10.0.0 is used only for R1 interface use cases and requirements.
8. No distinct O-CU-CP, O-CU-UP, O-DU or O-RU APC was identified in the ten-index search. These remain no-match leads. Hardware and software boundaries require vendor evidence.

### 5.2 Financial markets

1. PFMI identifies payment systems, CSDs, SSSs, CCPs and trade repositories as FMI categories. Its explanatory note says that, in general, PFMI does not address trading exchanges or trade execution facilities.
2. FIX Latest is a protocol and message specification for trading-related communication. The official archive identifies EP284 as the FIX Latest baseline and includes market data and securities reference data messages. Later extension packs are published separately and are not silently folded into the EP284 snapshot.
3. ISO 20022 has securities and payments message sets. Messages are not market infrastructure software.
4. Existing Order Management System record is generic and describes order capture, orchestration, fulfilment and acknowledgement.
5. Energy Trading and Scheduling is not a securities trading venue.
6. Claims Clearinghouse is a healthcare claims component and not a CCP.
7. No distinct securities exchange, OMS/EMS, market data, CCP, CSD/SSS, custody, collateral or trade repository APC was identified in the baseline index search. This is not a confirmed gap.

### 5.3 Payments

1. Card Payment Network is F0 and contains one F1 Authorization, Clearing & Settlement group.
2. The F1 group contains only one F2 Auth Component. The decomposition does not separately represent clearing and settlement software.
3. Payment Processing Platform is F0 with checkout/wallet, payments and subscription/billing/payouts groups.
4. Core Banking System contains a Payments & Financial Messaging group and SEPA child.
5. ERP includes Payment Engine, Payment Format and Payment Proposal components.
6. EMV 3DS is authentication protocol evidence, not a processor or network system.
7. ISO 20022 pacs and pain are message definitions, not payment execution components.
8. No separate issuer processor, acquirer processor, payment switch, instant payment system or A2A network APC was identified by the index search and inspected records.

### 5.4 Commerce and enterprise

1. Composable Commerce API is an F1 APC component group under E-Commerce Platform. Its README says it realizes API behaviour. It is not described as an API contract.
2. Projection Component is an F2 APC composite with six F3 atomic descendants.
3. W3C Payment Request API is an interface specification and not an APC.
4. UBL 2.4 defines business documents and reusable data components, not an ERP or commerce system.
5. GS1 EPCIS 2.0.1 defines supply-chain visibility event data, not a visibility platform.
6. The baseline contains ERP, core banking, CRM, EHR, claims, IAM, ITSM, data warehouse, supply-chain visibility and HR component families.
7. FHIR R5 5.0.0 supports healthcare data interoperability semantics, not an EHR product classification.

## 6. Search terms and negative evidence controls

The following search families were applied to all ten domain indexes. The purpose is to record how a no-match was reached, not to claim exhaustive semantic completeness.

| Domain | Search terms |
|---|---|
| Mobile and RAN | EPC, 5GC, 5G Core, mobile core, AMF, SMF, UPF, NRF, PCF, UDM, UDR, AUSF, NEF, NSSF, CHF, PCRF, RAN, radio access, O-RAN, RIC, Near-RT RIC, Non-RT RIC, O-CU, O-DU, O-RU, xApp, rApp |
| Financial markets | exchange, trading venue, securities, order book, matching engine, OMS, EMS, market data, feed handler, reference data, CCP, central counterparty, CSD, central securities depository, SSS, securities settlement, custody, collateral, repo, trade repository, post-trade |
| Payments | card network, scheme, issuer, acquirer, processor, switch, routing, orchestration, authorization, clearing, settlement, tokenisation, authentication, instant payment, real-time payment, A2A, SEPA, pacs, pain |
| Commerce | e-commerce, commerce platform, composable commerce, headless commerce, catalogue, product information, PIM, cart, checkout, order, inventory, fulfilment, marketplace, Payment Request API |
| Enterprise | ERP, CRM, core banking, EHR, claims, IAM, identity, ITSM, service management, data warehouse, lakehouse, supply chain, visibility, procurement, human resources, payroll |

A lexical miss may be caused by a different name, decomposition or classification. The financial-market and payment no-match rows therefore remain provisional discovery leads until CR-03D product/system corroboration.

## 7. Residual action register

| ID | Residual action | Owner | Gate |
|---|---|---|---|
| RA-01 | Retrieve exact official TS 23.203 edition and clause references as supplementary PCC architecture evidence for PCRF; retain TS 23.401 V19.6.0 as the normative source cited by the existing record README | CR-03C research owner | Before claiming the supplementary TS 23.203 mapping |
| RA-02 | Inspect and resolve Near-RT RIC and Non-RT RIC `component_kind: data` versus APC definition through a separate CR | Catalogue governance | Before any RIC classification change |
| RA-03 | Review ETSI TS 103 982 V14.0.0 architecture clauses and record any additional clause-level detail needed for a later conformance assessment | CR-03C research owner | Before normative conformance claim |
| RA-04 | Establish software versus hardware boundaries for O-CU, O-DU and O-RU through product architecture evidence | CR-03D | Before any candidate admission |
| RA-05 | Corroborate securities-market system families across at least three independent vendor implementations | CR-03D | Before admission proposal |
| RA-06 | Corroborate issuer/acquirer, switching, instant payment and A2A system boundaries | CR-03D | Before admission proposal |
| RA-07 | Reconcile Financial Messaging Network README wording with its IntegrationComponent/igc classification through a separate CR if required | Catalogue governance | No reclassification in current CR |
| RA-08 | Evaluate card-network clearing and settlement decomposition against independent system implementations | CR-03D | Before decomposition change |
| RA-09 | Confirm whether SEPA child denotes software implementation responsibility or a scheme/rule artefact | CR-03D and catalogue governance | Before classification change |
| RA-10 | Extend enterprise standards mapping only where an official standard defines a relevant system or subsystem boundary | CR-03D research | Before enterprise admission proposals |

## 8. CR-03D candidate queue

| Rank | Candidate family | Existing overlap to resolve first |
|---|---|---|
| 1 | Securities exchange and trading venue systems | Generic Order Management System; Energy Trading and Scheduling |
| 2 | Securities OMS and EMS | Generic Order Management System |
| 3 | Market data and reference data platforms | FIX and ISO 20022 message/data semantics |
| 4 | CCP and securities clearing systems | Claims Clearinghouse; ERP settlement |
| 5 | CSD, securities settlement and custody platforms | ERP settlement; Core Banking; financial messaging |
| 6 | Collateral management and optimisation systems | Core Banking Trade Finance & Treasury; ERP financial accounting |
| 7 | O-RAN Near-RT RIC and Non-RT RIC implementations | Existing RIC records and their facet mismatch |
| 8 | O-CU/O-DU software implementation systems | No distinct APC identified; hardware boundary unresolved |
| 9 | Issuer and acquirer processing systems | Card Payment Network; Payment Processing Platform |
| 10 | Payment switching, routing and orchestration systems | Payment Processing Platform and card authorization descendants |
| 11 | Instant payment and A2A infrastructure | Core Banking Payments & Financial Messaging; SEPA child |
| 12 | Network charging and BSS mediation systems | CHF, EPC charging and BSS mediation records |

---

End of CR-IS-CAT-03C completion evidence register.
