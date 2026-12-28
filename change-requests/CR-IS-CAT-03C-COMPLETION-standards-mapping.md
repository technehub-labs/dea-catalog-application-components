# CR-IS-CAT-03C-COMPLETION: Complete standards-led discovery and catalogue mapping

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03C-COMPLETION |
| **Title** | Complete standards-led discovery and catalogue mapping |
| **Status** | Proposed |
| **Type** | Standards research, baseline record inspection and semantic mapping |
| **Repository** | technehub-labs/dea-catalog-application-components |
| **Parent programme** | CR-IS-CAT-03 |
| **Parent work item** | Issue #24 |
| **Depends on** | CR-IS-CAT-03A, CR-IS-CAT-03B, CR-IS-CAT-03C |
| **Catalogue baseline** | `ff60035f8e3315f25e4b84588d3cfe8c591e4256` |
| **Initial mapping baseline** | `283f3a2d3a7c2e2fe92d2423238aed2c5eb0e983` |
| **Author** | Emmanuel A. Otchere |
| **Date** | 2026-12-28 |

## 1. Executive summary

This CR completes the research work left open by the initial CR-IS-CAT-03C mapping register. It corrects provisional findings against the immutable CR-03B catalogue baseline, records exact editions for the standards selected for mapping, inspects the canonical records that anchor the principal mappings, and distinguishes system classes from functions, interfaces, message models, services and infrastructure.

The completed baseline scan identifies existing Near-RT RIC and Non-RT RIC ApplicationComponent records. The initial CR-03C statement that no O-RAN match had been established is superseded. The catalogue also contains broad order management, card payment network, payment processing, financial messaging, claims clearinghouse, e-commerce, ERP, core banking, EHR, IAM, ITSM, data warehouse and supply-chain visibility coverage.

The strongest remaining capital-markets discovery lead is the absence of a distinct securities-market system class in the baseline index search. This is recorded as **no identified match**, not as a proven gap. Generic order management, energy trading, financial messaging, claims clearinghouse and enterprise settlement records are not substitutes for exchange, market data, CCP, securities settlement, custody or collateral platforms.

This is a research-only CR. It makes no entity, taxonomy, lifecycle, schema or classification changes. TM Forum and all TM Forum-derived sources remain excluded.

## 2. Scope and governing decisions

1. The catalogue baseline for all matching is CR-03B commit `ff60035f8e3315f25e4b84588d3cfe8c591e4256`.
2. The CR-03C initial mapping is retained as a prior research artefact, not treated as the final result.
3. Standards provide system, function, protocol, interface, message and process semantics. They do not independently prove a vendor implementation or establish that a construct is an Application Component.
4. The canonical OpenDEA metamodel and CR-03A evidence policy remain authoritative.
5. No catalogue record is added, renamed, activated, deprecated, retired, reclassified or otherwise modified.
6. No TM Forum publication, model, API, taxonomy, derivative mapping or claim dependent on TM Forum is used.
7. Vendor names already present in the earlier research artefact remain leads only. Vendor-product corroboration is reserved for CR-03D.

## 3. Method and baseline inspection

### 3.1 Baseline population

The ten domain indexes inspected are:

- `entities/v1-alpha/components/ai-native/index.yaml`
- `entities/v1-alpha/components/core-operations/index.yaml`
- `entities/v1-alpha/components/customer-experience/index.yaml`
- `entities/v1-alpha/components/data-and-analytics/index.yaml`
- `entities/v1-alpha/components/development-platform/index.yaml`
- `entities/v1-alpha/components/employee-experience/index.yaml`
- `entities/v1-alpha/components/integration/index.yaml`
- `entities/v1-alpha/components/observability/index.yaml`
- `entities/v1-alpha/components/partner-integration/index.yaml`
- `entities/v1-alpha/components/security/index.yaml`

The scan used canonical identifiers and name/alias families covering mobile core, RAN, RIC, radio, financial markets, trading, exchange, market data, order management, custody, collateral, clearing, settlement, payments, messaging, commerce, product catalogue, inventory, supply chain, ERP, CRM, banking, EHR, claims, identity, IT service management, data warehouse, procurement and human resources. Index search is a discovery mechanism, not a semantic absence proof.

### 3.2 Record-level inspection

The following record families were inspected at the pinned baseline, including their `component.yaml` and README definitions where present:

- Mobile core system class and named 5GC function APC records: AMF, SMF, UPF, NRF, PCF, UDM, UDR, AUSF, NEF, NSSF and CHF; EPC PCRF; the mobile core parent and the charging group used in the mapping.
- Near-RT RIC and Non-RT RIC records in Data and Analytics.
- Card Payment Network, Authorization, Clearing & Settlement and Auth Component.
- Payment Processing Platform and the Payments/Tokenisation component.
- Core Banking System Payments & Financial Messaging component group.
- Financial Messaging Network, Messaging & Connectivity and Standards Component.
- Order Management System.
- Composable Commerce API and Projection Component.
- Claims Clearinghouse Component.

Record-level evidence is recorded in the mapping register with canonical IDs and repository paths. Other indexed records are reported as coverage signals only unless their detailed definition was inspected.

### 3.3 Mapping outcomes

The controlled outcome vocabulary is:

- **Direct match:** same material system or component responsibility and boundary.
- **Broader match:** existing record is a parent or broader platform that includes the construct.
- **Narrower match:** existing record represents a more specific implementation responsibility.
- **Partial coverage:** the record covers only part of the construct.
- **Multiple-record coverage:** a construct spans multiple records without implying a merge.
- **No identified match:** no suitable record found after the documented baseline search.
- **Classification unresolved:** a match exists but its component, function, service, interface or infrastructure boundary is not settled.
- **Not an APC construct:** the source construct is a protocol, interface, message model, service, logical role, process or infrastructure resource rather than an APC.
- **Not applicable:** outside the catalogue scope.

A no-match result is a discovery lead. It is not an authorised admission.

## 4. Standards source register and edition pins

The following are the specific publications used in the mapping. Retrieval date for all sources is 2026-12-28. Official source links are preferred. Where an official publication index is dynamic, the immutable edition URL is recorded.

| Authority | Exact source and edition | Relevant scope | Mapping use and limitation |
|---|---|---|---|
| 3GPP via ETSI | 3GPP TS 23.501 V18.12.0, Release 18, *System architecture for the 5G System (5GS)* | 5GS architecture and network functions | System and NF architecture. Does not prove an APC implementation. |
| 3GPP via ETSI | 3GPP TS 23.502 V18.14.0, Release 18, *Procedures for the 5G System (5GS)* | 5GS procedures and interactions | Procedure context for network functions. Procedures are not components. |
| 3GPP via ETSI | 3GPP TS 23.503 V18.12.0, Release 18, *Policy and charging control framework for the 5G System (5GS); Stage 2* | Policy and charging control | Policy control responsibilities and rules. Not a payment processing taxonomy. |
| 3GPP via ETSI | 3GPP TS 23.401 V19.6.0, Release 19, *General Packet Radio Service (GPRS) enhancements for Evolved Universal Terrestrial Radio Access Network (E-UTRAN) access* | EPC architecture and procedures | LTE/EPC system boundary and functions. |
| 3GPP via ETSI | 3GPP TS 29.500 V18.10.0, Release 18, *Technical Realization of Service Based Architecture* | NF services and service-based interfaces | Explicitly distinguishes NF services and SBIs from network functions. |
| ETSI / O-RAN | ETSI TS 104 301 V7.0.0 (2026-10), *O-RAN Near-RT RIC Architecture*, O-RAN.WG3.TS.RICARCH-R004-v07.00 | Near-RT RIC platform, xApps, A1/E2/O1 and procedures | Architecture and interface boundary evidence. |
| ETSI / O-RAN | ETSI TS 103 982 V14.0.0 (2026-03), O-RAN Architecture Description | O-RAN architecture, including Non-RT RIC as a logical function within SMO, the Non-RT RIC framework and rApps | Architecture and logical-function boundary. Does not establish a deployable APC by itself. |
| ETSI / O-RAN | ETSI TS 104 230 V10.0.0 (2026-02), O-RAN R1 interface Use Cases and Requirements | R1 use cases, rApp interactions and service requirements | R1 interface and service evidence only; not the Non-RT RIC architecture specification. |
| CPMI and IOSCO via BIS | *Principles for Financial Market Infrastructures*, April 2012, CPMI Papers 101 | Payment systems, CSDs, SSSs, CCPs and trade repositories | Defines FMI categories and principles. It is not a software component catalogue. |
| FIX Trading Community | FIX Latest online specification, EP284 snapshot as exposed by the official archive on retrieval date | Trading-related messages, market data and securities reference data | Protocol and message semantics only. Not an OMS, exchange or market data system implementation. |
| ISO 20022 | Official message definition catalogue, Payments Clearing and Settlement and Payments Initiation message sets; catalogue last updated 2026-03-19 | pacs and pain message families | Message schemas and business semantics. Not payment execution software. |
| EMVCo | EMV 3-D Secure Protocol and Core Functions Specification v2.3.1.1, published 2023-05-30 | Card-not-present authentication protocol | Authentication protocol and message flow. Not an issuer ACS or merchant system by itself. |
| W3C | Payment Request API Recommendation, 2022-09-08 | Browser-mediated payment request API | Web API contract. Explicitly not an APC. |
| GS1 | EPCIS 2.0.1, published 2025-07-01 | Supply-chain visibility event data sharing | Data model and interface semantics. Not a visibility platform implementation. |
| OASIS | Universal Business Language 2.4, OASIS Standard, 2024-06-20 | Order, invoice, despatch and other business documents | Business document model and schemas. Not an ERP, commerce or procurement system. |
| HL7 International | FHIR R5 5.0.0, published 2023-03-26, Trial Use | Healthcare data exchange resources and RESTful exchange | Interoperability and data semantics. Not an EHR implementation. |
| UN/CEFACT | Official Trade Facilitation and E-business programme and standards catalogue | Trade data, process recommendations and electronic business | Context source only in this tranche. No individual UN/CEFACT recommendation is used as a direct APC mapping. |

### 4.1 Publication URLs

- TS 23.501 V18.12.0: https://www.etsi.org/deliver/etsi_ts/123500_123599/123501/18.12.00_60/ts_123501v181200p.pdf
- TS 23.502 V18.14.0: https://www.etsi.org/deliver/etsi_ts/123500_123599/123502/18.14.00_60/ts_123502v181400p.pdf
- TS 23.503 V18.12.0: https://www.etsi.org/deliver/etsi_ts/123500_123599/123503/18.12.00_60/ts_123503v181200p.pdf
- TS 23.401 V19.6.0: https://www.etsi.org/deliver/etsi_ts/123400_123499/123401/19.6.00_60/ts_123401v196000p.pdf
- TS 29.500 V18.10.0: https://www.etsi.org/deliver/etsi_ts/129500_129599/129500/18.10.00_60/ts_129500v181000p.pdf
- O-RAN Near-RT RIC: https://www.etsi.org/deliver/etsi_ts/104300_104399/104301/07.00.00_60/ts_104301v070000p.pdf
- O-RAN specifications: https://www.o-ran.org/specifications
- PFMI: https://www.bis.org/publications/principles-financial-market-infrastructures
- FIX Latest: https://archive.fixtrading.org/online-specification/
- FIX supported versions: https://fixtrading.org/supported-versions-of-the-fix-protocol/
- ISO 20022 message definitions: https://www.iso20022.org/iso-20022-message-definitions
- EMV 3DS v2.3.1.1: https://www.emvco.com/documents-search/?post_id=90915&type=specifications
- W3C Payment Request API Recommendation: https://www.w3.org/TR/2022/REC-payment-request-20220908/
- GS1 EPCIS archive: https://ref.gs1.org/standards/epcis/archive
- OASIS UBL 2.4: https://docs.oasis-open.org/ubl/os-UBL-2.4/UBL-2.4.html
- HL7 FHIR R5: https://hl7.org/fhir/R5/
- UN/CEFACT: https://unece.org/trade/uncefact

The selected 3GPP editions are explicit, fixed mapping editions, not a claim that they are the latest release available on 2026-12-28. Later releases must not be silently substituted into this baseline mapping.

## 5. Mobile networks and 3GPP

### 5.1 5GC system and network function coverage

TS 23.501 V18.12.0 is the architecture source. TS 23.502 V18.14.0 supplies procedure context. TS 23.503 V18.12.0 supplies policy and charging control context. TS 29.500 V18.10.0, especially clauses 4.1 and 4.2, distinguishes network-function services from service-based interfaces.

| Standard construct | Baseline record | Baseline path | Outcome | Semantic assessment |
|---|---|---|---|---|
| 5GS system architecture | `dea:information-system-component-mobile-core-network-epc-5gc` | `entities/v1-alpha/components/core-operations/components/information-system-component-mobile-core-network-epc-5gc/` | Broader match | F0 system class with required charging, mobility/session, policy and subscriber-data groups. It is a vendor-neutral system class, not proof that every 5GS NF is a separate APC. |
| AMF | `dea:information-system-component-access-and-mobility-management-function-amf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-access-and-mobility-management-function-amf-component/` | Direct candidate | Active F2 APC record. Its type and apc facet are consistent. Logical NF semantics still require implementation corroboration before conformance claims. |
| SMF | `dea:information-system-component-session-management-function-smf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-session-management-function-smf-component/` | Direct candidate | Active F2 APC record. Distinguish SMF implementation from Nsmf service operations and SBI contracts. |
| UPF | `dea:information-system-component-user-plane-function-upf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-user-plane-function-upf-component/` | Direct candidate | Active F2 APC record. User-plane function is distinct from transport and compute infrastructure. |
| NRF | `dea:information-system-component-network-repository-function-nrf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-network-repository-function-nrf-component/` | Direct candidate | Active F2 APC record. Separate NRF implementation from Nnrf services and registration/discovery APIs. |
| PCF | `dea:information-system-component-policy-control-function-pcf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-policy-control-function-pcf-component/` | Direct candidate | Active F2 APC record. TS 23.503 describes policy and charging control semantics, not the software product boundary. |
| UDM | `dea:information-system-component-unified-data-management-udm-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-unified-data-management-udm-component/` | Direct candidate | Active F2 APC record. Distinguish UDM logic and services from UDR persistence. |
| UDR | `dea:information-system-component-unified-data-repository-udr-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-unified-data-repository-udr-component/` | Direct candidate | Active F2 APC record. Distinguish repository software from subscriber data as information. |
| AUSF | `dea:information-system-component-authentication-server-function-ausf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-authentication-server-function-ausf-component/` | Direct candidate | Active F2 APC record. Authentication function implementation is distinct from credentials, protocols and generic IAM. |
| NEF | `dea:information-system-component-network-exposure-function-nef-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-network-exposure-function-nef-component/` | Direct candidate | Active F2 APC record. NEF implementation is distinct from northbound API contracts and exposed services. |
| NSSF | `dea:information-system-component-network-slice-selection-function-nssf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-network-slice-selection-function-nssf-component/` | Direct candidate | Active F2 APC record. Slice selection is not the same as end-to-end slice management or orchestration. |
| CHF | `dea:information-system-component-charging-function-chf-component` | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-charging-function-chf-component/` | Direct candidate | Active F2 APC record. 5GC charging function must remain distinct from BSS mediation, rating, billing and payment execution. |

The above are direct candidate correspondences between named 3GPP NFs and existing APC records. The source describes logical network functions and service responsibilities. The records assert vendor-neutral APC classes. The match is therefore architectural, not a certification of any specific implementation. CR-03D must corroborate independent implementations.

### 5.2 EPC and policy/charging boundary

| Standard construct | Baseline record | Outcome | Semantic assessment |
|---|---|---|---|
| EPC system and procedures, TS 23.401 V19.6.0 | `dea:information-system-component-mobile-core-network-epc-5gc` | Broader match | The F0 name combines EPC and 5GC. The record README states both. Release-specific EPC coverage should be retained as a distinct evidence row from 5GC. |
| EPC PCRF, TS 23.401 V19.6.0 | `dea:information-system-component-policy-and-charging-rules-function-pcrf-component` | Direct candidate | The record README explicitly cites TS 23.401 as its normative source and lists EPC vendor implementation leads. The dedicated PCC architecture source TS 23.203 is supplementary and is not used as a completed mapping in this tranche. |
| 5GC policy and charging, TS 23.503 V18.12.0 | PCF record above | Direct candidate | 5GC PCF is not the same function as EPC PCRF. |
| Charging and online charging decomposition | `dea:information-system-component-mobile-core-network-epc-5gc-charging-function`; `dea:information-system-component-mobile-core-network-epc-5gc-charging-function-online-charging-component`; CHF record | Partial and multiple-record coverage | Charging architecture spans network charging, charging data, online charging and BSS mediation. It must not be flattened into one generic billing or payment system. |
| BSS mediation and charging | `dea:information-system-component-telecom-business-support-system-bss-mediation-charging`; mediation child | Partial coverage | Mediation and charging-data processing are distinct from 5GC CHF and enterprise billing. Full record inspection remains a CR-03D corroboration input, not a reason to merge. |
| 5GC SBI services and APIs, TS 29.500 V18.10.0 clauses 4.1 and 4.2 | No separate APC asserted | Not an APC construct | TS 29.500 describes NF services and service-based interfaces. These are not additional APCs merely because a network function exposes them. |

**Residual source limitation:** TS 23.203 is the dedicated PCC architecture source for the EPC policy and charging control family, but its exact edition and clause references are not pinned here. The PCRF record's own README cites TS 23.401, which is pinned to V19.6.0. The supplementary TS 23.203 mapping remains an explicit research action. No false version precision is asserted.

### 5.3 O-RAN RIC and RAN functional decomposition

The complete baseline index scan identified both RIC records in Data and Analytics. Their README and component files were inspected.

| O-RAN construct | Baseline record | Baseline path | Outcome | Semantic assessment |
|---|---|---|---|---|
| Near-RT RIC | `dea:information-system-component-near-real-time-ran-intelligent-controller-near-rt-ric-compon` | `entities/v1-alpha/components/data-and-analytics/components/dea:information-system-component-near-real-time-ran-intelligent-controller-near-rt-ric-compon/` | Classification unresolved | Existing active F2 ApplicationComponent. ETSI TS 104 301 V7.0.0 defines Near-RT RIC as platform plus xApps and specifies A1/E2/O1 interfaces. The catalogue record uses facet `component_kind: data`, while its type is ApplicationComponent and its README describes a telecom network-function archetype. This facet/type/definition alignment needs a separate governance review. No change is made here. |
| Non-RT RIC | `dea:information-system-component-non-real-time-ran-intelligent-controller-non-rt-ric-componen` | `entities/v1-alpha/components/data-and-analytics/components/dea:information-system-component-non-real-time-ran-intelligent-controller-non-rt-ric-componen/` | Classification unresolved | Existing active F2 ApplicationComponent. The record also uses `component_kind: data`. ETSI/O-RAN materials describe Non-RT RIC as a logical function in the SMO framework, including the framework and rApps. It is not equivalent to a generic analytics platform or an individual rApp. |
| O-CU-CP and O-CU-UP | No distinct APC identified in the ten-index scan | N/A | No identified match | CU control-plane and user-plane functions are RAN software-function constructs. Search results did not establish a separate catalogue record. This is a discovery lead only. |
| O-DU | No distinct APC identified in the ten-index scan | N/A | No identified match | Distinguish O-DU software responsibility from server, accelerator and radio infrastructure. |
| O-RU | No distinct APC identified in the ten-index scan | N/A | No identified match | O-RU is closely coupled to radio hardware and physical-layer responsibilities. Do not assume it is a standalone APC. |
| O-CU-CP | No distinct APC identified | No identified match | ETSI TS 103 982 V14.0.0 clause 5.3.3 defines the logical node hosting RRC and control-plane PDCP. It may be implemented as a software network function, but the baseline scan found no distinct APC record. |
| O-CU-UP | No distinct APC identified | No identified match | Clause 5.3.4 defines the logical node hosting user-plane PDCP and SDAP. Distinguish software function from hosting infrastructure. |
| O-DU | No distinct APC identified | No identified match | Clause 5.3.5 defines the logical node hosting RLC, MAC and High-PHY and states that O-DU may be implemented by virtualized or non-virtualized methods. A software implementation may be an APC candidate, but no baseline record was identified. |
| O-RU | No distinct APC identified | Classification unresolved | Clause 5.3.6 defines the logical radio unit hosting Low-PHY and RF processing. The specification states that O-RU virtualization is not supported in the described architecture. Hardware and embedded software boundaries require product evidence before APC classification. |
| xApps and rApps | No separate APC asserted | Not an APC construct by default | Applications hosted within the RIC architecture. They may be independently deployable software in some implementations, but the O-RAN logical construct alone is not sufficient to create catalogue records. |
| A1, E2, O1, R1 interfaces and API procedures | No separate APC asserted | Not an APC construct | Interface specifications and API procedures are Integration Interface or service-contract candidates, not APCs. |

The Near-RT RIC specification provides detailed interface and procedure definitions, including clause 8 (external interfaces) and clause 9 (API procedures). These are direct evidence that the interfaces and API procedures are separate from the RIC platform and xApps.

**O-RAN conclusion:** The initial no-match hypothesis was wrong for RIC. The catalogue already contains both RIC records. Their present facet `component_kind: data` is inconsistent with the APC implementation-class intent described in their README and needs a separately governed classification review. No reclassification is made by this CR.

## 6. Financial-market infrastructure and financial messaging

### 6.1 Authority interpretation

PFMI applies to systemically important payment systems, central securities depositories, securities settlement systems, central counterparties and trade repositories. Its explanatory note also says that, in general, the principles do not address trading exchanges or trade execution facilities. The relevant principles include:

- Principle 1: Legal basis.
- Principle 2: Governance.
- Principle 3: Framework for comprehensive management of risks.
- Principle 4: Credit risk.
- Principle 5: Collateral.
- Principle 6: Margin.
- Principle 7: Liquidity risk.
- Principle 8: Settlement finality.
- Principle 9: Money settlements.
- Principle 10: Physical deliveries.
- Principle 11: Central securities depositories.
- Principle 12: Exchange-of-value settlement systems.
- Principle 13: Participant-default rules and procedures.
- Principle 14: Segregation and portability.
- Principle 15: General business risk.
- Principle 16: Custody and investment risks.
- Principle 17: Operational risk.
- Principle 18: Access and participation requirements.
- Principle 19: Tiered participation arrangements.
- Principle 20: FMI links.
- Principle 21: Efficiency and effectiveness.
- Principle 22: Communication procedures and standards.
- Principle 23: Disclosure of rules, key procedures and market data.
- Principle 24: Disclosure of market data by trade repositories.

PFMI identifies infrastructure system categories and risk principles. It does not define OMS, EMS, matching engine or market-data software as Application Components.

FIX Latest is a trading-related messaging protocol. Its online specification includes pre-trade, market data and securities reference data message definitions. FIX messages and sessions are not trading systems. The official archive identifies EP284 as the current FIX Latest baseline; later extension packs are listed separately and are not silently folded into the EP284 snapshot.

ISO 20022 includes payments, securities settlement, asset servicing, account management and reference data message sets. Message models do not establish the existence of a CSD, SSS, CCP, custody platform or trading venue.

### 6.2 Baseline semantic search and mapping

The ten domain indexes were searched for exchange, trading venue, securities, order book, matching engine, OMS, EMS, market data, market feed, reference data, CCP, central counterparty, clearing, securities settlement, CSD, custody, collateral, repo, trade repository, derivatives and post-trade terms.

| Market construct | Baseline candidate | Outcome | Boundary and result |
|---|---|---|---|
| Exchange or trading venue | No distinct capital-markets APC identified | No identified match | Generic Order Management System is not an exchange or trading venue. Energy Trading and Scheduling is energy-sector-specific. |
| OMS / EMS for securities | `dea:information-system-component-order-management-system` | Partial coverage | Its README defines generic order capture, orchestration, fulfilment and acknowledgement. It is not identified as a securities OMS or EMS. |
| Market data platform and feed handlers | No distinct market-data APC identified | No identified match | Market-data messages and reference-data definitions in FIX or ISO 20022 do not establish a platform. |
| CCP and clearing | `dea:information-system-component-claims-clearinghouse-component` | Not an equivalent match | This is explicitly a healthcare claims clearinghouse. It is not a central counterparty or securities clearing system. |
| Securities settlement | ERP settlement component; generic claims clearinghouse | No equivalent match | Enterprise accounting settlement and healthcare claims clearing are not securities settlement systems. |
| CSD and custody | No distinct securities CSD or custody APC identified | No identified match | PFMI Principle 11 and Principle 16 define relevant infrastructure/risk scope, not software product boundaries. |
| Collateral management | ERP and core-banking financial records are only adjacent | No identified match | PFMI Principles 5 and 6 provide collateral and margin concepts. No dedicated capital-markets collateral platform was identified. |
| Trade repository | No distinct trade-repository APC identified | No identified match | PFMI Principle 24 establishes the infrastructure category; no catalogue match established. |
| Financial messaging | `dea:information-system-component-financial-messaging-network` | Direct match to messaging-network class; classification held | It is an IntegrationComponent, with Messaging & Connectivity and Standards Component descendants. It must not be treated as an APC or as a payment execution, clearing or settlement system. |

### 6.3 Financial messaging boundary

The inspected component files consistently classify the network, messaging connectivity and standards component as IntegrationComponent with `component_kind: igc`. Their README definitions describe a vendor-neutral financial messaging network and its connectivity/standards decomposition.

There is a wording inconsistency: the root README calls it a generic application system, while its normative component type and facet identify it as an IntegrationComponent. This is a documentation and semantic-governance issue, not authority to reclassify. The current IntegrationComponent classification is preserved. A separate CR should reconcile the wording if required.

## 7. Payment networks and processing

### 7.1 Standards interpretation

- EMV 3-D Secure v2.3.1.1 specifies protocol and core functions for authentication in card-not-present payment flows. It is not a card network or payment processor.
- ISO 20022 pacs messages represent payment clearing and settlement messages. pain messages represent payment initiation. Neither message family is a payment system.
- PFMI covers systemically important payment systems and settlement arrangements.
- W3C Payment Request API Recommendation 2022 describes a browser-mediated API between merchants, users and payment methods. The API is not an APC.
- PCI SSC standards remain security and control evidence only. They are not used as payment-system taxonomy.

### 7.2 Baseline mapping

| Payment construct | Baseline record | Outcome | Semantic assessment |
|---|---|---|---|
| Card payment network | `dea:information-system-component-card-payment-network` | Broader match | F0 vendor-neutral system class. The record contains one Authorization, Clearing & Settlement group. It does not identify a scheme operator's legal/institutional role as software. |
| Card authorization, clearing and settlement | `dea:information-system-component-card-payment-network-authorization-clearing-settlement` | Partial coverage | F1 group combines three distinct lifecycle stages and has a single Auth Component child. It does not independently represent separate clearing and settlement systems. |
| Card authorization implementation | `dea:information-system-component-card-payment-network-authorization-clearing-settlement-auth-component` | Narrower match | F2 composite APC with seven F3 atomic descendants. Its responsibility is authorization, not the full clearing and settlement lifecycle. |
| Payment processing platform | `dea:information-system-component-payment-processing-platform` | Broader match | F0 generic platform with checkout/wallet, payments and subscription/billing/payouts groups. |
| Issuer and acquirer processing | Payment Processing Platform and Card Payment Network are adjacent only | Partial coverage | No separate issuer-processing or acquirer-processing system class was established by the inspected records. Do not equate generic payment processing with issuer/acquirer processing. |
| Switching and routing | Payment Processing Platform and card authorization descendants | Partial coverage | No separately identified payment switch or routing system class. Interface/API routing does not prove a switch system. |
| Payment orchestration | Payment Processing Platform | Classification unresolved / partial | The F0 class may encompass orchestration, but the inspected decomposition does not establish a distinct orchestration component boundary. |
| Authentication | Card Auth Component; EMV 3DS protocol | Partial coverage | Card authorization and 3DS authentication are related but distinct. 3DS protocol is not an ACS implementation. |
| Tokenisation | `dea:information-system-component-payment-processing-platform-payments-tokenization-component` | Direct candidate | Existing F2 APC. EMV tokenisation source edition was not used in this tranche; do not claim token-service conformance from 3DS evidence. |
| Clearing and settlement | Card network F1 group | Partial coverage | Both are named in the F1 group, but the only child is Auth Component. This is a decomposition coverage issue, not a reason to create records in this CR. |
| Instant payments and A2A | Core Banking Payments & Financial Messaging, SEPA child | Partial / unresolved | Existing core-banking payment group and SEPA component are adjacent. SEPA is a scheme and rule framework, not an instant payment system by itself. No distinct instant payment infrastructure APC was identified. |
| Payment initiation messages | ERP Payment Engine and Payment Format; ISO 20022 pain | Partial coverage | ERP components initiate and format payments. pain message definitions are data/interface artefacts, not payment execution components. |
| Payment clearing and settlement messages | ISO 20022 pacs | Not an APC construct | Message set includes pacs.002.001.16, pacs.003.001.12, pacs.004.001.15, pacs.007.001.14, pacs.008.001.14, pacs.009.001.13, pacs.010.001.06 and pacs.028.001.07. Payments Initiation includes pain.001.001.13, pain.002.001.15, pain.007.001.13 and pain.008.001.12. These are message definitions. |

### 7.3 Payment boundary conclusion

The baseline has meaningful card network, authorization, generic processing, tokenisation, core banking and ERP payment coverage. It does not establish complete issuer/acquirer, switch, orchestration, instant payment, clearing or settlement software-system coverage. These remain candidate leads for CR-03D, not confirmed omissions.

## 8. Digital commerce

### 8.1 Standards interpretation

- W3C Payment Request API is a browser API contract, not a commerce platform.
- OASIS UBL 2.4 defines business document schemas, including Order, Invoice, Despatch Advice and reusable data components. It is not an order management system.
- GS1 EPCIS 2.0.1 defines visibility event data exchange. It is not a supply-chain visibility platform.
- UN/CEFACT provides trade facilitation recommendations and electronic business standards. No recommendation is used here as direct APC evidence.

### 8.2 Baseline boundary resolution

| Construct | Baseline record | Outcome | Record-level finding |
|---|---|---|---|
| E-commerce platform | `dea:information-system-component-e-commerce-platform` | Broader match | Existing F0 APC system class. |
| Commerce orders and catalogue | `dea:information-system-component-e-commerce-platform-commerce-orders`; `dea:information-system-component-e-commerce-platform-commerce-orders-catalog-component` | Broader and narrower matches | Existing order grouping and catalogue component provide baseline coverage. UBL and GS1 data artefacts are not component equivalents. |
| Composable Commerce API | `dea:information-system-component-e-commerce-platform-composable-commerce-api` | Direct match to a component group, not an API contract | Its README defines it as the F1 component group that realizes Composable Commerce API behaviour under the E-Commerce Platform. The file declares ApplicationComponent and `component_kind: apc`. No evidence in the inspected record defines it as an Integration Interface or API contract. The name alone must not override the record definition. |
| Projection Component | `dea:information-system-component-e-commerce-platform-composable-commerce-api-projection-component` | Narrower match | README defines a vendor-neutral F2 composite component executing functions allocated to the API behaviour and contains six F3 atomic components. This is an implementation component boundary, not merely an API schema. |
| Payment Request API | W3C Payment Request API | Not an APC construct | A browser API between merchant site, user agent and payment method provider. No separate APC implied. |

**Commerce conclusion:** The earlier classification concern is resolved at the level of the inspected record semantics. Composable Commerce API is represented as a component group that realises API behaviour, not as the API contract itself. The projection component is represented as a composite APC. The catalogue naming could still be made clearer in a future documentation CR, but this tranche does not justify reclassification.

## 9. Enterprise-system coverage

The baseline index scan confirms broad presence of these enterprise system families:

| Enterprise family | Baseline coverage signals | Standards evidence and boundary |
|---|---|---|
| ERP and financial accounting | ERP F0, financial accounting F1 and payment, invoice, ledger, reconciliation, settlement and tax components | UBL 2.4 provides business documents and reusable data components. It is not an ERP system taxonomy. |
| Core banking | Core Banking System F0 with deposit accounts, lending, payments and trade finance/treasury groups | ISO 20022 includes payment and securities message domains. Messages do not define a core banking platform. |
| CRM | Customer Relationship Management platform records in Customer Experience | No CRM product or functional taxonomy is inferred from generic enterprise standards in this tranche. |
| EHR and clinical systems | EHR F0 with clinical management, patient engagement and revenue-cycle groups | HL7 FHIR R5 5.0.0 is a healthcare data exchange specification. It is not an EHR system or component taxonomy. |
| Claims management | Claims Management System F0 and Claims Clearinghouse Component | The latter is explicitly a healthcare claims clearinghouse, not a financial-market CCP. |
| IAM | IAM Platform F0 with identity access services and authentication-related descendants | Identity protocols and data formats are not IAM system implementations. |
| ITSM | ITSM Platform F0 and service management descendants | Service management practices do not automatically establish a particular software component. |
| Data warehouse and analytics | Data Warehouse Platform, Cloud Data Warehouse, Data Lakehouse and related records | Data models and query standards are not warehouse products. |
| Supply chain | Supply Chain Visibility Platform and Visibility Network records | GS1 EPCIS 2.0.1 is an event data standard, not the visibility platform itself. |
| Human resources | Human Resources Administration Component and ERP Human Capital Management descendants | No standalone HR suite standard was identified as a component taxonomy in this tranche. |

**Enterprise conclusion:** The baseline has broad enterprise-system representation, but it is not possible to infer comprehensive enterprise coverage from these standards alone. The mappings above are bounded to the exact standards semantics and existing system families. No new enterprise candidate is promoted solely from a standards artefact.

## 10. Gap, ambiguity and overlap register

| ID | Domain | Finding | Status | Confidence | Next evidence required |
|---|---|---|---|---|---|
| G-01 | O-RAN | Near-RT RIC and Non-RT RIC records already exist | Confirmed coverage, classification review | High | CR-03D vendor corroboration; separate review of `component_kind: data` against APC type |
| G-02 | O-RAN | No distinct O-CU-CP, O-CU-UP, O-DU or O-RU APC identified in index scan | No identified match | Medium | Full semantic record search plus vendor implementation evidence; distinguish hardware from software |
| G-03 | EPC | PCRF record exists but exact TS 23.203 edition pin was not verified | Source-version unresolved | High | Pin exact official TS 23.203 edition and relevant clauses |
| G-04 | Capital markets | No distinct exchange, securities OMS/EMS, market data, CCP, CSD/SSS, custody, collateral or trade repository APC identified | No identified match | Medium | CR-03D product/system corroboration across independent vendors |
| G-05 | Capital markets | Generic Order Management System exists but has generic fulfilment scope | Partial coverage | High | Vendor evidence to determine whether distinct securities OMS/EMS classes are warranted |
| G-06 | Financial messaging | Root README says generic application system while YAML and descendants declare IntegrationComponent/igc | Documentation and semantic inconsistency | High | Separate documentation or classification CR; preserve current type meanwhile |
| G-07 | Payments | Card network F1 combines authorization, clearing and settlement but only has Auth Component child | Partial coverage | High | CR-03D evidence on network processing architecture and distinct software responsibilities |
| G-08 | Payments | No separate issuer, acquirer, switch, instant payment or A2A infrastructure APC identified | No identified match | Medium | CR-03D vendor and scheme system corroboration |
| G-09 | Payments | SEPA child is a scheme-level label within core banking group | Classification unresolved | High | Inspect record definition and corroborate actual software implementation boundary |
| G-10 | Commerce | Composable Commerce API is a component group, not an API contract, according to its README | Boundary resolved | High | No action in this CR; retain naming caveat for any later documentation work |
| G-11 | Enterprise | Broad baseline system families exist but standard-to-system mappings are not exhaustive | Partial coverage | Medium | Domain-specific vendor corroboration and more granular official standards only where they define relevant boundaries |
| G-12 | Cross-domain | Standards define logical functions, protocols, messages and interfaces, not vendor implementation evidence | Method constraint | High | Apply CR-03D evidence hierarchy before admission proposals |

## 11. Prioritised CR-03D research leads

These are discovery leads only. No vendor corroboration is claimed in this CR.

| Priority | Lead | Rationale | CR-03D evidence objective |
|---|---|---|---|
| P1 | Securities-market infrastructure | No distinct securities-market APC established; generic order management, energy trading and financial messaging are not equivalent | Identify exchange, OMS/EMS, market data, CCP, CSD/SSS, custody and collateral products; compare responsibilities across at least three independent vendors |
| P1 | O-RAN RIC and RAN software | Existing RIC records need implementation corroboration and facet review; O-CU/O-DU/O-RU boundaries unresolved | Corroborate distinct Near-RT RIC and Non-RT RIC products and determine whether O-CU/O-DU software has a reusable APC boundary separate from hardware |
| P1 | Payment infrastructure | Existing card network and payment processor records are broad; issuer/acquirer and instant payment boundaries remain unclear | Compare network, issuer, acquirer, processor, switch, orchestration and instant payment system products |
| P2 | Network charging and BSS mediation | CHF, EPC charging and BSS mediation records are adjacent but distinct | Compare 3GPP charging implementations and BSS mediation/rating products |
| P2 | Financial messaging | Current IntegrationComponent classification is preserved; implementation boundary and wording need corroboration | Distinguish financial messaging network, connectivity gateway, message transformation and payment execution products |
| P2 | Composable commerce | Record-level semantics support a component group, but product architectures may clarify decomposition | Compare headless/composable commerce product modules without treating API contracts as APCs |

## 12. Explicit residual limitations

The following work is not represented as completed and must not be inferred from this CR:

1. The exact TS 23.203 edition and clause mapping for the EPC PCRF record remains unpinned.
2. No detailed O-CU, O-DU or O-RU component-level source mapping is asserted. Their software versus hardware boundary needs product architecture evidence.
3. The Non-RT RIC and overall O-RAN architecture are pinned to ETSI TS 103 982 V14.0.0 (2026-03), especially clause 3.1 for terms, clause 5.1 for architecture and clauses 5.3.1 to 5.3.6 for SMO, O-CU-CP, O-CU-UP, O-DU and O-RU. The mapping identifies logical architecture elements and does not claim deployable product conformance.
4. Financial-market index scanning does not establish a true gap. Vendor-product and system architecture corroboration remains necessary.
5. No EMV payment tokenisation specification edition is used as evidence for the tokenisation APC in this tranche.
6. Enterprise-system mapping is representative, not an exhaustive mapping of every enterprise standard and every catalogue record.
7. No source in this CR proves vendor implementation conformance. That is the purpose of CR-03D.

These are explicit source and evidence limitations, not permission to proceed with admissions.

## 13. Governance and acceptance

This CR is research-only. It modifies no entity records, indexes, taxonomy, schemas, IDs, lifecycle states or classifications.

Acceptance requires:

- The immutable CR-03B baseline is used for all matches.
- The ten domain indexes and the mapped record families are inspected.
- Exact editions are recorded for all completed standards mappings.
- The RIC records are identified and the earlier no-match hypothesis is corrected.
- Financial-market and payment findings distinguish no identified match from confirmed gap.
- Financial messaging and Composable Commerce API boundaries are resolved as stated without reclassification.
- TM Forum and TM Forum-derived material remain excluded.
- No catalogue entity records are modified.
- All repository validation workflows pass.

CR-IS-CAT-03D vendor corroboration remains gated until this CR is reviewed, accepted and merged.

---

End of CR-IS-CAT-03C-COMPLETION.
