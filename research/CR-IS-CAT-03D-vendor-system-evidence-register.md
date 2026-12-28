# CR-IS-CAT-03D vendor-system and product evidence register

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03D |
| **Status** | Research register, proposed |
| **Baseline** | `b2a7a1876fc04809fd005c0ffa92bc8417c66190` |
| **CR-03B inventory baseline** | `ff60035f8e3315f25e4b84588d3cfe8c591e4256` |
| **Retrieval date** | 2026-12-28 |
| **TM Forum** | Excluded |

## 1. Reading this register

This register captures official vendor product evidence available at the stated retrieval date. It is an initial, reproducible research tranche, not a complete market census. Product pages are treated as evidence only for the responsibilities they actually describe. Where a source is a high-level product page rather than a versioned technical manual, that limitation is explicit.

Corroboration status is applied to a responsibility-specific group, not to a vendor's whole portfolio. A group can have three distinct vendors at the broad platform level while individual functions or modules remain uncorroborated.

### Status vocabulary

- **3-vendor corroborated at stated level:** three independent vendors document materially comparable product/system responsibilities at the stated scope. Does not imply subcomponent-level equivalence.
- **Multi-vendor evidence, threshold not met:** two or more relevant vendors are evidenced, but fewer than three comparable implementations are established.
- **Vendor leads only:** named products exist, but the source set or responsibility boundary is insufficient for corroboration.
- **Existing record correspondence:** evidence is relevant to an existing canonical record; it does not authorise a new record.
- **No baseline match identified:** CR-03C's semantic search did not establish a canonical match. This remains a discovery lead, not an approved catalogue gap.
- **Boundary unresolved:** product documentation does not establish the distinct implementation boundary required for a component claim.

## 2. Mobile networks and 3GPP implementation systems

### 2.1 Primary vendor sources

| Vendor | Product/system | Official evidence | Evidence supported | Version context and limitation |
|---|---|---|---|---|
| Ericsson | Ericsson 5G Core | https://www.ericsson.com/en/core-network/5g-core | 5GC service-based architecture, cloud-native design, network-function groups, control/data/user-plane responsibilities and API exposure | Public product overview; no immutable product release identifier on the page |
| Nokia | Nokia 5G Core | https://www.nokia.com/core-networks/5g-core/ | 5G SA core system, network-function families, cloud-native core and deployment context | Public product overview; no immutable product release identifier on the page |
| Samsung Networks | Samsung Cloud Native Core | https://www.samsung.com/global/business/networks/cloud-network/cloud-native-core/ | Containerised microservice architecture, SBA, and named functions including UDM, UDR, NSSF, NRF, NEF, AUSF, CHF, AMF, SMF and PCF | Public product overview; no immutable product release identifier on the page |
| Samsung Networks | Samsung Compact Core | https://www.samsung.com/global/business/networks/5g-business/compact-core/ | Packaged private-network core solution, including CU and UPF, with 4G/5G core functions and integrated edge/server platform claims | Separate product configuration; not an independent vendor corroborator |

### 2.2 Responsibility mapping

| Candidate responsibility group | Vendor evidence | Baseline correspondence | Corroboration status | Assessment |
|---|---|---|---|---|
| 4G/5G mobile core system platform | Ericsson 5G Core; Nokia 5G Core; Samsung Cloud Native Core | Existing parent: `dea:information-system-component-mobile-core-network-epc-5gc`; path: `entities/v1-alpha/components/core-operations/components/information-system-component-mobile-core-network-epc-5gc/README.md` | **3-vendor corroborated at system-platform level** | Three distinct suppliers document 5G core system products and network-function families. This validates a broad vendor-system family, not a new canonical entity and not each NF as a separate component. |
| AMF implementation | Ericsson, Nokia and Samsung core product families | `dea:information-system-component-access-and-mobility-management-function-amf-component`; path: `entities/v1-alpha/components/core-operations/components/dea:information-system-component-access-and-mobility-management-function-amf-component/README.md` | **Vendor evidence present; NF-level boundary not independently verified** | The public sources identify AMF as a 5GC function, but do not provide three product-specific AMF deployment/component manuals. Follow up with vendor NF product documentation. |
| SMF implementation | Ericsson, Nokia and Samsung core product families | `dea:information-system-component-session-management-function-smf-component`; path: `entities/v1-alpha/components/core-operations/components/dea:information-system-component-session-management-function-smf-component/README.md` | **Vendor evidence present; NF-level boundary not independently verified** | Same limitation: broad core platform evidence must not be represented as proof of a separately packaged SMF component. |
| UPF implementation | Ericsson, Nokia and Samsung core product families | `dea:information-system-component-user-plane-function-upf-component`; path: `entities/v1-alpha/components/core-operations/components/dea:information-system-component-user-plane-function-upf-component/README.md` | **Vendor evidence present; NF-level boundary not independently verified** | Samsung Compact Core identifies UPF and CU in a packaged private-network solution. More exact release and deployment documentation is needed for comparable UPF implementations across all three vendors. |
| EPC/PCRF implementation | Not established by this source set | `dea:information-system-component-policy-and-charging-rules-function-pcrf-component` | **Vendor leads only** | Follow up with exact EPC product documentation and the separately identified 3GPP TS 23.203 source pin. Do not merge PCRF and PCF semantics. |
| Network automation/orchestration | Samsung Cloud Orchestration is a discovery lead | No one-to-one APC match asserted | **Vendor leads only** | Network management/orchestration must be separated from core network functions and from infrastructure management. |

### 2.3 Mobile conclusions

The broad 5G core system platform family is supported by three independent vendors. This is useful corroboration for the existence of deployable vendor core systems, but it does not automatically prove that every 3GPP network function corresponds to an independently bounded APC. CR-03E should review the existing parent and named function records against vendor deployment manuals, product packaging and release-specific architecture documentation.

The existing records remain unchanged. No inference is made that all vendor functions are independently deployable or that a product suite maps one-to-one to the existing catalogue decomposition.

## 3. Payments and payment processing

### 3.1 Primary vendor sources

| Vendor | Product/system | Official evidence | Evidence supported | Version context and limitation |
|---|---|---|---|---|
| Mastercard | Mastercard Processing, issuer processing platform | https://www.mastercard.com/gb/en/business/mastercard-processing.html | Card lifecycle management, authorisation engine, clearing and settlement, issuer processing and tokenisation | Public product page; no immutable software release identifier |
| Mastercard | Mastercard Switching Services | https://www.mastercard.com/eea/switching-services/our-technology/transaction.html | Network switching and transaction processing; distinct Authorization Platform, Global Clearing Management System (GCMS) and Settlement Account Management (SAM) system | Public technical overview; named systems are distinct responsibilities within Mastercard's network |
| FIS | FIS Total Issuing Solutions / TS2 | https://www.fisglobal.com/products/total-issuing | Issuer processing platform, card programme lifecycle, authorisation controls, risk/fraud, API-first and cloud-native platform claims | Public product page; product family names are stated, but release identifier is not |
| ACI Worldwide | UP Retail Payments / UP BASE24-eps / UP Framework | https://investor.aciworldwide.com/news-releases/news-release-details/aci-worldwide-introduces-retail-payments-providing-industrys | Retail payment platform combining BASE24, UP BASE24-eps and UP Framework; orchestration across payment types, channels, currencies and networks | Official announcement dated 2016-01-20; older product announcement, supplemented by later official customer announcements |
| ACI Worldwide | UP Retail Payments, deployed at Capitec | https://investor.aciworldwide.com/node/20581/pdf | Official customer implementation evidence for payment processing, payment orchestration and tokenisation | Customer implementation announcement; does not establish all internal module boundaries |
| Worldline | Merchant Acquiring | https://worldline.com/en/home/main-navigation/solutions/merchants/acquiring | Merchant acquiring, authorisation, routing, settlement and payout for cards, wallets and A2A payments | Public product page; no immutable software release identifier |

### 3.2 Responsibility mapping

| Candidate responsibility group | Vendor evidence | Baseline correspondence | Corroboration status | Assessment |
|---|---|---|---|---|
| Issuer processing platform | Mastercard Processing; FIS Total Issuing; ACI UP Retail Payments | Existing broader record: `dea:information-system-component-payment-processing-platform`; baseline path family includes `entities/v1-alpha/components/core-operations/components/dea:information-system-component-payment-processing-platform-p6/` | **Multi-vendor evidence, threshold not met** | Mastercard and FIS explicitly describe issuer-processing platforms. ACI UP Retail Payments is broader retail payment processing and does not establish an identical issuer-only boundary. Do not count it as a third issuer processor without further evidence. |
| Retail payment processing / switching | ACI UP Retail Payments; Mastercard Switching Services | Existing payment processing and card-network records; see CR-03C baseline paths and identifiers | **Multi-vendor evidence, threshold not met** | ACI and Mastercard document distinct processing/switching systems. A third vendor's comparable switching platform must be sourced before a corroboration claim. Mastercard's network operator role and processing systems must remain distinct. |
| Merchant acquiring platform | Worldline Merchant Acquiring; ACI UP Retail Payments | Existing `dea:information-system-component-payment-processing-platform` and card-payment network family are broader correspondences only | **Multi-vendor evidence, threshold not met** | Worldline explicitly describes merchant acquiring. ACI's evidence supports acquiring and authorisation in UP Retail Payments. Need a third independent acquirer implementation and tighter boundary comparison. |
| Payment network authorisation, clearing and settlement | Mastercard Authorization Platform, GCMS and SAM; ACI UP Retail Payments | Existing `dea:information-system-component-card-payment-network` and `dea:information-system-component-card-payment-network-authorization-clearing-settlement` | **Boundary unresolved** | Mastercard's source identifies distinct network systems for authorisation, clearing and settlement. ACI is a processor/platform supplier, not a directly equivalent card scheme network. Avoid treating all payment processing as the same system. |
| Tokenisation | Mastercard Processing; ACI UP Retail Payments customer implementation | Existing `dea:information-system-component-payment-processing-platform-payments-tokenization-component` | **Multi-vendor evidence, threshold not met** | Both sources support tokenisation in payment product contexts, but detailed token-service boundary and exact standards mapping require separate work. |

### 3.3 Payment conclusions

The sources support several distinct payment system responsibilities, but they do not establish one universal payment-processing component. Issuer processing, merchant acquiring, network switching, authorisation, clearing, settlement and tokenisation must remain separate candidate groups. Current evidence is insufficient to claim three-vendor corroboration for issuer processing, acquiring or tokenisation at the required boundary. CR-03E should prioritise those groups for additional product manuals and implementation references.

The Mastercard sources require particular care: Mastercard as a payment network, Mastercard Switching Services and Mastercard Processing issuer services are not the same system identity. The ACI product is a vendor platform; it is not itself a payment scheme. Worldline's acquiring service includes processing but is a broader acquiring responsibility.

## 4. Financial markets and market infrastructure

### 4.1 Primary vendor sources

| Vendor | Product/system | Official evidence | Evidence supported | Version context and limitation |
|---|---|---|---|---|
| Nasdaq | Nasdaq Eqlipse Trading for Exchanges | https://www.nasdaq.com/products/fintech/eqlipse/trading-technology/exchange-matching | Exchange trading system and matching engine across asset classes, deployment models and market operator use cases | Public product page; no immutable release identifier |
| LSEG Technology | Millennium Exchange | https://www.lseg.com/content/dam/lseg/en_us/documents/fact-sheets/millennium-exchange.pdf | Multi-asset, multi-market trading platform, distributed process architecture, matching, gateways, market data publishing and post-trade integration | Official product factsheet V2.0; published file does not expose a current product release number |
| Deutsche Börse Group / Eurex | T7 Trading System | https://www.eurex.com/t7/ | Electronic exchange trading system for derivatives and cash markets | Official product page; functional reference V4.0.2 is available at https://www.eurex.com/resource/blob/248102/87dfd8b551a1b0ee5a55a9c7de0106f5/data/Functional%20Reference.pdf |
| Nasdaq | Nasdaq Eqlipse Clearing | https://www.nasdaq.com/products/fintech/eqlipse/clearing-technology | CCP clearing, risk management and settlement system | Public product page; no immutable release identifier |
| LSEG Markets Technology | Markets Technology Clearing | https://www.lseg.com/content/dam/lseg/en_us/documents/fact-sheets/lseg-markets-technology-clearing-fact-sheet.pdf | Multi-asset clearing and settlement system for CCPs, built on LSEG Markets Technology Advanced Platform | Official product factsheet; no release identifier on the public document |
| Deutsche Börse Group / Eurex | C7 Clearing System | https://www.eurex.com/ec-en/support/technology/c7 | Clearing system for listed and OTC products, derivatives and cash, with common architecture and configurable account structures | Official product support page; no immutable release identifier |
| LSEG | REDI EMS | https://www.lseg.com/en/data-analytics/products/redi-execution-management | Execution management system for trading participants, including order staging, execution, risk, routing and post-trade workflows | Public product page; product scope is participant EMS, not exchange matching engine |
| LSEG | Group Ticker Plant | https://www.londonstockexchange.com/en/markets-products/market-data/group-ticker-plant | Real-time market data feed and distribution platform | Public product page; technical guide should be obtained for component boundary and version |

### 4.2 Responsibility mapping

| Candidate responsibility group | Vendor evidence | Baseline correspondence | Corroboration status | Assessment |
|---|---|---|---|---|
| Exchange trading and matching system | Nasdaq Eqlipse Trading; LSEG Millennium Exchange; Deutsche Börse T7 | No distinct capital-markets APC match identified in CR-03C semantic search across the ten-index baseline | **3-vendor corroborated at exchange trading-system level** | Each vendor documents an exchange trading platform with order matching and market operation scope. T7 is an exchange trading system; LSEG Millennium Exchange and Nasdaq Eqlipse Trading are also trading/matching platforms. Confirm product deployment and version details in CR-03E. |
| CCP clearing system | Nasdaq Eqlipse Clearing; LSEG Markets Technology Clearing; Eurex C7 | No distinct capital-markets APC match identified in CR-03C semantic search | **3-vendor corroborated at CCP clearing-system level** | The three vendors document clearing technology for CCP operations. Keep CCP clearing separate from exchange matching, bilateral post-trade workflows and securities settlement. |
| Execution management system | LSEG REDI EMS | No capital-markets OMS/EMS APC match identified in CR-03C semantic search | **Vendor lead only** | REDI EMS is participant-side execution management. It is not equivalent to exchange matching infrastructure. A minimum of three independent EMS vendors is not yet evidenced in this register. |
| Market data distribution system | LSEG Group Ticker Plant; LSEG Millennium Market Data product family | No distinct capital-markets market-data APC match identified | **Vendor lead only** | Market data feed generation, normalisation, consolidation and distribution require a separate comparison. Do not treat the data feed or FIX/ITCH protocol as a system. |
| CSD/depository system | Nasdaq Eqlipse CSD; LSEG Markets Technology Depository offering | No distinct CSD/depository APC match identified | **Multi-vendor evidence, threshold not met** | Product family evidence exists, but a third independent supplier and exact responsibility comparison are required. |
| Custody and collateral systems | Nasdaq and LSEG portfolio-level references only | No distinct match identified | **Vendor leads only** | Portfolio references are not sufficient for component-level claims. Obtain product-specific manuals and deployment boundaries. |

### 4.3 Financial-market conclusions

Vendor documentation now supports two responsibility-specific families at three-vendor level: exchange trading/matching systems and CCP clearing systems. This materially strengthens the CR-03C no-match discovery leads for capital markets. It does not prove that the catalogue must create new records: CR-03E must first reconcile exact definitions, decomposition, aliases and any records hidden under broader names.

T7 is explicitly a trading system that forwards executed trades to clearing and settlement systems. This is a useful boundary signal: trading and post-trade processing must not be collapsed. LSEG REDI EMS is participant-side execution management, while Millennium Exchange is exchange trading infrastructure. LSEG Group Ticker Plant is market data distribution, not an exchange or trading engine.

## 5. Digital commerce

### 5.1 Primary vendor sources

| Vendor | Product/system | Official evidence | Evidence supported | Version context and limitation |
|---|---|---|---|---|
| Adobe | Adobe Commerce architecture | https://experienceleague.adobe.com/en/docs/commerce/information-center/architecture/overview | Commerce backend, storefront, connected services and integrations | Official documentation last updated 2026-10-20; architecture overview, not a release-specific component manual |
| Adobe | Adobe Commerce implementation architectures | https://experienceleague.adobe.com/en/docs/commerce/information-center/architecture/implementation-architectures | Transaction ownership across Commerce Foundation, catalog, pricing, cart, checkout and orders | Official documentation last updated 2026-10-21 |
| Salesforce | Salesforce B2C Commerce architecture | https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/architecture.html | Commerce Apps framework, backend/frontend extensions, instance and realm model | Official developer documentation; version is not pinned in the retrieved page |
| Salesforce | B2C Commerce architecture overview | https://developer.salesforce.com/docs/commerce/commerce-solutions/guide/get-started.html | Storefront and commerce application infrastructure, development/staging/production instance model | Official developer documentation; no immutable release identifier |
| Shopify | Admin GraphQL Order object, API version 2026-10 | https://shopify.dev/docs/api/admin-graphql/2026-10/objects/Order | Order lifecycle from checkout to fulfilment, including returns, exchanges, refunds and order state | API version 2026-10. This is API-level evidence, not proof of an independently deployable order component |
| Shopify | Admin GraphQL Products query, latest API version | https://shopify.dev/docs/api/admin-graphql/latest/queries/products | Product catalogue data, variants, pricing, inventory, media and availability | API version is latest at retrieval; pin exact API version before release-specific use |
| SAP | SAP Commerce Cloud Order Management Features, version 2205 | https://help.sap.com/docs/SAP_COMMERCE/9d346683b0084da2938be8a285c0c27a/8b446d01866910149e6aab9a9051a4a8.html | Order management built on SAP Commerce Platform, inventory, sourcing, order splitting, fulfilment, returns and refunds | Version 2205 explicitly stated |
| SAP | SAP Commerce Cloud Marketplace Services extension | https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/7e47d40a176d48ba914b50957d003804/58787fc9a88f461ca8364102b063709d.html | Vendor management, product information management and order management extension functionality | Official extension documentation; licensed module boundary must be verified |

### 5.2 Responsibility mapping

| Candidate responsibility group | Vendor evidence | Baseline correspondence | Corroboration status | Assessment |
|---|---|---|---|---|
| Commerce platform | Adobe Commerce; Salesforce B2C Commerce; Shopify platform APIs; SAP Commerce Cloud | Existing parent `dea:information-system-component-e-commerce-platform`; path: `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform/README.md` | **3-vendor corroborated at broad platform level** | Adobe, Salesforce and SAP document commerce application platforms; Shopify product/order API documentation supports broad commerce system responsibilities but is weaker architectural evidence. Treat platform-level corroboration as provisional pending a version-pinned Shopify platform architecture source. |
| Product catalogue management | Adobe Commerce catalog; Shopify Products API; SAP Commerce Cloud marketplace/catalog services | Existing `dea:information-system-component-e-commerce-platform-commerce-orders-catalog-component`; path: `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-commerce-orders-catalog-component/README.md` | **Multi-vendor evidence, threshold not met for component boundary** | Product catalogue capabilities are evidenced, but product data APIs and catalog management functions do not by themselves establish a separate deployable APC. Need implementation architecture evidence across three vendors. |
| Order management and fulfilment | Adobe Commerce transaction ownership; Salesforce B2C Commerce; Shopify Order API; SAP Commerce Cloud Order Management | Existing `dea:information-system-component-e-commerce-platform-commerce-orders`; path: `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-commerce-orders/README.md` | **Multi-vendor evidence, threshold not met for separate APC** | All describe order-related capabilities, but system ownership and module packaging differ. SAP Order Management is an extension/module on the Commerce Platform; Shopify evidence is API-level. No distinct order management APC claim is made. |
| Storefront / experience runtime | Adobe Storefront; Salesforce Storefront Next; Shopify storefront/API ecosystem | Existing e-commerce platform is broad correspondence only | **Boundary unresolved** | Storefront applications, commerce backend systems, hosted runtime and browser code are distinct architectural responsibilities. Additional system and deployment evidence is required. |
| Composable Commerce API | Adobe, Salesforce, Shopify and SAP API surfaces | Existing `dea:information-system-component-e-commerce-platform-composable-commerce-api` and Projection Component descendants | **Not an APC corroboration group** | API contracts and interface surfaces are not evidence of an APC. Preserve the separate CR-03C boundary review. |

### 5.3 Commerce conclusions

Vendor evidence confirms that commerce platforms are implemented by multiple independent suppliers. It also shows that catalog, pricing, cart, checkout, order and fulfilment responsibilities can be split across a backend platform, connected services, APIs, extensions and storefront runtimes. This reinforces the need to preserve the boundary distinction in the existing Composable Commerce API record review.

The broad platform group is a useful CR-03E assessment candidate. The evidence does not support automatic decomposition into new APCs for each feature or API resource.

## 6. Enterprise application platforms

### 6.1 Primary vendor sources

| Vendor | Product/system | Official evidence | Evidence supported | Version context and limitation |
|---|---|---|---|---|
| SAP | SAP S/4HANA On-Premise | https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE | ERP application system based on SAP HANA; installation, upgrade and operation responsibility described | Help Portal identifies Version 2025 Latest; on-premise product scope |
| Oracle | Oracle Fusion Cloud ERP | https://www.oracle.com/erp/ | Cloud ERP suite with Finance, Procurement, Project Management, EPM, SCM and Order Management product families | Public product overview; continuously updated cloud service, no single release identifier on overview |
| Microsoft | Dynamics 365 Finance | https://learn.microsoft.com/en-us/dynamics365/finance/ | Enterprise financial operations application, implementation guidance, deployment, application stack and server architecture documentation | Official documentation landing page; release-specific version should be pinned for component-level follow-up |
| IBM | Maximo Application Suite architecture | https://www.ibm.com/docs/en/masv-and-l/cd?topic=models-maximo-application-suite-architecture | Integrated asset management suite with Maximo Manage, Health, Predict, Monitor and other applications; hybrid-cloud deployment and suite architecture | Official documentation; exact application release should be pinned before deeper component mapping |

### 6.2 Responsibility mapping

| Candidate responsibility group | Vendor evidence | Baseline correspondence | Corroboration status | Assessment |
|---|---|---|---|---|
| ERP / enterprise financial management platform | SAP S/4HANA; Oracle Fusion Cloud ERP; Microsoft Dynamics 365 Finance | Existing ERP parent and financial-accounting component family. Example paths include `entities/v1-alpha/components/core-operations/components/information-system-component-enterprise-resource-planning-erp-system-financial-accounting-ledger-accounting-component/README.md` and `.../payment-engine-component/README.md` | **3-vendor corroborated at broad ERP/financial-management system level** | Three distinct vendors document enterprise application products. Microsoft Dynamics 365 Finance is finance-focused rather than a full ERP suite; do not claim equivalence for every ERP module. Narrow candidate groups require separate comparison. |
| Enterprise asset management | IBM Maximo Application Suite | No single canonical match asserted in this register | **Vendor lead only** | The source describes an integrated suite and constituent applications. Search the baseline for EAM, CMMS, asset lifecycle, maintenance management and asset performance management synonyms before concluding no match. |
| Finance and accounting subcomponents | SAP S/4HANA; Oracle Fusion Cloud ERP; Microsoft Dynamics 365 Finance | Existing ERP financial accounting, ledger, invoice, billing, collections, payment engine and journal-entry records | **Multi-vendor evidence; subcomponent boundaries unresolved** | Vendor suite capabilities do not prove one-to-one correspondence with the current detailed catalogue decomposition. Inspect product-specific application architecture and deployment boundaries before candidate-level corroboration. |
| Procurement and supply chain applications | Oracle Fusion Cloud Procurement and SCM; SAP S/4HANA sourcing/procurement; Microsoft product-family leads not detailed in this source set | Existing enterprise and supply-chain records require exact semantic matching | **Vendor leads only** | Obtain version-pinned product architecture and module deployment documentation from each vendor. Do not infer component coverage from a suite feature list. |

### 6.3 Enterprise conclusions

The three vendor sources support the existence of independent ERP and enterprise financial-management systems. They do not justify mapping each product module to an existing APC or creating one component per line-of-business feature. The IBM Maximo evidence provides an additional industry-system lead, but a broader multi-vendor EAM comparison is still required.

## 7. Cross-domain corroboration summary

| Responsibility-specific group | Distinct vendors evidenced | Status | Main limitation / next action |
|---|---:|---|---|
| 5G core system platform | 3 | 3-vendor corroborated at system-platform level | Obtain vendor release-specific architecture manuals; do not infer per-NF corroboration |
| Individual AMF / SMF / UPF implementations | Vendor family evidence from 3; product-specific NF manuals not yet captured | Not yet corroborated at NF boundary | Obtain specific vendor NF product and deployment documentation |
| Issuer processing | 2 clearly comparable, 1 broader adjacent platform | Threshold not met | Obtain third issuer-processing vendor evidence with matching responsibility |
| Merchant acquiring | 2 | Threshold not met | Obtain third acquirer platform source |
| Payment network switching / processing | 2, with different network and processor roles | Threshold not met | Add independent switch product and separate network/operator boundary |
| Payment tokenisation | 2 | Threshold not met | Pin exact EMV payment tokenisation specification and third vendor system evidence |
| Exchange trading / matching system | 3 | 3-vendor corroborated at exchange trading-system level | Obtain current versioned technical specifications and deployment references |
| CCP clearing system | 3 | 3-vendor corroborated at CCP clearing-system level | Pin current product releases and technical deployment boundaries |
| Execution management system | 1 | Vendor lead only | Add at least two independent participant-side EMS products |
| Market data distribution | 1 clear product source | Vendor lead only | Add independent market data plant/feed system sources |
| CSD/depository system | 2 | Threshold not met | Add third independent CSD platform source |
| Commerce platform | 3 strong vendor families, Shopify architecture evidence weaker | Provisional platform-level corroboration | Pin Shopify system architecture source and compare deployment boundaries |
| Product catalogue management | 3 vendor capabilities | Threshold not met at APC boundary | Obtain implementation boundary and deployment evidence |
| Order management / fulfilment | 4 vendor capabilities | Threshold not met at separate APC boundary | Compare whether each is a separately deployable system or platform module |
| ERP / enterprise financial management | 3 | 3-vendor corroborated at broad system level | Separate ERP suite from finance application and assess module granularity |
| Enterprise asset management | 1 | Vendor lead only | Add at least two independent EAM system sources |

## 8. Existing-record correspondence and boundary controls

The following existing records are important correspondences for CR-03E. These are not declarations of semantic equivalence and do not change current catalogue state.

| Canonical record or family | Baseline path / reference | Vendor evidence relevance | CR-03D disposition |
|---|---|---|---|
| Mobile Core Network EPC/5GC | `entities/v1-alpha/components/core-operations/components/information-system-component-mobile-core-network-epc-5gc/README.md` | Ericsson 5G Core, Nokia 5G Core, Samsung Cloud Native Core | Existing parent; review product scope and decomposition |
| AMF | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-access-and-mobility-management-function-amf-component/README.md` | 5GC vendor product families | Existing record; NF-specific evidence incomplete |
| SMF | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-session-management-function-smf-component/README.md` | 5GC vendor product families | Existing record; NF-specific evidence incomplete |
| UPF | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-user-plane-function-upf-component/README.md` | 5GC vendor product families and Samsung Compact Core | Existing record; NF-specific evidence incomplete |
| Payment Processing Platform | `entities/v1-alpha/components/core-operations/components/dea:information-system-component-payment-processing-platform-p6/README.md` | Mastercard Processing, FIS Total Issuing, ACI UP Retail Payments, Worldline acquiring | Existing broad record; do not treat adjacent products as equivalent |
| Card Payment Network | `entities/v1-alpha/components/core-operations/components/information-system-component-card-payment-network/README.md` | Mastercard Switching Services | Existing broad record; distinguish network from issuer processor |
| Card authorisation, clearing and settlement | `entities/v1-alpha/components/core-operations/components/information-system-component-card-payment-network-authorization-clearing-settlement/README.md` | Mastercard Authorization Platform, GCMS and SAM | Existing group; inspect internal decomposition and product boundary |
| E-Commerce Platform | `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform/README.md` | Adobe Commerce, Salesforce B2C Commerce, Shopify, SAP Commerce Cloud | Existing parent; broad system-level correspondence |
| Commerce & Orders | `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-commerce-orders/README.md` | Vendor order and fulfilment capabilities | Existing group; do not infer distinct deployable subcomponents |
| Catalogue Component | `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-commerce-orders-catalog-component/README.md` | Adobe catalog, Shopify product model, SAP marketplace services | Existing record; component boundary requires review |
| Composable Commerce API | `entities/v1-alpha/components/customer-experience/components/information-system-component-e-commerce-platform-composable-commerce-api/README.md` | Vendor API surfaces | Boundary review only; APIs are not automatically APCs |
| Financial Messaging Network | `entities/v1-alpha/components/partner-integration/components/information-system-component-financial-messaging-network/README.md` | No new product evidence changes existing IGC disposition | Retain IntegrationComponent pending separate governance |

## 9. No-match leads and residual evidence actions

| Lead | Current evidence position | Required action in CR-03E or a later research task |
|---|---|---|
| Capital-markets exchange trading system | Three vendor systems evidenced; no distinct baseline APC identified in CR-03C | Re-run semantic match against full current baseline and inspect broad platform records before proposing any admission |
| CCP clearing system | Three vendor systems evidenced; no distinct baseline APC identified in CR-03C | Search for clearing, CCP, central counterparty, derivatives clearing, risk and settlement synonyms across all ten indexes |
| Execution management system | One vendor product (LSEG REDI EMS) | Find two independent EMS products and compare participant-side order/execution responsibilities |
| Market data distribution | LSEG Group Ticker Plant evidence | Find independent market data plant, feed normalisation and distribution systems |
| CSD/depository | Nasdaq and LSEG product evidence | Find a third independent CSD/depository system and establish exact securities settlement boundary |
| Issuer processing | Mastercard and FIS direct evidence; ACI adjacent | Find a third issuer processing platform with explicit card lifecycle and authorisation responsibility |
| Merchant acquiring | Worldline and ACI evidence | Find a third independent merchant acquiring system |
| Payment switching | Mastercard and ACI evidence | Add independent switching system documentation and keep scheme network role separate |
| Payment tokenisation | Mastercard and ACI evidence | Pin exact EMV payment tokenisation publication and vendor token-service manuals |
| Individual 5GC network functions | Product-family evidence only | Obtain versioned vendor NF deployment documentation for AMF, SMF, UPF and other functions |
| O-RAN RIC implementations | Not covered in this first vendor evidence pass | Add RIC product documentation in a dedicated follow-up; retain CR-03C facet review separately |
| Enterprise asset management | IBM Maximo only | Add two independent EAM products and inspect baseline semantic coverage |
| Commerce platform architecture | Adobe, Salesforce, SAP and Shopify API evidence | Pin Shopify platform architecture and versioned vendor deployment documents |
| Commerce subcomponents | Product/catalog/order capabilities across several vendors | Distinguish platform modules from separately deployable APCs using technical architecture manuals |
| ERP subcomponents | SAP, Oracle and Microsoft suite evidence | Obtain versioned application/module architecture evidence; avoid broad-suite-to-component inference |

## 10. Source limitations and confidence

1. Public product pages often omit software release identifiers. Where absent, this register records the page as retrieved on 2026-12-28 and does not invent a product version.
2. A vendor may document a logical function as part of a platform without exposing its software packaging, deployment, replacement or lifecycle boundary.
3. Vendor marketing pages can establish that a named product exists and describe broad responsibilities, but are weaker than product manuals, technical architecture guides and versioned release notes.
4. Some official API documentation (notably Shopify Admin GraphQL) proves application data and workflow semantics, not the existence of a separately deployable component.
5. Financial-market vendor products must be compared by market role. Exchange trading, participant EMS, market data, CCP clearing and CSD/depository systems are distinct.
6. A three-vendor platform-level corroboration result is not an admission decision and does not establish all child components.
7. No TM Forum or TM Forum-derived material was used.

## 11. CR-03E priority order

1. Assess exchange trading and CCP clearing as the strongest new domain-level candidate families, beginning with complete baseline semantic reconciliation and current technical product manuals.
2. Assess the 5G core system platform family and determine whether existing parent and child records have defensible vendor deployment boundaries. Do not create one record per logical network function without the NF-level test.
3. Resolve issuer processing, merchant acquiring, switching and tokenisation as separate payment candidate groups; close the missing third-vendor evidence.
4. Assess commerce platform correspondence and revisit the Catalogue Component and Composable Commerce API boundaries without assuming new APCs.
5. Expand participant EMS, market data, CSD/depository and EAM evidence.
6. Review ERP and finance subcomponent granularity against actual vendor deployment boundaries and the existing detailed catalogue records.

## 12. Governance statement

This register is research evidence under CR-IS-CAT-03D. It does not modify canonical entity declarations, IDs, names, types, lifecycle, taxonomy, allocation or relationships. All admission decisions require CR-03E assessment and a separate controlled admission tranche. The canonical metamodel remains authoritative. TM Forum and TM Forum-derived sources remain excluded.

---

End of CR-IS-CAT-03D vendor-system and product evidence register.
