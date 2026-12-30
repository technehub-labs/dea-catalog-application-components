# CR-IS-CAT-03E candidate assessment register

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03E |
| **Status** | Initial assessment register, proposed |
| **Starting snapshot** | `8ac805a962db3ac1bfde238c737294f6c98965ab` |
| **Immutable CR-03B baseline** | `ff60035f8e3315f25e4b84588d3cfe8c591e4256` |
| **CR-03C evidence merge** | `b2a7a1876fc04809fd005c0ffa92bc8417c66190` |
| **CR-03D evidence merge** | `8ac805a962db3ac1bfde238c737294f6c98965ab` |
| **Retrieval date** | 2026-12-28 |
| **TM Forum** | Excluded |

## 1. Register method and limits

This register begins the candidate-level reconciliation. It uses the ten domain index files at the CR-03E starting snapshot and records direct baseline matches and likely semantic neighbours. It does not treat a lexical scan as a completed semantic no-match. Before finalising any candidate, inspect the complete README and YAML definitions, relationships, parent and child records, and relevant cross-catalogue references.

Candidate decisions must use the CR-03A evidence hierarchy. Three-vendor corroboration is recorded only at the exact responsibility level evidenced. It does not establish APC eligibility or admission by itself.

## 2. Ten-index inventory references

| Domain | Exact index path |
|---|---|
| AI Native | `entities/v1-alpha/components/ai-native/index.yaml` |
| Core Operations | `entities/v1-alpha/components/core-operations/index.yaml` |
| Customer Experience | `entities/v1-alpha/components/customer-experience/index.yaml` |
| Data and Analytics | `entities/v1-alpha/components/data-and-analytics/index.yaml` |
| Development Platform | `entities/v1-alpha/components/development-platform/index.yaml` |
| Employee Experience | `entities/v1-alpha/components/employee-experience/index.yaml` |
| Integration | `entities/v1-alpha/components/integration/index.yaml` |
| Observability | `entities/v1-alpha/components/observability/index.yaml` |
| Partner Integration | `entities/v1-alpha/components/partner-integration/index.yaml` |
| Security | `entities/v1-alpha/components/security/index.yaml` |

## 3. Candidate correspondence ledger

### 3.1 Exchange trading and matching

| Item | Evidence |
|---|---|
| Candidate responsibility | Exchange-side trading system and order matching engine |
| CR-03D vendor evidence | Nasdaq Eqlipse Trading; LSEG Millennium Exchange; Deutsche Börse/Eurex T7 |
| Vendor threshold | Three distinct vendors at exchange trading-system level, as assessed in CR-03D |
| Direct baseline record | No direct exchange trading/matching record surfaced in the initial index-level scan |
| Relevant baseline neighbour | `dea:information-system-component-order-management-system`, Core Operations index, `entities/v1-alpha/components/core-operations/index.yaml`, record path `entities/v1-alpha/components/core-operations/components/information-system-component-order-management-system/README.md` |
| Additional neighbour | `dea:information-system-component-order-management-orchestrator`, Core Operations index, record path `entities/v1-alpha/components/core-operations/components/information-system-component-order-management-orchestrator/README.md` |
| Non-equivalence to preserve | Participant OMS/EMS is not exchange-side matching infrastructure. A matching engine is not merely an order workflow or routing service. |
| Initial disposition | High-priority candidate assessment; no admission decision |
| Completion action | Read both existing record definitions and compare their stated scope, architecture and composition with the three exchange products. Search all indexes and descendants for matching, trading venue, market operator, order book, exchange platform and matching engine synonyms. |

### 3.2 CCP clearing

| Item | Evidence |
|---|---|
| Candidate responsibility | Central counterparty clearing system |
| CR-03D vendor evidence | Nasdaq Eqlipse Clearing; LSEG Markets Technology Clearing; Eurex C7 |
| Vendor threshold | Three distinct vendors at CCP clearing-system level, as assessed in CR-03D |
| Direct baseline record | No direct CCP/financial-market clearing system record surfaced in the initial index-level scan |
| Relevant neighbour 1 | `dea:information-system-component-card-payment-network-authorization-clearing-settlement`, Core Operations index, record path `entities/v1-alpha/components/core-operations/components/information-system-component-card-payment-network-authorization-clearing-settlement/README.md` |
| Relevant neighbour 2 | `dea:information-system-component-enterprise-resource-planning-erp-system-financial-accounting-settlement-component`, Core Operations index, record path `entities/v1-alpha/components/core-operations/components/information-system-component-enterprise-resource-planning-erp-system-financial-accounting-settlement-component/README.md` |
| Relevant neighbour 3 | `dea:information-system-component-claims-clearinghouse-component`, Partner Integration index, record path `entities/v1-alpha/components/partner-integration/components/dea:information-system-component-claims-clearinghouse-component/README.md` |
| Non-equivalence to preserve | Card payment clearing, ERP settlement and healthcare claims clearing are not CCP clearing systems. Exchange matching, CCP clearing and CSD securities settlement remain distinct. |
| Initial disposition | High-priority candidate assessment; no admission decision |
| Completion action | Inspect all neighbour definitions. Search clearing, CCP, central counterparty, derivatives clearing, margin, default management, novation, securities settlement and post-trade terms across all ten indexes and referenced record content. |

### 3.3 Mobile core and 5GC functions

| Item | Evidence |
|---|---|
| Candidate responsibility | Vendor mobile core system and implementation of 5GC/EPC functions |
| CR-03D vendor evidence | Ericsson 5G Core; Nokia 5G Core; Samsung Cloud Native Core |
| Vendor threshold | Three distinct vendors at 5G core system-platform level; not established at each NF implementation boundary |
| Existing parent | `dea:information-system-component-mobile-core-network-epc-5gc`, Core Operations index, record path `entities/v1-alpha/components/core-operations/components/information-system-component-mobile-core-network-epc-5gc/README.md` |
| Existing decomposition | Charging Function; Online Charging Component; Mobility & Session Management; Access & Mobility Component; Policy Control; Policy Engine Component; Subscriber Data Management; Subscriber Repository Component |
| Additional existing records | Radio Access Network, Cell & Radio Resource Management, Radio Resource Component, Handover & Mobility Optimization, Mobility Component, Self-Organizing Network and SON Engine Component |
| Initial disposition | Existing coverage; decomposition and implementation-boundary review |
| Completion action | Inspect parent and child YAML/README for type, component_kind, level, relationships and definition. Map existing broad functions to AMF, SMF, UPF, NRF, PCF, UDM, UDR, AUSF, NEF, NSSF and CHF only where evidence supports it. Keep EPC/PCRF separate from 5GC/PCF. |
| Guardrail | Do not create an APC per 3GPP NF solely because a vendor lists the function. Establish vendor-specific deployability, packaging and lifecycle boundary. |

### 3.4 Payments

| Item | Evidence |
|---|---|
| Candidate responsibilities | Issuer processing; merchant acquiring; scheme/network switching; payment orchestration; tokenisation; fraud/risk; clearing/settlement; instant/A2A |
| CR-03D vendor evidence | Mastercard Processing and Switching Services; FIS Total Issuing; ACI UP Retail Payments; Worldline Merchant Acquiring |
| Existing parent/neighbours | Card Payment Network; Authorization, Clearing & Settlement (Card Payment Network); Auth Component; Payment Processing Platform; Core Banking System; Deposits & Payments; Payments & Financial Messaging; SEPA Component; ERP Payment Engine, Payment Format, Payment Proposal, Reconciliation and Settlement Components |
| Key exact IDs | `dea:information-system-component-card-payment-network`; `dea:information-system-component-card-payment-network-authorization-clearing-settlement`; `dea:information-system-component-payment-processing-platform`; `dea:information-system-component-core-banking-system`; `dea:information-system-component-core-banking-system-deposits-payments`; `dea:information-system-component-core-banking-system-payments-financial-messaging` |
| Key index paths | `entities/v1-alpha/components/core-operations/index.yaml` |
| Initial disposition | Existing broad coverage plus evidence-insufficient responsibility-specific leads |
| Completion action | Inspect each existing record's semantics and descendants. Keep issuer processing separate from scheme/network switching and merchant acquiring. Obtain directly comparable third-vendor primary evidence for each responsibility before claiming threshold. |
| Guardrail | Existing Payment Processing Platform is not proof that all payment subdomains are already represented. Conversely, a vendor feature or product suite module is not automatically a new APC. |

### 3.5 Digital commerce

| Item | Evidence |
|---|---|
| Candidate responsibilities | Commerce platform; catalogue management; pricing; cart/checkout; order management; inventory; fulfilment; storefront; marketplace |
| CR-03D vendor evidence | Adobe Commerce; Salesforce B2C Commerce; Shopify; SAP Commerce Cloud |
| Existing parent | `dea:information-system-component-e-commerce-platform` |
| Existing group | `dea:information-system-component-e-commerce-platform-commerce-orders` |
| Existing catalogue record | `dea:information-system-component-e-commerce-platform-commerce-orders-catalog-component` |
| Existing API record | `dea:information-system-component-e-commerce-platform-composable-commerce-api` |
| Existing API descendant | `dea:information-system-component-e-commerce-platform-composable-commerce-api-projection-component` |
| Index path | `entities/v1-alpha/components/customer-experience/index.yaml` |
| Initial disposition | Existing coverage; boundary and granularity review |
| Completion action | Inspect full README/YAML definitions and descendant tree. Compare platform backend, transaction system of record, storefront runtime, separately deployable services and APIs. Do not treat GraphQL resources, product features or extension packages as APCs by default. |

### 3.6 ERP and enterprise applications

| Item | Evidence |
|---|---|
| Candidate responsibilities | ERP system; financial management; finance subcomponents; procurement; supply chain; enterprise asset management |
| CR-03D vendor evidence | SAP S/4HANA; Oracle Fusion Cloud ERP; Microsoft Dynamics 365 Finance; IBM Maximo Application Suite |
| Existing parent | `dea:information-system-component-enterprise-resource-planning-erp-system` |
| Existing finance group | `dea:information-system-component-enterprise-resource-planning-erp-system-financial-accounting` |
| Existing finance descendants | Billing, Collections, Cost Center, Invoice, Invoice Processing, Journal Entry, Journal Import, Ledger Accounting, Payment Engine, Payment Format, Payment Proposal, Reconciliation, Requisition, Settlement, Tax and Voucher Components |
| Additional existing enterprise families | CRM Customer Service & Marketing in Customer Experience; Core Banking System in Core Operations; HCM under ERP in Core Operations and employee-facing HCM descendants in Employee Experience |
| Index paths | `entities/v1-alpha/components/core-operations/index.yaml`; `entities/v1-alpha/components/customer-experience/index.yaml`; `entities/v1-alpha/components/employee-experience/index.yaml` |
| Initial disposition | Existing ERP/CRM/HCM/finance coverage; asset-management evidence insufficient |
| Completion action | Inspect parent and child definitions. Map vendor products to the existing system and component boundaries; do not map suite modules to APCs without deployment and lifecycle evidence. Search all ten indexes for EAM, CMMS, asset lifecycle, maintenance, work management and asset performance synonyms. |

### 3.7 O-RAN RIC and financial messaging

| Item | Evidence |
|---|---|
| O-RAN records | Near-RT RIC and Non-RT RIC |
| O-RAN index | `entities/v1-alpha/components/data-and-analytics/index.yaml` |
| O-RAN disposition | Classification review required due to CR-03C facet mismatch observation; vendor corroboration not completed in CR-03D |
| Financial messaging record | `dea:information-system-component-financial-messaging-network` |
| Financial messaging index | `entities/v1-alpha/components/partner-integration/index.yaml` |
| Financial messaging descendants | Messaging & Connectivity; Standards Component and its atomic descendants |
| Financial messaging disposition | Preserve IntegrationComponent pending separate classification governance. Not an APC admission candidate in CR-03E. |

## 4. Other index-level semantic neighbours

The initial scan identified additional records that must not be mistaken for the candidate families merely because their names share a term:

| Record | Domain | Why it is not equivalent by name alone |
|---|---|---|
| Order Management System | Core Operations | Generic order-management responsibility; inspect definition before deciding whether it includes exchange-side matching or only enterprise order lifecycle. |
| Order Management Orchestrator | Core Operations | Orchestration responsibility, not necessarily a transactional OMS or exchange matching engine. |
| Card Payment Network Authorization, Clearing & Settlement | Core Operations | Card network processing boundary, not CCP clearing for financial markets. |
| ERP Settlement Component | Core Operations | ERP accounting settlement, not market infrastructure clearing. |
| Claims Clearinghouse Component | Partner Integration | Claims adjudication/clearing context; not a central counterparty. |
| Partner Portal Settlement | Partner Integration | Partner settlement workflow, not CCP clearing or securities settlement. |
| Financial Messaging Network | Partner Integration | Existing IntegrationComponent; messaging/connectivity, not financial market trading or clearing. |
| Carrier Ethernet Switching & Bridging Component | Integration | Network switching/bridging infrastructure, not payment or exchange switching software. |
| Identity Broker Token Issuer | Security | Identity/security token issuance, not payment tokenisation. |
| Data Warehouse Catalog and Data Catalog & Governance Component | Data and Analytics | Data cataloguing/governance, not commerce product catalogue management. |

## 5. Initial candidate decision summary

| Candidate group | Initial status | Priority | Reason |
|---|---|---|---|
| Exchange trading and matching | High-priority candidate assessment | P1 | Three vendor systems evidenced; no direct baseline match in initial index scan; generic OMS neighbours require full definition review. |
| CCP clearing | High-priority candidate assessment | P1 | Three vendor systems evidenced; existing clearing/settlement records have different market roles. |
| Mobile core | Existing coverage, granularity review | P1 | Mobile Core Network EPC/5GC parent and functional decomposition already present. |
| Issuer processing | Evidence insufficient | P1 | Two direct vendor sources; third source is adjacent rather than issuer-only. |
| Merchant acquiring | Evidence insufficient | P1 | CR-03D did not establish three comparable acquirer platforms. |
| Payment switching | Boundary unresolved | P2 | Scheme/network and processing system roles require sharper separation. |
| Payment tokenisation | Existing coverage, evidence incomplete | P2 | Existing tokenisation component; CR-03D evidence and standards edition insufficient for new admission. |
| Commerce platform | Existing coverage | P2 | E-Commerce Platform parent already exists; product evidence validates correspondence. |
| Commerce catalogue/order functions | Existing coverage, granularity review | P2 | Existing Catalog Component and Commerce & Orders group; no basis to create one APC per feature/API. |
| ERP/finance | Existing coverage, granularity review | P2 | ERP and detailed finance decomposition already exist. |
| O-RAN RIC | Classification review required | P2 | Existing records; apparent facet alignment issue remains separate. |
| Participant EMS | Evidence insufficient | P3 | One vendor product in CR-03D; distinguish from exchange matching. |
| Market data distribution | Evidence insufficient | P3 | One clear product lead in CR-03D. |
| CSD/depository | Evidence insufficient | P3 | Two vendor leads in CR-03D. |
| Enterprise asset management | Evidence insufficient | P3 | One vendor lead and full baseline semantic search still required. |
| Financial messaging | Separate IGC classification review | Separate | Existing IntegrationComponent classification preserved. |

## 6. Required record-level review checklist

For each relevant baseline record, the CR-03E completion pass must capture:
- canonical ID, name, type, component_kind and F-level;
- lifecycle and domain allocation;
- README definition and intended system boundary;
- parent/child composition and relationship semantics;
- relevant cross-catalogue references;
- vendor product correspondence and any non-equivalence;
- final candidate disposition and evidence confidence.

Do not mark the CR-03E candidate assessment complete until this checklist has been performed for the candidate's likely existing matches and semantic neighbours.

## 7. CR-03F+ tranche recommendation

1. **Potential first admission tranche:** exchange trading/matching system and CCP clearing system, but only after record-level semantic reconciliation and confirmation that the current broad OMS, clearing, settlement and claims records do not already cover the concepts.
2. **Mobile core follow-up:** refine correspondence and vendor deployment evidence for existing core and function records. New records only if a distinct deployable boundary is proven and not already represented.
3. **Payments follow-up:** separate issuer processing, acquiring, switching and tokenisation. Close vendor evidence gaps before admission.
4. **Commerce and ERP:** prioritise definition/coverage precision over adding new records. Existing parents and decompositions may already cover the system responsibilities.
5. **Further discovery:** EMS, market data, CSD/depository, EAM and O-RAN RIC. Maintain separate classification governance where required.

This is a sequencing recommendation only. It does not authorise catalogue entity mutations.

## 8. Governance

This register is an initial CR-03E assessment artifact. Initial index-level scan results are not final semantic no-match certificates. All entity files remain unchanged. No candidate is admitted by this register. TM Forum and TM Forum-derived sources remain excluded.

---

End of CR-IS-CAT-03E candidate assessment register.
