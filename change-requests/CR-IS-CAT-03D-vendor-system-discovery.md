# CR-IS-CAT-03D: Vendor-system and product discovery

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03D |
| **Title** | Vendor-system and product discovery |
| **Status** | Proposed |
| **Type** | Evidence-led catalogue research and discovery |
| **Repository** | technehub-labs/dea-catalog-application-components |
| **Parent programme** | CR-IS-CAT-03 |
| **Issue** | [#25](https://github.com/technehub-labs/dea-catalog-application-components/issues/25) |
| **Depends on** | CR-IS-CAT-03A, CR-IS-CAT-03B, CR-IS-CAT-03C |
| **Baseline** | `b2a7a1876fc04809fd005c0ffa92bc8417c66190` |
| **Author** | Emmanuel A. Otchere |
| **Date** | 2026-12-28 |

## 1. Purpose

This CR executes the vendor-system and product discovery work package defined by the parent CR-IS-CAT-03 programme. It follows the merged evidence methodology, catalogue baseline and standards-led discovery tranches. It tests whether standards-defined responsibilities are realised by identifiable products and systems from independent vendors, and records the implementation evidence without turning vendor terminology into canonical catalogue identity.

The research is organised around comparable implementation responsibilities, not vendor marketing categories. It distinguishes a product suite from its modules, software components, logical network functions, infrastructure, service offerings, APIs and interfaces. The canonical OpenDEA metamodel remains the sole authority for entity semantics.

## 2. Baseline and governing constraints

- CR-03B inventory baseline: `ff60035f8e3315f25e4b84588d3cfe8c591e4256`.
- CR-03C completion evidence and standards mapping: merged PR #24, merge commit `b2a7a1876fc04809fd005c0ffa92bc8417c66190`.
- CR-03D research baseline: main at the same merge commit, before this branch.
- CR-03A evidence hierarchy and minimum three-distinct-vendor corroboration rule apply.
- The ten-index baseline is immutable for this research. Candidate matches must point to canonical identifiers and baseline paths.
- TM Forum and all TM Forum-derived material are excluded.
- Research evidence does not amend the metamodel, taxonomy, catalogue declarations or lifecycle state.

## 3. Research objectives

1. Identify named vendor systems and products that implement the responsibilities surfaced by CR-03C.
2. Capture primary-source documentation, exact product names, publication/version context, retrieval date and evidence location.
3. Compare products only where their documented responsibilities and component boundaries are materially comparable.
4. Map product evidence to existing canonical records where the baseline supports a defensible correspondence.
5. Record no-match leads and classification ambiguities without treating them as approved catalogue gaps.
6. Assess the three-vendor corroboration threshold for each responsibility-specific candidate group.
7. Prioritise evidence-backed leads for CR-03E candidate assessment.

## 4. Evidence method

### 4.1 Source precedence

Use official vendor product documentation, architecture guides, product manuals, technical specifications, release notes and official implementation announcements as primary implementation evidence. Official vendor pages that only describe a broad portfolio or marketing proposition are discovery evidence, not sufficient proof of a component boundary. Independent project documentation may corroborate implementation facts where appropriate, but it does not replace the three-vendor requirement for vendor-system admission.

### 4.2 Candidate evidence record

Each observation in the evidence register records:

- vendor and product/system identity;
- product family, edition, version or publication identifier when published;
- official source title and URL;
- retrieval date;
- documented responsibility and evidence location;
- deployment and composition evidence;
- relationship to a canonical baseline record or semantic no-match search;
- responsibility-specific equivalence group;
- corroboration count and status;
- confidence, limitations and next action.

Where a vendor does not publish a product version or a dated technical edition, the register says so. A retrieval date is not a substitute for a product release date.

### 4.3 Three-vendor rule

A candidate group is marked three-vendor corroborated only when at least three distinct vendors provide primary evidence for materially comparable system responsibilities and component boundaries. Distinct products from one vendor do not count as separate vendors. Nor do reseller variants, rebrands, product editions, multiple documents for the same product, or adjacent systems with different responsibilities.

A three-vendor result at a broad platform level does not automatically establish corroboration for every subcomponent, module or logical function within that platform.

## 5. Discovery streams

### 5.1 Mobile networks

Prioritise vendor 4G/5G core systems and their realisation of 3GPP network-function families. Compare Ericsson 5G Core, Nokia 5G Core and Samsung Cloud Native Core as vendor-level core-system implementations. Their evidence supports the existence of cloud-native 5G core systems and their broad function families. It does not establish three-vendor corroboration for each individual AMF, SMF, UPF, NRF, PCF, UDM, UDR, AUSF, NEF, NSSF or CHF implementation boundary.

Existing baseline records include the mobile-core parent and named 5GC function records. The product evidence is therefore a correspondence and implementation-validation exercise, not an instruction to create duplicate entities. EPC/PCRF and 5GC/PCF distinctions remain explicit.

### 5.2 Payments

Separate issuer processing, merchant acquiring, network switching, transaction routing, payment orchestration, tokenisation, fraud/risk, clearing and settlement. Mastercard Processing and FIS Total Issuing provide issuer-processing evidence. ACI UP Retail Payments documents broader retail payment processing and orchestration. Worldline documents merchant acquiring with authorisation, routing, settlement and payout.

These are not interchangeable systems. Mastercard is also a card network operator; its issuer-processing platform must not be conflated with the Mastercard network itself. ACI's broad UP Retail Payments scope must not be treated as proof that each internal function is an independently deployable component. No generic payment-processing equivalence group is declared corroborated solely because these products operate in the same market.

### 5.3 Financial markets

Keep exchange trading/matching, execution management, market data distribution, CCP clearing, securities settlement and CSD/depository responsibilities separate.

For exchange trading systems, the evidence set includes Nasdaq Eqlipse Trading, LSEG Millennium Exchange and Deutsche Börse Group's Eurex T7. For CCP clearing systems, the evidence set includes Nasdaq Eqlipse Clearing, LSEG Markets Technology Clearing and Eurex C7. These are responsibility-specific vendor-system comparisons. LSEG REDI EMS is an execution management system for trading participants and is not equivalent to an exchange's central matching engine.

The baseline review in CR-03C did not establish a distinct capital-markets APC record. The present product evidence strengthens discovery leads but does not itself authorise a new record.

### 5.4 Digital commerce

Compare commerce platforms as system-level products, while keeping their internal catalog, pricing, cart, checkout, order, inventory and fulfilment capabilities separate. Initial primary evidence includes Adobe Commerce, Salesforce B2C Commerce, Shopify's Admin GraphQL product/order documentation and SAP Commerce Cloud documentation.

The platform-level evidence does not establish that each documented capability is an independently deployable APC. APIs, GraphQL object types, storefront code, extensions and service contracts are not automatically APCs. The existing E-Commerce Platform, Commerce & Orders, Catalogue Component and Composable Commerce API records remain unchanged.

### 5.5 Enterprise platforms

Use SAP S/4HANA, Oracle Fusion Cloud ERP and Microsoft Dynamics 365 Finance as named enterprise application system evidence. The current sources establish broad ERP/financial-management product families and their published functional scope. They do not establish independently deployable boundaries for every finance, procurement, HR, supply-chain or reporting subfunction.

IBM Maximo Application Suite is recorded as an additional enterprise asset-management system lead. It is not treated as an ERP peer or as evidence of a general enterprise application component.

## 6. Scope exclusions and non-equivalence controls

The following are not admitted as canonical components merely by appearing in product documentation:

- standards-defined network functions or logical architecture nodes;
- vendor product names, portfolios or commercial bundles;
- API contracts, protocol endpoints, GraphQL objects, message schemas or integration interfaces;
- information system services or business capabilities;
- infrastructure, servers, cloud platforms, containers or Kubernetes operators;
- a product feature, configuration option or workflow that has no evidenced component boundary.

Financial Messaging Network remains an IntegrationComponent pending its separately governed classification review. Composable Commerce API remains under its separately governed boundary review. O-RAN RIC facet alignment remains outside this CR. No catalogue reclassification is performed here.

## 7. Outputs

The companion research register provides:

1. official vendor/product source inventory;
2. responsibility-specific product comparison matrix;
3. correspondence to baseline canonical records and paths;
4. corroboration status and evidence limitations;
5. unresolved boundaries and no-match leads;
6. prioritised inputs for CR-03E.

## 8. Acceptance and exit criteria

- All five core discovery domains have a traceable vendor-system evidence assessment.
- Sources are official primary vendor or official project sources.
- Exact product identity and version context are recorded where the source publishes them.
- Candidate groups are responsibility-specific and non-equivalent products are not collapsed.
- Existing-record correspondence is tied to canonical IDs and baseline paths.
- Three-vendor corroboration is explicit and conservative.
- All residual evidence limitations have a concrete follow-up action.
- No catalogue entity declarations or taxonomy files are changed.
- Repository validation workflows pass.

## 9. Governance

This is one CR in one PR. It is a research-only tranche. No candidate admission or entity mutation is authorised. CR-03E performs candidate assessment and prioritisation after this tranche is accepted.

Preserve D-004 (no en dash, em dash or ellipsis), D-005 (no triple-semicolon run) and D-006 (no emojis in formal artefacts).

---

End of CR-IS-CAT-03D.
