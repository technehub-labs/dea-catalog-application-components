# CR-IS-CAT-03B: Application Component catalogue baseline and coverage assessment

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03B |
| **Title** | Application Component catalogue baseline and coverage assessment |
| **Status** | Proposed |
| **Type** | Catalogue baseline, coverage analysis and discovery planning |
| **Repository** | technehub-labs/dea-catalog-application-components |
| **Parent programme** | CR-IS-CAT-03 |
| **Predecessor** | CR-IS-CAT-03A |
| **Enables** | CR-IS-CAT-03C and CR-IS-CAT-03D |
| **Canonical entity** | `dea:InformationSystemComponent`, with explicit Application Component classification |
| **Author** | Emmanuel A. Otchere |
| **Date** | 2026-12-25 |
| **Baseline commit** | `dc4f8e364e7a1de6b184378f430a0cdd1742cc64` |

## 1. Executive summary

This CR establishes the reproducible Application Component (APC) baseline within the Information System Component catalogue and assesses current domain coverage before standards-led and vendor-system discovery begins.

The ten domain-level indexes reconcile to 1,043 Information System Component records:

- 887 Application Components.
- 155 Integration Components.
- 1 AI Component.

The 1,043 figure is the total ISC inventory. It is not the APC population. The verified APC baseline is 887 active records.

The catalogue has substantial existing coverage of mobile core networks, 5G network-function concepts, card payment networks, payment processing, core banking, financial accounting, e-commerce platforms, identity and enterprise systems. Discovery must therefore assess existing records before proposing additions. In particular, the current inventory already includes records named for AMF, SMF, UPF, NRF, PCF, UDM and CHF. These names are baseline discovery leads, not proof that each record has been independently evidenced against the CR-IS-CAT-03A source policy or that its implementation mapping is complete.

The baseline also reveals material concentration in Core Operations, limited explicit coverage of financial-market infrastructure, and a conformance distinction between governance readiness and cross-catalogue completeness. This CR records those findings and defines the next discovery agenda. It does not add, activate, rename or retire entity records.

## 2. Authority, scope and method

CR-IS-CAT-03A defines the approved evidence hierarchy, source classes, TM Forum exclusion, candidate eligibility controls and three-distinct-vendor corroboration requirement. This CR applies those controls to the current catalogue snapshot.

The authority hierarchy remains unchanged:

1. `dea-metamodel` defines normative entity semantics and specialisations.
2. `dea-architecture-framework` defines OpenDEAM allocation and architecture-level relationships.
3. `dea-governance` defines entity governance and identity continuity.
4. This catalogue owns taxonomy, record population, decomposition and catalogue-level conformance.
5. External standards and vendor documentation provide evidence, not canonical OpenDEA definitions.

The analysis uses the generated top-level index, all ten domain-level indexes, the generated catalogue conformance report, taxonomy coverage report and reference-integrity report. The indexes are parsed by record identifier and explicit `type`, `f_level`, `status` and domain fields. The generated reports are treated as conformance evidence, not as substitutes for the individual declarations.

The baseline is pinned to main commit `dc4f8e364e7a1de6b184378f430a0cdd1742cc64`, the merge commit of CR-IS-CAT-03A. The top-level index is effective 2026-12-23. The domain indexes and reports are read from the same repository baseline. Any later catalogue changes must trigger a regenerated baseline before subsequent admission targets are fixed.

## 3. Reconciled population

### 3.1 Population by concrete component type

| Component type | Count | Share of ISC inventory |
|---|---:|---:|
| ApplicationComponent | 887 | 85.04% |
| IntegrationComponent | 155 | 14.86% |
| AIComponent | 1 | 0.10% |
| **Total ISC records** | **1,043** | **100%** |

All 1,043 indexed records have lifecycle status `active` in the domain-level indexes. Lifecycle status must not be confused with complete conformance or cross-catalogue referenceability.

### 3.2 Application Component population by domain

| Domain | APC | IGC | AIComponent | Total records |
|---|---:|---:|---:|---:|
| Customer Experience | 105 | 3 | 0 | 108 |
| Employee Experience | 64 | 2 | 0 | 66 |
| Partner Integration | 12 | 13 | 0 | 25 |
| Core Operations | 623 | 2 | 0 | 625 |
| Data and Analytics | 41 | 3 | 0 | 44 |
| Integration | 0 | 53 | 0 | 53 |
| Security | 33 | 4 | 0 | 37 |
| Observability | 6 | 3 | 0 | 9 |
| Development Platform | 3 | 69 | 0 | 72 |
| AI Native | 0 | 3 | 1 | 4 |
| **Total** | **887** | **155** | **1** | **1,043** |

The APC distribution is concentrated in Core Operations: 623 records, approximately 70.2% of the APC population. Customer Experience contributes 105 (11.8%), Employee Experience 64 (7.2%), Data and Analytics 41 (4.6%), Security 33 (3.7%), Partner Integration 12 (1.4%), Observability 6 (0.7%) and Development Platform 3 (0.3%). The Integration and AI Native domains contain no records classified as ApplicationComponent in the current indexes.

These figures describe the current taxonomy allocation. They do not establish that all industry domains or architectural responsibilities are adequately covered.

### 3.3 Application Component population by F-level

| F-level | APC records | Share of APC population |
|---|---:|---:|
| F0 | 24 | 2.7% |
| F1 | 53 | 6.0% |
| F2 | 373 | 42.1% |
| F3 | 437 | 49.3% |
| F4 | 0 | 0% |
| F5 | 0 | 0% |
| **Total** | **887** | **100%** |

The current APC population is concentrated at F2 and F3 (810 records, approximately 91.3%). The absence of APC records at F4 and F5 is not automatically a gap: the decomposition guide permits these levels, but a deeper unit must still satisfy the canonical component definition and catalogue boundary rules. CR-03C and CR-03D must not create lower-level records merely to fill decomposition levels.

## 4. Domain and industry-system coverage

This section records existing catalogue concepts identified from the current indexes. It is a baseline inventory, not a standards-conformance or vendor-implementation audit. A name that resembles a standards construct does not prove standards alignment. All mappings must be re-evidenced under CR-IS-CAT-03A before new admission decisions.

### 4.1 Mobile networks and telecommunications

Existing APC records include:

- Mobile Core Network (EPC/5GC).
- Mobility and Session Management.
- Access and Mobility Management Function (AMF) Component.
- Session Management Function (SMF) Component.
- User Plane Function (UPF) Component.
- Network Repository Function (NRF) Component.
- Policy Control Function (PCF) Component.
- Unified Data Management (UDM) Component.
- Charging Function (CHF) Component.
- Charging, online charging, subscriber data management and associated decomposition records.
- Telecom Business Support System (BSS) concepts, including mediation and charging, and order management and orchestration.

A lexical scan identifies 22 APC records whose names or identifiers contain the term `5G`. This is a discovery indicator only, not a complete count of 3GPP-aligned concepts.

**Assessment:** The catalogue already has material mobile-core and telecom application coverage. CR-03C must perform a standards-to-record mapping against applicable 3GPP releases and other approved authorities. It must specifically assess whether other relevant constructs, including authentication, data repository, network exposure, network slicing and policy-related functions, are represented, whether their boundaries are correctly classified, and whether the existing declarations are supported by independent vendor implementations. Do not add duplicate network-function records before this mapping is complete.

### 4.2 Payment networks and financial transaction processing

Existing APC concepts include:

- Card Payment Network (F0).
- Authorization, Clearing and Settlement under the Card Payment Network (F1).
- Auth Component under that processing group (F2).
- Payment Processing Platform (F0).
- Checkout and Wallet.
- Core Banking System and its account, deposit, lending and payment decomposition.
- Payments and Financial Messaging under Core Banking.
- SEPA Component.
- ERP financial accounting components including payment engine, payment format, payment proposal, billing, invoice and settlement.

A lexical scan identifies 62 APC records with `payment` in their name or identifier. This includes nested decomposition records and is not a count of 62 distinct payment-system families.

**Assessment:** Payment processing, card-network and core-banking coverage already exists. CR-03C and CR-03D must distinguish card-network scheme infrastructure, issuer processing, acquirer processing, payment switching, routing, payment orchestration, account-to-account payment systems, tokenisation, authentication, fraud and clearing/settlement systems. Existing concepts must be assessed for overlap and decomposition quality before new records are proposed.

### 4.3 Financial networks and market infrastructure

Existing records include core banking, financial accounting, payment and financial messaging, settlement, and an Energy Trading and Scheduling Component. A lexical scan found only one APC record containing `trading` in its name or identifier.

**Assessment:** The current inventory appears to have limited explicit representation of securities-market and financial-market infrastructure. This is a preliminary gap signal, not proof that relevant concepts are absent under other names or represented within broader systems. CR-03C must investigate trading venues, order management and execution, market data, broker/dealer systems, clearing houses, central counterparties, securities settlement, custody, collateral and financial messaging. Candidate concepts must be distinguished from standards, networks, market services and business processes.

### 4.4 E-commerce and digital commerce

Existing APC concepts include:

- E-Commerce Platform (F0).
- Commerce and Orders (F1).
- Catalog Component (F2).
- Composable Commerce API (F1).
- Projection Component under the composable commerce concept.
- Additional atomic decomposition records.

A lexical scan identifies 21 APC records containing `e-commerce` or `commerce` in their name or identifier.

**Assessment:** E-commerce platform and catalogue-related coverage exists. CR-03C must assess the completeness and boundaries of product information, pricing, promotions, cart, checkout, order management, inventory, fulfilment, returns, marketplace, merchant management and commerce orchestration concepts. In particular, the existing Composable Commerce API record requires a semantic boundary review to establish whether it represents an application implementation component or risks conflating an API/interface or service contract with a component.

### 4.5 Enterprise and cross-domain platforms

The current catalogue includes substantial records for ERP, CRM, core banking, claims management, electronic health records, identity and access management, IT service management, data warehousing, supply-chain visibility, observability and development platforms.

**Assessment:** Enterprise coverage is broad but concentrated in Core Operations. CR-03C should examine whether these records have defensible implementation boundaries and whether adjacent domains such as procurement, supply chain, customer management, finance, employee systems, data platforms and AI-enabled execution are represented at an appropriate level. The presence of a named platform or a generic F0 system does not by itself establish that its component decomposition is complete or cross-vendor.

## 5. Conformance and reference-integrity baseline

### 5.1 Generated catalogue conformance

The generated `reports/catalogue-conformance.yaml` contains 1,043 records. Its baseline results are:

| Conformance dimension | Pass | Partial | Fail |
|---|---:|---:|---:|
| Structural | 1,043 | 0 | 0 |
| Semantic | 1,043 | 0 | 0 |
| Cross-catalogue | 16 | 1,027 | 0 |
| Governance | 1,016 | 0 | 27 |

The 27 governance failures are all IntegrationComponent records, all at F4. The APC subset has 887 structural passes, 887 semantic passes and 887 governance passes. Within APC, seven records have cross-catalogue pass and 880 have cross-catalogue partial.

The cross-catalogue partial state describes incomplete outgoing relationship coverage. Under the CR-024 contract, it does not alone invalidate an active record as a reference target. The governance failures are distinct: those 27 IntegrationComponent records do not satisfy the governance conformance gate and must not be treated as admitted new reference targets.

The index lifecycle value `active` must therefore not be interpreted as sufficient evidence of admission readiness. The generated conformance report and the CR-024 referenceability contract remain decisive.

### 5.2 Reference integrity

The current `reports/reference-integrity.yaml` reports:

| Measure | Count |
|---|---:|
| Total relationships | 27 |
| Resolved | 15 |
| Forward references | 12 |
| Unresolved | 0 |

The hard reference-integrity condition is satisfied because unresolved endpoints equal zero. The 12 forward references remain declared for downstream catalogues and must not be interpreted as resolved or admitted target records.

### 5.3 Taxonomy coverage

The current `reports/taxonomy-coverage.yaml` reports all ten registered component domains as covered, with no uncovered domains. This establishes that each taxonomy domain has records; it does not establish balanced APC coverage, adequate industry representation, or semantic completeness within each domain.

## 6. Coverage and gap register

The following register separates verified baseline observations from hypotheses requiring further discovery.

| Area | Baseline observation | Assessment | Next action |
|---|---|---|---|
| Mobile core and 3GPP constructs | Existing EPC/5GC, AMF, SMF, UPF, NRF, PCF, UDM and CHF APC records | Material coverage exists; standards mapping and vendor realisations not yet evidenced by this CR | CR-03C standards-to-record mapping; CR-03D vendor corroboration |
| Telecom BSS and charging | BSS mediation, charging and order management records exist | Existing decomposition may overlap with core network charging and enterprise billing | Map boundaries and distinguish charging domains |
| Card payments | Card Payment Network and authorisation/clearing/settlement decomposition exist | Strong initial concept coverage; implementation breadth not yet established | Map EMVCo, PCI and payment-system sources; assess schemes, issuer, acquirer and processor boundaries |
| Payment processing | Payment Processing Platform, checkout/wallet, core banking and SEPA concepts exist | Several adjacent concepts require explicit boundary and overlap review | Assess switching, routing, orchestration, tokenisation and account-to-account payment systems |
| Financial-market infrastructure | Core banking, financial messaging and settlement records; one trading-named APC | Likely underrepresented relative to market infrastructure system families | Prioritise exchange, order execution, market data, clearing, settlement and custody discovery |
| E-commerce | E-Commerce Platform, commerce/order and catalogue concepts exist | Initial platform coverage exists; decomposition completeness and API/component boundaries need review | Map W3C, GS1, OASIS and vendor platform implementations |
| Enterprise platforms | ERP, CRM, HR-related, claims, healthcare and other systems present | Broad but Core Operations-heavy population | Compare domain coverage against vendor implementation evidence |
| AI-native application execution | No APC records in AI Native; one AIComponent and three IGC records | Classification and boundary review required; do not presume AIComponent or IGC should be APC | Review against metamodel and CR-03A evidence policy |
| Integration and development platforms | No APC in Integration and only three APC in Development Platform; majority of records are IGC | Specialisation boundary may explain the distribution; not an automatic APC gap | Verify correct APC/IGC classification and inspect representative records |
| Decomposition depth | APC records occur at F0-F3 only, with 91.3% at F2-F3 | High concentration in detailed component and atomic levels | Assess parent-system completeness and whether lower-level decomposition remains semantically justified |
| Governance exceptions | 27 governance failures, all IGC F4 | Not APC failures, but remain catalogue-wide admission and quality exceptions | Track separately; do not silently absorb into APC admission work |

## 7. Duplicate, overlap and semantic review priorities

This CR does not declare duplicates or reclassify existing records. It identifies areas requiring controlled review:

1. **Mobile charging:** distinguish network charging functions, online charging, telecom BSS mediation and charging, and enterprise billing/payment processing.
2. **Payment network versus payment processor:** preserve the distinction between network-level scheme or switching responsibilities and processor or platform implementation responsibilities.
3. **Financial messaging versus payment execution:** distinguish messaging infrastructure and format handling from payment initiation, processing, clearing and settlement components.
4. **Commerce API boundary:** assess whether Composable Commerce API denotes a component implementation, an API contract, an integration interface or a service exposure.
5. **Trading and settlement:** distinguish market systems, trading functions, payment systems and business processes.
6. **Generic atomic components:** assess whether repeated F3 names such as Calculation and Settlement, Intake and Capture, Routing and Delivery and Validation and Gating remain contextually distinct and semantically useful, rather than becoming generic decomposition fillers.
7. **AI execution:** assess AIComponent, ApplicationComponent and IntegrationComponent boundaries against the metamodel. Do not move records between specialisations in this CR.

Any proposed correction must be made through a separate governed CR with evidence, impact analysis and conformance results.

## 8. Prioritised discovery agenda

The following priorities direct the next programme work. They are research priorities, not admission decisions.

### Priority 1: Financial-market systems and infrastructure

Investigate trading venues, execution management, order management, market data, broker/dealer systems, clearing, central counterparties, securities settlement, custody, collateral and reconciliation. This is the strongest apparent industry coverage gap in the initial lexical baseline.

### Priority 2: Mobile network standards and vendor realisations

Map existing 3GPP-aligned records to the relevant specification releases and identify missing or ambiguous constructs. Compare actual vendor implementations from at least three independent vendors for each candidate concept. Include RAN and core network systems, authentication, subscriber data, network exposure, policy, charging, slicing, orchestration and assurance.

### Priority 3: Payment-system decomposition and vendor evidence

Map card networks, issuer and acquirer processing, switching, routing, payment orchestration, fraud, authentication, tokenisation, clearing and settlement. Compare network operators, processors and technology vendors without collapsing them into a single generic payment platform.

### Priority 4: Digital commerce and marketplace systems

Map commerce platform decomposition across product/catalogue, pricing, cart, checkout, orders, inventory, fulfilment, returns, marketplace and merchant systems. Resolve API/interface/service versus component boundaries before considering additions.

### Priority 5: Enterprise platform depth and AI-enabled application execution

Review enterprise system coverage across finance, accounting, HR, procurement, supply chain, customer management, data and workflow. Assess AI-native execution concepts only after concrete metamodel specialisation and implementation responsibility have been demonstrated.

## 9. Required outputs and artefacts

CR-IS-CAT-03B establishes the baseline and coverage findings in this CR document. The following outputs must be retained or generated as part of this CR:

1. Reconciled population table by concrete component type.
2. APC count by domain and F-level.
3. Commit-pinned source list for all ten domain indexes and generated reports.
4. Existing industry-system coverage inventory.
5. Conformance exception summary.
6. Reference-integrity and taxonomy coverage summary.
7. Coverage and gap register.
8. Duplicate, overlap and semantic review priorities.
9. Prioritised discovery agenda for CR-03C and CR-03D.

No candidate declaration, admission, lifecycle change, taxonomy change or mass record update is in scope.

## 10. Acceptance criteria

1. All ten domain-level indexes reconcile to the top-level total of 1,043 records.
2. The inventory is correctly separated into 887 ApplicationComponent, 155 IntegrationComponent and one AIComponent.
3. APC population counts by domain and F-level are reproduced from the indexed record fields.
4. All indexed APC records are confirmed as active in the baseline snapshot.
5. The conformance report is reconciled by dimension and concrete component type.
6. Governance failures are explicitly identified as 27 IntegrationComponent records and are not misreported as APC failures.
7. Cross-catalogue partial status is distinguished from unresolved reference-integrity failures.
8. Reference integrity reports zero unresolved endpoints, with forward references separately identified.
9. Taxonomy coverage is reported as ten of ten domains while not being mistaken for semantic or industry completeness.
10. Existing mobile, payment, financial, commerce and enterprise system concepts are identified without claiming unsupported standards or vendor conformance.
11. Coverage observations are distinguished from verified gaps and discovery hypotheses.
12. Duplicate and overlap review priorities are documented without changing entity records.
13. The CR-IS-CAT-03C and CR-IS-CAT-03D discovery agenda is prioritised.
14. No entity record is added, renamed, activated, deprecated, retired or reclassified under this CR.
15. Existing schema, taxonomy, allocation, catalogue and governance checks pass for this PR.

## 11. Definition of done

CR-IS-CAT-03B is complete when the commit-pinned baseline is reproducible, all population and conformance figures reconcile, the existing domain and industry-system coverage is documented, the gap and overlap register is reviewed, and the prioritised discovery agenda is accepted. The resulting baseline becomes the input to CR-IS-CAT-03C standards-led discovery and CR-IS-CAT-03D vendor-system discovery.

## 12. References

- `change-requests/CR-IS-CAT-03A-evidence-led-discovery-methodology.md` - source policy and candidate evidence controls.
- `entities/v1-alpha/index.yaml` - top-level inventory projection.
- `entities/v1-alpha/components/*/index.yaml` - ten domain-level indexes and concrete type assignments.
- `reports/catalogue-conformance.yaml` - generated per-record conformance.
- `reports/reference-integrity.yaml` - resolved, forward and unresolved relationship endpoints.
- `reports/taxonomy-coverage.yaml` - domain-level taxonomy coverage.
- `docs/governance.md` - CR-024 declaration and lifecycle contract.
- `docs/decomposition-guide.md` - F0-F5 decomposition model.
- `schemas/entities/information-system-component.v2.json` - record schema and concrete type values.
- `technehub-labs/dea-metamodel` - normative ISC and specialisation semantics.

---

End of CR-IS-CAT-03B.
