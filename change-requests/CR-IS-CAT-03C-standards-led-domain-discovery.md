# CR-IS-CAT-03C: Standards-led domain discovery and catalogue mapping

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03C |
| **Title** | Standards-led domain discovery and catalogue mapping |
| **Status** | Proposed |
| **Type** | Standards research, catalogue coverage and semantic mapping |
| **Repository** | technehub-labs/dea-catalog-application-components |
| **Parent programme** | CR-IS-CAT-03 |
| **Depends on** | CR-IS-CAT-03A, CR-IS-CAT-03B |
| **Baseline commit** | `ff60035f8e3315f25e4b84588d3cfe8c591e4256` |
| **Canonical entity** | `dea:InformationSystemComponent` and metamodel-defined concrete specialisations |
| **Author** | Emmanuel A. Otchere |
| **Date** | 2026-12-25 |

## 1. Executive summary

This CR performs standards-led discovery and mapping of recognised system architectures, subsystems, network functions, payment and financial-market infrastructure, and digital-commerce constructs against the existing Application Component catalogue. It follows the evidence policy in CR-IS-CAT-03A and the commit-pinned baseline in CR-IS-CAT-03B.

The work is a coverage and semantic analysis, not a catalogue expansion. It must identify where standards constructs are already represented, where representation is broader or narrower, where names obscure a match, and where a genuine discovery lead remains. A standards construct is not automatically an Information System Component or Application Component. The canonical OpenDEA metamodel remains the sole authority for entity identity, specialisation and relationships.

TM Forum and all TM Forum-derived sources remain excluded.

## 2. Objectives

1. Establish a controlled register of independent standards bodies and industry authorities relevant to the discovery domains.
2. Map standards constructs to existing catalogue records using canonical record identifiers and exact source references.
3. Cover mobile networks, payment networks and processing, financial-market infrastructure, digital commerce, and enterprise systems.
4. Distinguish system implementations from functions, services, interfaces, protocols, message models, infrastructure and business processes.
5. Record coverage, partial coverage, overlap, ambiguity and discovery leads with evidence and confidence.
6. Produce a prioritised input to CR-IS-CAT-03D vendor-system corroboration.
7. Make no entity, taxonomy, lifecycle or classification changes.

## 3. Authority and source register

The following authorities are in-scope under the E1 source class established by CR-IS-CAT-03A. Their inclusion is scoped to the relevant official publications, not blanket acceptance of every publication or claim. The official source locations below are discovery entry points; the mapping register must capture the exact specification identifier, edition/release, publication status and relevant clause or section for each claim.

| Authority | Official source | Relevant scope | Use and limitation |
|---|---|---|---|
| 3GPP | https://www.3gpp.org/specifications | 3GPP system architecture, network functions, interfaces, procedures and requirements | Normative mobile-system architecture and function evidence; not proof of a vendor implementation or an APC by itself |
| ETSI | https://www.etsi.org/standards | NFV, telecom cloud, management, orchestration and network architecture | Architecture and implementation framework evidence; distinguish specifications from deployable products |
| ITU-T | https://www.itu.int/ITU-T/recommendations/ | Telecommunications, transport, network management, security and system architecture | International recommendations; assess exact recommendation scope and current status |
| GSMA | https://www.gsma.com/solutions-and-impact/ | Mobile-industry deployment, roaming, identity and operator service frameworks | Industry guidance and deployment context; distinguish normative specifications from guidance |
| O-RAN Alliance | https://www.o-ran.org/specifications | Open RAN architecture, functional decomposition, interfaces and RAN automation | RAN-specific architecture and interface evidence; do not equate an interface with an application component |
| EMVCo | https://www.emvco.com/specifications/ | Payment-card acceptance, contactless, 3-D Secure and payment tokenisation | Payment technology specifications; not a complete model of issuer, acquirer or payment-network systems |
| PCI Security Standards Council | https://www.pcisecuritystandards.org/standards/ | Payment-data security and control requirements | Security scope and control boundaries only; not system taxonomy or component admission evidence |
| ISO | https://www.iso.org/standards.html | General and domain-specific standards, including financial services | Use exact standard identifiers and editions; generic ISO membership is not evidence |
| ISO 20022 | https://www.iso20022.org/ | Financial-services business models, message definitions and repository | Messaging and business semantics; a message definition is not a payment execution component |
| CPMI, Bank for International Settlements | https://www.bis.org/cpmi/ | Payment, clearing and settlement systems and financial-market infrastructure | System-level principles and payment infrastructure context; distinguish principles from implementation specifications |
| IOSCO | https://www.iosco.org/ | Securities markets, market infrastructure and regulatory principles | Market structure and infrastructure context; not direct evidence of software implementation |
| FIX Trading Community | https://www.fixtrading.org/ | Electronic trading, order routing, market data and post-trade messaging | Protocol and workflow evidence; FIX messages or interfaces are not components |
| ISDA | https://www.isda.org/ | Derivatives markets, trade lifecycle and financial messaging models such as FpML | Financial product and trade-lifecycle semantics; distinguish models and processes from system components |
| SWIFT | https://www.swift.com/standards | Financial messaging standards and network services | Messaging and network scope; do not conflate message transport with payment execution or settlement |
| W3C | https://www.w3.org/standards/ | Web platform, identity and payment-related specifications | Web standards and interface semantics; not proof of a commerce platform component |
| OASIS | https://www.oasis-open.org/standards/ | Structured business documents, interoperability and enterprise specifications | Standards such as UBL; distinguish document formats and service contracts from application components |
| GS1 | https://www.gs1.org/standards | Product identification, product data, supply chain and commerce | Product and supply-chain semantics; identifiers and vocabularies are not application components |
| UN/CEFACT | https://unece.org/trade/uncefact | International trade, supply chain and electronic business | Trade data and process semantics; do not admit business processes as components |
| IETF | https://www.ietf.org/standards/ | Internet protocols and architecture | Protocol evidence only unless a separate system implementation is evidenced |
| NIST | https://www.nist.gov/standards | Cybersecurity, software, systems and supply-chain guidance | Guidance and control framework evidence; not a catalogue of enterprise application components |
| The Open Group | https://www.opengroup.org/standards | Enterprise architecture and software architecture standards | Architecture and modelling context; not a substitute for OpenDEA metamodel semantics |
| OMG | https://www.omg.org/spec/ | Software and systems modelling specifications | Modelling vocabulary and formal specifications; not component implementation evidence |

An authority may be removed from a particular mapping where its actual mandate does not cover the claim. Additional authorities require a documented mandate, primary publication source, relevant scope and explicit inclusion rationale. Vendor documentation belongs to CR-03D, not this standards authority register.

## 4. Baseline and reproducibility

The baseline is the CR-03B merge commit `ff60035f8e3315f25e4b84588d3cfe8c591e4256`. The baseline population is 887 Application Components, 155 Integration Components and one AI Component across ten domains. CR-03B records the per-domain and F-level distribution and the conformance and reference-integrity state.

The mapping work must read the catalogue indexes and record files from this exact commit, not from a moving branch head. Each matched record must be identified by its canonical catalogue identifier and source path. Names and lexical search results may locate candidates but are not sufficient to establish identity.

If a later main-branch change alters a relevant record, the mapping must continue to identify the CR-03B baseline record and separately note the later change. Do not silently rebase the evidence baseline.

## 5. Mapping method

For each standard or specification:

1. Record authority, specification identifier, title, edition or release, publication date/status, official URL and retrieval date.
2. Identify the precise architecture construct, system, subsystem, network function, role, interface, protocol or message model relevant to the domain.
3. Record clause, section, figure or table references where available.
4. Search the baseline catalogue using identifiers, known aliases and semantic terms.
5. Resolve every proposed match to a canonical record identifier and source path.
6. Compare the standard construct's responsibility and boundary with the canonical metamodel definition and the catalogue record.
7. Assign one mapping outcome from the controlled vocabulary below.
8. Record uncertainty and the evidence needed to resolve it. Do not infer a gap from a missing lexical match.
9. Identify any candidate that needs vendor-system corroboration in CR-03D.
10. Keep the result as a research finding; do not modify catalogue records.

### 5.1 Mapping outcome vocabulary

| Outcome | Meaning |
|---|---|
| Direct match | Existing record represents substantially the same system or component responsibility and boundary |
| Broader match | Existing record is a broader parent or platform that includes the standards construct |
| Narrower match | Existing record represents a more specific implementation responsibility within the standards construct |
| Partial coverage | Existing record covers only part of the construct or its responsibility |
| Multiple-record coverage | The construct maps across multiple existing records without implying they should be merged |
| No identified match | No suitable baseline record found after documented identifier and semantic search |
| Classification unresolved | A possible match exists, but component/function/service/interface/infrastructure distinction is unresolved |
| Not an APC construct | The source construct is a protocol, interface, service, logical function, message model, process, infrastructure resource or other non-APC concept |
| Not applicable | The construct is outside the intended catalogue scope |

A "no identified match" is a discovery lead, not a proven catalogue gap and not permission to create a record.

### 5.2 Required mapping register fields

Each mapping row must contain:

- Mapping identifier.
- Domain and subdomain.
- Authority and source class.
- Exact specification identifier and title.
- Edition, release or publication status.
- Official URL and retrieval date.
- Clause, section, figure or table reference.
- Source construct name and definition summary.
- Existing canonical record identifier(s), or explicit none identified.
- Catalogue file path and baseline commit.
- Mapping outcome.
- Semantic boundary assessment against the OpenDEA metamodel.
- Confidence: high, medium or low, with rationale.
- Duplicate/overlap notes.
- Vendor corroboration required for CR-03D.
- Researcher note and unresolved questions.

## 6. Domain discovery work packages

### 6.1 Mobile networks and 3GPP system architecture

Use 3GPP specifications as the primary normative source, with ETSI, ITU-T, GSMA and O-RAN Alliance used only within their respective mandates.

At minimum, examine the following specification families and constructs. The release and exact edition used must be recorded in each mapping row; do not combine constructs from incompatible releases without explanation.

| Specification family | Discovery focus | Existing catalogue coverage signals from CR-03B |
|---|---|---|
| 3GPP TS 23.501 | 5G System architecture and network functions | Mobile Core Network (EPC/5GC); AMF, SMF, UPF, NRF, PCF, UDM and CHF records |
| 3GPP TS 23.502 | 5G System procedures and service-based interactions | Mobility and Session Management; assess whether procedure descriptions are incorrectly treated as components |
| 3GPP TS 23.503 | Policy framework and policy control | PCF and policy-related records; inspect boundary and decomposition |
| 3GPP TS 23.401 | EPC architecture and procedures | Existing EPC/5GC mobile core coverage; identify LTE/EPC-specific constructs and avoid duplicate 5G concepts |
| 3GPP TS 23.203 | Policy and charging control architecture for PCC | Existing charging and policy control records; distinguish policy control from charging execution |
| 3GPP TS 32-series | Charging architecture, management and charging data | CHF, charging, online charging and telecom BSS mediation/charging records; resolve network charging versus BSS mediation and enterprise billing |
| 3GPP TS 29-series | 5G service-based interfaces and API specifications | Interfaces and service contracts must not be classified as APCs merely because they are specified as network functions or APIs |
| 3GPP security specifications | Authentication, subscriber identity and security architecture | Assess AUSF and related authentication/security constructs against existing security and subscriber-data records |
| 3GPP network slicing specifications | Slice selection, management and orchestration constructs | Determine whether constructs map to existing system components, functions, services or orchestration responsibilities |
| O-RAN architecture and interface specifications | RAN functional decomposition, RIC, O-CU, O-DU, O-RU and management/automation | No absence is presumed; inspect existing catalogue records and taxonomy placements |

The mapping must explicitly examine AMF, SMF, UPF, AUSF, UDM, UDR, NRF, PCF, CHF, NEF, NSSF, AF and relevant EPC functions. This list is a research checklist, not an assertion that each is an Application Component. For every construct, determine whether it is a network function, logical role, software implementation responsibility, service, interface, or deployable vendor system. The metamodel determines whether an Application Component record is appropriate.

The mobile-network work package must distinguish:
- RAN systems and their software implementation responsibilities.
- 4G EPC and 5G Core system boundaries.
- Control-plane and user-plane responsibilities.
- Subscriber data, authentication and policy.
- Charging functions, charging data and BSS mediation.
- Network exposure, slicing, orchestration and assurance.
- Network functions and their SBI interfaces or service operations.

### 6.2 Financial-market infrastructure and capital markets

Use CPMI and IOSCO publications for payment and financial-market infrastructure principles and scope; FIX for trading and market-data protocol constructs; ISDA for derivatives and trade lifecycle models; ISO 20022 and SWIFT for financial messaging. Record the exact publication and edition used.

Investigate the following system families and boundaries:

| System family | Mapping questions | Boundary controls |
|---|---|---|
| Trading venue / exchange platform | Does the source describe an operating market system, a venue, or a market rule set? | Distinguish the venue as an institution from the software platform implementing trading |
| Order management and execution management | Are order capture, routing, matching and execution distinct implementation responsibilities? | Do not equate FIX message flows with components |
| Market data platform | Are feed handling, normalisation, distribution and reference data distinct system responsibilities? | Distinguish market data products and feeds from the platform |
| Broker/dealer and investment platform | Which functions are software components versus regulated business activities? | Do not admit business roles or processes as components |
| Clearing house and CCP systems | What are the clearing, risk, margin and default-management system boundaries? | Distinguish a CCP institution, its rules, clearing service and supporting systems |
| Securities settlement / CSD systems | What systems support settlement, securities accounts and asset servicing? | Distinguish settlement systems from payment settlement and business processes |
| Custody and collateral platforms | Are custody, safekeeping, collateral management and optimisation represented by distinct systems? | Do not assume every financial service is a component |
| Financial messaging | What is the distinction between message transport, message translation, validation and payment execution? | ISO 20022 schemas and SWIFT messages are not application components by themselves |

The analysis must distinguish trading, clearing, central-counterparty services, securities settlement, custody, collateral, reconciliation, and payment-system settlement. A generic "settlement" record must not be assumed to cover all these materially different responsibilities.

### 6.3 Payment networks and transaction processing

Use EMVCo, CPMI, ISO 20022, PCI SSC and relevant payment-system authorities within their actual scope. Assess card, account-to-account and instant-payment systems separately.

| System family | Mapping questions | Boundary controls |
|---|---|---|
| Card scheme / payment network | Which responsibilities belong to network rules, network operations, routing and switching systems? | Distinguish scheme, network operator, network service and software component |
| Issuer processing | Are account authorisation, card management, risk and posting systems represented? | Distinguish issuer processing from network switching |
| Acquirer processing | Are merchant acquiring, terminal estate, transaction capture and clearing systems represented? | Distinguish acquiring platform from merchant application and acceptance interface |
| Payment switch and routing | Are routing, message switching and transaction orchestration separate responsibilities? | Do not treat protocol or routing rule as a component |
| Payment orchestration | Does the system coordinate multiple processors, methods or routes? | Distinguish orchestration component from payment service and API |
| Authentication and tokenisation | Are EMV 3-D Secure, payment tokenisation and credential lifecycle systems represented? | Protocols, tokens and message specifications are not components |
| Fraud and risk systems | Are transaction monitoring, fraud decisioning and risk platforms represented? | Distinguish risk function from implementing system |
| Clearing and settlement | Are card clearing, interbank settlement and securities settlement kept distinct? | Do not collapse distinct settlement domains into a generic record |
| Account-to-account and instant payments | Which scheme, clearing and instant-payment system responsibilities are represented? | Distinguish scheme rules, clearing infrastructure, payment execution and bank channel applications |

The analysis must revisit Card Payment Network, Payment Processing Platform, Checkout, Wallet, SEPA Component, Core Banking and Payments and Financial Messaging records. The 62-record lexical payment signal in CR-03B is not a count of unique payment systems and must not be used as a completeness measure.

### 6.4 Digital commerce and e-commerce platforms

Use W3C, GS1, OASIS UBL and UN/CEFACT for their relevant web, product-data, business-document and trade-data scopes. Standards constructs are not automatically application components.

Investigate:
- Product information and catalogue management.
- Pricing, promotions and offer management.
- Cart and checkout.
- Order capture and order management.
- Inventory availability and allocation.
- Payment integration and payment orchestration.
- Fulfilment, shipment and returns.
- Marketplace and merchant management.
- Commerce search and personalisation.
- Commerce platform composition and extension models.

Revisit E-Commerce Platform, Commerce and Orders, Catalog Component and Composable Commerce API. The Composable Commerce API record requires an explicit boundary finding: it may denote an implementation component, an API contract, an Integration Interface, or an Information System Service. Do not assume its current classification is correct or incorrect without record-level evidence.

### 6.5 Enterprise application systems

Use ISO/IEC, NIST, The Open Group and OMG publications only where their exact scope contributes to architecture or system-boundary analysis. These sources do not provide a complete enterprise application taxonomy.

Review the baseline's ERP, CRM, core banking, claims management, EHR, identity and access management, ITSM, data warehousing, supply-chain visibility, observability and development-platform concepts. Assess finance and accounting, procurement, HR, supply chain, customer management, workflow, data platforms and AI-enabled execution as system families. Record a gap only where an authoritative system boundary and catalogue evidence support it.

Do not turn business capabilities, processes, functions, services or generic technology categories into APCs.

## 7. Semantic controls

Every proposed match or discovery lead must be checked against the following distinctions:

- Information System Component versus Information System Function.
- Application Component versus Integration Component.
- Application Component versus Information System Service.
- Application Component versus Integration Interface or API contract.
- Application Component versus infrastructure component or technology resource.
- Application Component versus business process, capability, role or organisational entity.
- System or subsystem versus protocol, message schema, data model or standard.
- Vendor product packaging versus vendor-neutral component concept.

A standards term such as "network function", "function", "service", "platform", "system", "interface" or "subsystem" is not decisive. Document the actual responsibility, implementation boundary and evidence. The canonical definitions and specialisation rules in dea-metamodel take precedence.

## 8. Initial coverage signals and open questions

CR-03B provides the following starting points. They are not final mapping outcomes:

| Domain | Existing catalogue signals | CR-03C question |
|---|---|---|
| Mobile networks | EPC/5GC, AMF, SMF, UPF, NRF, PCF, UDM, CHF, mobility/session management and charging | Which 3GPP constructs map directly, are broader/narrower, remain unmapped, or are not APC constructs? |
| Financial markets | Core banking, financial messaging, settlement and one trading-named APC | Are trading venue, market data, clearing, CCP, securities settlement, custody and collateral systems represented under other names or not represented? |
| Payments | Card Payment Network, authorisation/clearing/settlement, Payment Processing Platform, Checkout, Wallet, SEPA and core banking payment records | Are scheme/network, issuer, acquirer, switch, routing, orchestration, tokenisation, fraud and instant-payment systems properly distinguished? |
| Digital commerce | E-Commerce Platform, Commerce and Orders, Catalog Component, Composable Commerce API | Is decomposition adequate and are API/interface/service boundaries correctly represented? |
| Enterprise systems | ERP, CRM, core banking, claims, EHR, IAM, ITSM, data warehouse, supply-chain visibility and development platforms | Are domain coverage and component boundaries supported by authoritative system architecture? |

No gap is confirmed by this table. CR-03C must resolve these questions by record-level mapping and source evidence.

## 9. Deliverables

The completed CR must contain or link to version-controlled artefacts sufficient to reproduce the work:

1. Standards authority register with official source URLs and mandate/scope rationale.
2. Specification register with exact identifiers, editions/releases and publication status.
3. Standards-to-catalogue mapping register with canonical record IDs and file paths.
4. Domain findings for mobile networks, financial markets, payments, digital commerce and enterprise systems.
5. Gap, overlap, ambiguity and non-APC construct register.
6. Prioritised vendor corroboration leads for CR-03D.
7. Baseline commit and relevant source hashes or immutable references.
8. Research limitations and unresolved questions.

The registers may be separate machine-readable files if their schemas and controlled vocabularies are documented. Do not duplicate the catalogue's canonical entity records in research artefacts.

## 10. Acceptance criteria

1. All source authorities used are within the permitted scope of CR-03A and supported by official primary-source locations.
2. Every standards mapping cites an exact specification or publication identifier, edition/release and relevant clause or section where available.
3. Every catalogue match resolves to a canonical record ID and path at the CR-03B baseline commit.
4. Mapping outcomes use the controlled vocabulary in section 5.1.
5. The 3GPP work package examines the named EPC and 5G Core function families and O-RAN scope without presuming APC classification.
6. Financial-market infrastructure findings distinguish trading, market data, clearing, CCP, securities settlement, custody, collateral and financial messaging.
7. Payment findings distinguish scheme/network, issuer/acquirer, switching, routing, orchestration, authentication, tokenisation, clearing and settlement.
8. Commerce findings assess catalogue, pricing, checkout, order, inventory and fulfilment responsibilities and explicitly resolve the Composable Commerce API boundary as a finding.
9. Enterprise findings use standards within their actual mandate and do not claim that standards bodies define a complete enterprise application taxonomy.
10. No lexical absence is reported as a confirmed gap without semantic search and record-level review.
11. No protocol, function, service, interface, message model, process or infrastructure resource is admitted as an APC by implication.
12. TM Forum and TM Forum-derived evidence is absent.
13. Vendor corroboration remains assigned to CR-03D; standards evidence is not misrepresented as three-vendor implementation evidence.
14. No entity record is added, renamed, activated, deprecated, retired or reclassified.
15. No taxonomy or schema is changed.
16. All repository validation workflows pass.
17. D-004, D-005 and D-006 are satisfied.

## 11. Definition of done

CR-IS-CAT-03C is complete when the standards authority and specification registers are reproducible, the relevant standards constructs have been mapped to canonical catalogue records, all material gaps and ambiguities are evidence-qualified, the domain findings are reviewed, and the prioritised vendor corroboration leads are ready for CR-IS-CAT-03D.

## 12. References

- `change-requests/CR-IS-CAT-03A-evidence-led-discovery-methodology.md`
- `change-requests/CR-IS-CAT-03B-apc-baseline-coverage-assessment.md`
- `entities/v1-alpha/index.yaml`
- `entities/v1-alpha/components/*/index.yaml`
- `reports/catalogue-conformance.yaml`
- `reports/reference-integrity.yaml`
- `reports/taxonomy-coverage.yaml`
- `docs/governance.md`
- `docs/decomposition-guide.md`
- `schemas/entities/information-system-component.v2.json`
- `technehub-labs/dea-metamodel` (normative ISC and specialisation semantics)

---

End of CR-IS-CAT-03C.
