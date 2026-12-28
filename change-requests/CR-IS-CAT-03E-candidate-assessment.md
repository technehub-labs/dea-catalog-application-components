# CR-IS-CAT-03E: Candidate assessment and prioritisation

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03E |
| **Title** | Candidate assessment and prioritisation |
| **Status** | Proposed |
| **Type** | Evidence-led semantic assessment and prioritisation |
| **Repository** | technehub-labs/dea-catalog-application-components |
| **Parent programme** | CR-IS-CAT-03 |
| **Issue** | [#26](https://github.com/technehub-labs/dea-catalog-application-components/issues/26) |
| **Depends on** | CR-IS-CAT-03A through CR-IS-CAT-03D |
| **Baseline** | `8ac805a962db3ac1bfde238c737294f6c98965ab` |
| **Author** | Emmanuel A. Otchere |
| **Date** | 2026-12-28 |

## 1. Purpose

CR-IS-CAT-03E assesses the evidence produced by CR-03C and CR-03D against the complete existing Information System Component catalogue. It determines whether each responsibility-specific candidate is already represented, overlaps an existing record, is a distinct but insufficiently evidenced lead, requires a separate classification decision, or is eligible for a controlled admission proposal.

This is not an admission CR. No catalogue entity is created or changed. A three-vendor result is necessary under the programme's admission policy but is not sufficient: metamodel eligibility, boundary comparability, baseline reconciliation and duplicate/overlap analysis remain mandatory.

## 2. Immutable baselines and authorities

- CR-03B inventory baseline: `ff60035f8e3315f25e4b84588d3cfe8c591e4256`.
- CR-03C completion evidence: PR #24 merge `b2a7a1876fc04809fd005c0ffa92bc8417c66190`.
- CR-03D vendor evidence: PR #25 merge `8ac805a962db3ac1bfde238c737294f6c98965ab`.
- CR-03E starting main snapshot: `8ac805a962db3ac1bfde238c737294f6c98965ab`.
- Canonical semantic authority: current `dea-metamodel`.
- CR-03A evidence hierarchy and three-distinct-vendor rule apply.
- TM Forum and all TM Forum-derived material are excluded.

The CR-03B baseline remains the reference population for coverage assertions. The CR-03E starting snapshot is used to identify any intervening changes. If the two differ, the register must distinguish baseline identity from current state and explain any effect on the assessment.

## 3. Assessment method

### 3.1 Baseline reconciliation

Assess all ten domain indexes, their referenced records, parent records, descendants and relevant README definitions. Search terms include canonical names, identifiers, synonyms, acronyms, vendor-independent system names, responsibility descriptions and decomposition labels. Keyword absence is not proof of semantic absence.

### 3.2 Metamodel eligibility

For each candidate, explicitly test whether the proposed subject is an Information System Component and whether its specialisation is ApplicationComponent, IntegrationComponent or AIComponent. Distinguish it from:

- a business capability, business process or information system function;
- an information system service or API/interface;
- a standard, protocol, message schema or data model;
- a logical network function or architecture node without implementation boundary evidence;
- infrastructure, hosting, container platform or network resource;
- a feature, module, workflow, configuration, extension or commercial bundle that lacks a distinct component boundary.

### 3.3 Vendor evidence comparability

Compare vendor products only at the same responsibility level. A platform-level comparison does not establish a component-level equivalence. Vendor counts must be distinct organisations and backed by primary implementation evidence. Adjacent responsibilities are not combined to reach three vendors.

### 3.4 Candidate dispositions

Use one of these statuses:

- **Existing coverage:** existing record or decomposition adequately represents the concept.
- **Existing coverage, granularity review:** relevant record exists but its scope or decomposition may need a separate governed review.
- **No distinct candidate established:** evidence does not justify a new canonical record.
- **Candidate for controlled admission:** metamodel eligibility, boundary, baseline uniqueness and required evidence are established; a later admission CR is still required.
- **Evidence insufficient:** additional primary vendor or implementation evidence is required.
- **Boundary unresolved:** product or system boundary is not sufficiently distinct.
- **Classification review required:** existing type, facet or semantic classification must be reviewed under separate governance.

## 4. Candidate assessment

### 4.1 Capital-markets exchange trading and matching

CR-03D documents Nasdaq Eqlipse Trading, LSEG Millennium Exchange and Deutsche Börse/Eurex T7. Their stated responsibility is exchange-side trading and order matching. The three-vendor result is at the exchange trading-system level only.

The baseline has a generic `Order Management System` record and an `Order Management Orchestrator` record in Core Operations. Neither name alone establishes exchange matching. The candidate must be compared with both records' complete README definitions and relationship context before any new candidate is considered. Participant-side OMS/EMS and central exchange matching remain distinct.

**Initial disposition:** Evidence sufficient for a high-priority candidate assessment; no admission decision. Proceed to full semantic and decomposition review. A candidate for a separate exchange trading/matching APC may be advanced only if the existing order management records do not already cover the system responsibility.

### 4.2 CCP clearing systems

CR-03D documents Nasdaq Eqlipse Clearing, LSEG Markets Technology Clearing and Eurex C7 as CCP clearing products. This is a distinct responsibility from exchange matching, participant execution management, securities settlement and CSD/depository services.

The baseline includes:
- Card Payment Network Authorization, Clearing & Settlement and its Auth Component in Core Operations.
- ERP Financial Accounting Settlement Component.
- Partner Portal Settlement.
- Claims Clearinghouse Component, whose domain is claims rather than financial-market CCP clearing.
- Generic Order Management System and Order Management Orchestrator.

These are potential lexical or functional neighbours, not semantic equivalents by default. Inspect their definitions and composition before recording a final no-match.

**Initial disposition:** Evidence sufficient for a high-priority candidate assessment; no admission decision. Full semantic review must establish whether a distinct CCP clearing-system APC is absent.

### 4.3 Mobile core and 5GC functions

The baseline already contains a Mobile Core Network (EPC/5GC) parent and a decomposition including Charging Function, Mobility & Session Management, Access & Mobility Component, Policy Control, Policy Engine, Subscriber Data Management and Subscriber Repository. It also contains Radio Access Network, Cell & Radio Resource Management, Handover & Mobility Optimization, Self-Organizing Network and SON Engine records.

CR-03D vendor evidence from Ericsson, Nokia and Samsung corroborates 5G core system platforms. It does not independently corroborate deployable boundaries for every AMF, SMF, UPF, NRF, PCF, UDM, UDR, AUSF, NEF, NSSF and CHF function. Several current records are named by broader responsibility rather than by 3GPP NF acronym. The mapping must be assessed before concluding that an individual NF record is missing or duplicated.

**Initial disposition:** Existing coverage at mobile-core and selected functional-group level; granularity and vendor-boundary review required. Do not add one record per 3GPP NF by default. Keep EPC/PCRF distinct from 5GC/PCF. Review O-RAN RIC separately under classification governance.

### 4.4 Payments

The baseline includes Card Payment Network, Authorization, Clearing & Settlement (Card Payment Network), Auth Component, Payment Processing Platform, Core Banking System, Deposits & Payments, Payments & Financial Messaging, SEPA Component, ERP Financial Accounting, Payment Engine Component, Payment Format Component, Payment Proposal Component, Reconciliation Component and Settlement Component.

The CR-03D product evidence is heterogeneous:
- Mastercard Processing and FIS Total Issuing are issuer-processing evidence.
- ACI UP Retail Payments is broader retail payment processing/orchestration evidence.
- Worldline Merchant Acquiring is acquiring evidence.
- Mastercard Switching Services includes network switching and named network processing systems.

These products must not be pooled as a single generic payment-processing equivalence class. Separate issuer processing, merchant acquiring, scheme/network switching, payment orchestration, tokenisation, fraud/risk, clearing/settlement and instant/A2A responsibilities.

**Initial disposition:** Existing broad coverage plus multiple responsibility-specific leads. No blanket new Payment Processing APC. Candidate-specific evidence remains insufficient for issuer processing, acquiring, switching and tokenisation until comparable third-vendor sources and boundaries are established.

### 4.5 Digital commerce

The baseline already contains E-Commerce Platform, Commerce & Orders, Catalog Component, Composable Commerce API and Projection Component. It also contains descendants of Catalog Component and Projection Component, including administration, analysis/evaluation, calculation/settlement, creation/authoring, execution, intake/capture, routing/delivery, storage/persistence, validation/gating and other operational facets.

CR-03D product sources describe Adobe Commerce, Salesforce B2C Commerce, Shopify and SAP Commerce Cloud. They confirm that commerce platforms can distribute responsibility across backend foundations, storefronts, services, extensions, APIs and modules. They do not justify a one-feature/one-component decomposition.

**Initial disposition:** Existing broad platform and catalog/API coverage. Retain the existing Composable Commerce API boundary review. No new catalogue, pricing, cart, checkout or order APC is justified solely by product features or API resources. Assess whether the current Catalog Component and Commerce & Orders scopes are semantically precise before proposing changes.

### 4.6 Enterprise platforms

The baseline contains Enterprise Resource Planning (ERP) System and a substantial Financial Accounting decomposition: Billing, Collections, Cost Center, Invoice, Invoice Processing, Journal Entry, Journal Import, Ledger Accounting, Payment Engine, Payment Format, Payment Proposal, Reconciliation, Requisition, Settlement, Tax and Voucher Components. It also contains Human Capital Management under ERP, CRM records in Customer Experience, core banking and other enterprise application families.

CR-03D sources for SAP S/4HANA, Oracle Fusion Cloud ERP and Microsoft Dynamics 365 Finance corroborate broad enterprise financial-management products. They do not demonstrate that every suite module maps one-to-one to a distinct APC. IBM Maximo is an asset-management lead only.

**Initial disposition:** Existing coverage at ERP, CRM, HCM and finance component-family level. Prioritise decomposition and vendor correspondence review. Enterprise asset management remains evidence-insufficient pending broader vendor comparison and a complete semantic search across all indexes.

### 4.7 Financial messaging and O-RAN RIC classification controls

Financial Messaging Network and its Messaging & Connectivity and Standards Component descendants remain in Partner Integration. Their IGC classification is not changed by CR-03D vendor product evidence. This is a separate classification review, not an APC admission candidate.

Near-RT RIC and Non-RT RIC are present in Data and Analytics. CR-03C identified an apparent facet mismatch between `type: ApplicationComponent` and `component_kind: data`. This remains a classification review. Do not alter the records in CR-03E.

## 5. Initial baseline index reconciliation

The following ten domain indexes were inspected at the CR-03E starting snapshot:

| Domain | Index path | Initial relevant findings |
|---|---|---|
| AI Native | `entities/v1-alpha/components/ai-native/index.yaml` | No direct keyword hit for the candidate families in the initial index pass. |
| Core Operations | `entities/v1-alpha/components/core-operations/index.yaml` | Order Management System and Orchestrator; Card Payment Network and Authorization, Clearing & Settlement; Core Banking and payment/SEPA decomposition; ERP and extensive financial accounting decomposition; Mobile Core Network EPC/5GC and functional decomposition; RAN and SON families. |
| Customer Experience | `entities/v1-alpha/components/customer-experience/index.yaml` | CRM Customer Service & Marketing; E-Commerce Platform, Commerce & Orders, Catalog Component, Composable Commerce API and Projection Component with multiple descendants. |
| Data and Analytics | `entities/v1-alpha/components/data-and-analytics/index.yaml` | Near-RT RIC and Non-RT RIC records. |
| Development Platform | `entities/v1-alpha/components/development-platform/index.yaml` | No direct keyword hit for candidate responsibility labels in the initial index pass. |
| Employee Experience | `entities/v1-alpha/components/employee-experience/index.yaml` | HCM and ITSM descendants; no direct candidate system family established in the initial keyword pass. |
| Integration | `entities/v1-alpha/components/integration/index.yaml` | Carrier Ethernet Switching & Bridging Component and other integration infrastructure/component records; no financial market switching system match established. |
| Observability | `entities/v1-alpha/components/observability/index.yaml` | No direct keyword hit for the candidate families in the initial index pass. |
| Partner Integration | `entities/v1-alpha/components/partner-integration/index.yaml` | Financial Messaging Network and descendants; Partner Portal Settlement; Claims Clearinghouse Component; Supply Chain Visibility Platform. |
| Security | `entities/v1-alpha/components/security/index.yaml` | Identity Broker Token Issuer and IAM-related records; no payment tokenisation system match established. |

This is an initial index-level semantic scan, not a final no-match certificate. The assessment register must inspect full record definitions, parent/child composition and relevant references before closing a candidate as absent or covered.

## 6. Priority and disposition matrix

| Priority | Candidate group | Existing baseline coverage | Vendor corroboration from CR-03D | Initial disposition |
|---|---|---|---|---|
| P1 | Exchange trading and matching system | Generic OMS/Orchestrator only; no direct exchange-system record identified in initial scan | 3 vendors at exchange system level | High-priority assessment; semantic no-match still to be completed |
| P1 | CCP clearing system | Card payment clearing, ERP settlement, claims clearinghouse are non-equivalent neighbours | 3 vendors at CCP system level | High-priority assessment; semantic no-match still to be completed |
| P1 | Mobile core system decomposition | Mobile Core Network and selected functional groups already exist | 3 vendors at core platform level; no NF-level proof | Existing coverage; granularity and implementation-boundary review |
| P1 | Issuer processing | Payment Processing Platform and card/core-banking records | Two direct comparable sources; ACI broader adjacent | Evidence insufficient |
| P1 | Merchant acquiring | Payment Processing Platform and Card Payment Network are broader neighbours | Two sources in CR-03D | Evidence insufficient |
| P2 | Payment switching/network processing | Card Payment Network and Authorization/Clearing/Settlement group | Multiple products, differing roles | Boundary unresolved; keep network and processor roles distinct |
| P2 | Payment tokenisation | Existing payment tokenisation component record | Two vendor references, token service boundary incomplete | Existing record; implementation corroboration incomplete |
| P2 | Commerce platform | E-Commerce Platform parent exists | Multi-vendor product families; Shopify architecture evidence weaker | Existing coverage; vendor correspondence assessment |
| P2 | Commerce catalogue and order subcomponents | Catalog Component and Commerce & Orders exist | Multi-vendor feature evidence, boundary not established | Existing coverage; granularity review |
| P2 | ERP/finance platform and modules | ERP and detailed finance decomposition exist | Three broad vendors, module boundaries not established | Existing coverage; module correspondence review |
| P2 | O-RAN RIC | Near-RT RIC and Non-RT RIC records exist | Vendor implementation evidence not yet assessed | Classification review required |
| P3 | Participant OMS/EMS | Generic Order Management System exists | LSEG REDI EMS only | Evidence insufficient; distinguish from exchange matching |
| P3 | Market data distribution | No direct market-data plant record identified in initial scan | One clear product lead | Evidence insufficient |
| P3 | CSD/depository | No direct CSD record identified in initial scan | Two vendor leads | Evidence insufficient |
| P3 | Enterprise asset management | No direct EAM record identified in initial scan | IBM Maximo lead only | Evidence insufficient; semantic no-match not yet complete |
| Separate | Financial Messaging Network | Existing IGC record and descendants | No APC evidence changes the existing classification | Separate IGC classification review |

## 7. Required completion work

Before CR-03E can be considered complete:

1. Inspect full README and YAML definitions for all likely baseline matches, including generic OMS, Order Management Orchestrator, Card Payment Network, Authorization/Clearing/Settlement, ERP Settlement, Claims Clearinghouse, Payment Processing Platform, Core Banking, Mobile Core Network, RAN, E-Commerce Platform, Commerce & Orders, Catalog Component, Composable Commerce API, ERP and Financial Messaging Network.
2. Confirm all canonical IDs and exact repository paths against the immutable CR-03B baseline, and document any differences from the current CR-03E snapshot.
3. Run synonym and decomposition searches for exchange, trading venue, matching engine, CCP, central counterparty, derivatives clearing, securities settlement, CSD, depository, custody, collateral, EMS, market data plant, acquiring, issuer processing, switching, token service, EAM, CMMS and maintenance management.
4. Verify three-vendor status at the exact responsibility boundary; downgrade any group whose products are not sufficiently comparable.
5. Map vendor system evidence to existing canonical records, and record explicit reasons for no-match, overlap or insufficient granularity.
6. Complete metamodel eligibility and candidate disposition for each group.
7. Produce a staged CR-03F+ plan. Only candidates with completed semantic and evidence gates may be proposed for controlled admission.
8. Keep all catalogue entity files unchanged.

## 8. Exit criteria

- All ten baseline indexes and relevant records are reconciled.
- Each candidate has a completed metamodel eligibility test, vendor comparability assessment, duplicate/overlap review and disposition.
- No-match assertions are supported by full semantic and decomposition analysis, not keyword absence.
- Three-vendor evidence is stated only at the exact scope established.
- Candidate priorities and CR-03F+ implementation tranches are justified.
- Classification reviews are separated from APC admission candidates.
- No entity records, taxonomy, allocation or relationships are modified.
- All repository validation workflows pass.

## 9. Governance

One CR in one PR. CR-03E is assessment and documentation only. CR-03F onwards will implement approved, evidence-complete admissions through separate CRs and PRs. No catalogue mutation is authorised by this CR.

Preserve D-004 (no en dash, em dash or ellipsis), D-005 (no triple-semicolon run) and D-006 (no emojis in formal artefacts).

---

End of CR-IS-CAT-03E.
