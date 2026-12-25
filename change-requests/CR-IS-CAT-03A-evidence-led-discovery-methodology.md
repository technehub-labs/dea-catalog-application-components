# CR-IS-CAT-03A: Evidence-led discovery methodology and evidence governance

| Field | Value |
|---|---|
| **CR** | CR-IS-CAT-03A |
| **Title** | Evidence-led discovery methodology and evidence governance |
| **Status** | Proposed |
| **Type** | Catalogue governance, discovery methodology and evidence policy |
| **Repository** | technehub-labs/dea-catalog-application-components (canonical target: dea-catalog-information-system-components) |
| **Parent programme** | CR-IS-CAT-03 |
| **Depends on** | CR-IS-CAT-02, CR-IS-CAT-02A, CR-IS-CAT-02B, CR-IS-CAT-02C and CR-IS-CAT-02D |
| **Enables** | CR-IS-CAT-03B, CR-IS-CAT-03C and CR-IS-CAT-03D |
| **Canonical entity** | `dea:InformationSystemComponent` and its metamodel-defined concrete specialisations |
| **Author** | Emmanuel A. Otchere |
| **Date** | 2026-12-25 |

## 1. Executive summary

This CR establishes the evidence policy and repeatable discovery method for the CR-IS-CAT-03 programme. The programme will identify defensible Information System Component concepts from authoritative standards, specifications, real vendor systems and products, independent technical projects, and documented implementations. It covers enterprise application platforms and industry-specific systems including mobile networks, payment networks, financial-market infrastructure and digital commerce.

The purpose is not to turn the catalogue into a directory of products, standards, protocols or logical functions. It is to identify vendor-neutral component concepts whose semantic identity and implementation responsibility satisfy the authoritative OpenDEA metamodel and catalogue admission rules.

The metamodel remains the sole normative authority for entity definitions, specialisations and relationships. This CR governs the evidence used to discover and assess candidate records. It does not create a new metamodel entity or alter the meaning of Information System Component, Application Component or Integration Component.

## 2. Background and current baseline

CR-IS-CAT-02 established the Information System Component catalogue as the canonical home for `dea:InformationSystemComponent`. The ISC is the abstract parent; Application Component and Integration Component are distinct concrete specialisations. Infrastructure Component remains outside this hierarchy under the established DRIFT-4 disposition.

The current generated catalogue index reports 1,043 ISC records across ten registered domains, effective 2026-12-23. This is the total ISC inventory and must not be represented as the Application Component population. CR-IS-CAT-03B will establish the current APC subset from authoritative records and conformance outputs before setting coverage or admission targets.

The existing catalogue already contains telecom-related records and domain content. The programme must therefore begin with a baseline and duplicate/overlap assessment. It must not assume that a domain is absent because it is not separately named in the top-level taxonomy, nor that an existing record is correct solely because it passes structural validation.

## 3. Objectives

1. Establish a source authority and evidence hierarchy for candidate discovery.
2. Explicitly approve reputable non-TM Forum standards bodies and industry authorities as discovery sources.
3. Include named vendor systems and products as implementation evidence across the approved discovery domains.
4. Preserve the metamodel distinction between Information System Components, Application Components, Integration Components, Information System Functions, Information System Services, Integration Interfaces and infrastructure.
5. Define a reproducible candidate evidence record and traceability requirements.
6. Preserve the existing minimum of three distinct vendor-system implementations as the cross-vendor corroboration threshold for admission.
7. Establish candidate exclusion, duplicate resolution, lifecycle and admission controls.
8. Enable the baseline, standards-led discovery and vendor-system discovery CRs without prematurely populating the catalogue.

## 4. Authority hierarchy and semantic controls

The existing authority hierarchy remains in force:

1. **dea-metamodel:** normative entity definitions, specialisations, attributes and relationship semantics.
2. **dea-architecture-framework:** OpenDEAM allocation and architecture-level relationships.
3. **dea-governance:** entity governance, identity continuity and change controls.
4. **This catalogue:** taxonomy, records, decomposition, evidence traceability and catalogue admission execution.
5. **External standards and vendor sources:** evidence for discovery and assessment only. They do not override the authorities above.

Every candidate must be assessed against the current canonical metamodel definition and the catalogue's applicable schema and governance contracts. External terminology may be recorded as source terminology, but it must not silently become canonical OpenDEA terminology.

### 4.1 Required semantic distinctions

The assessment must distinguish at least the following:

- **Information System Component:** the canonical abstract entity for an identifiable constituent of an information system.
- **Application Component:** an application-system implementation responsibility or execution structure meeting the metamodel-defined specialisation and the catalogue's component boundary requirements.
- **Integration Component:** a separately defined specialisation. An integration-oriented candidate must not be forced into Application Component merely because it is implemented in software.
- **Information System Function:** functionality or responsibility, not its implementation component.
- **Information System Service:** an exposed service contract, not the implementing component.
- **Integration Interface:** an interaction boundary or contract, not the component that implements it.
- **Infrastructure Component or technology resource:** infrastructure and technology concerns remain within their authoritative entity and catalogue boundaries.
- **Standard, specification, protocol, message schema or logical function:** an evidence source or architectural construct, not automatically a catalogue component.

The canonical definition and specialisation rules in dea-metamodel take precedence over any external definition. Terms such as deployable unit, independently replaceable module, network function, subsystem, platform and product are useful evidence descriptors, not substitute admission rules.

## 5. Approved evidence-source classes

The source register will classify sources by authority, scope and evidential use. Inclusion in a source class does not mean every publication or listed system is relevant to the catalogue.

### E1: International standards and authoritative specifications

Use for normative terminology, architecture, system boundaries, interfaces, protocol semantics, functional constructs and conformance requirements.

Approved source families include:

| Authority | Relevant evidence scope |
|---|---|
| 3GPP | Mobile-system architecture, network functions, interfaces, procedures and system requirements |
| ETSI | Network functions virtualisation, telecom cloud, management, orchestration and network architecture |
| ITU-T | International telecommunications, transport, security, network management and system architecture |
| GSMA | Mobile-industry deployment frameworks, roaming, identity and operator services |
| O-RAN Alliance | Open RAN architecture, functional decomposition, interfaces and RAN automation |
| EMVCo | Payment-card technologies, acceptance, authentication and tokenisation |
| PCI Security Standards Council | Payment-data security requirements and payment-system control boundaries |
| ISO and ISO/IEC | General systems, software, information, security and financial-services standards |
| ISO 20022 | Financial messaging models, business semantics and message definitions |
| CPMI-IOSCO | Payment systems, financial-market infrastructures, clearing and settlement principles |
| SWIFT | Financial messaging standards and documented network services |
| FIX Trading Community | Electronic trading, order execution, market data and post-trade messaging |
| W3C | Web platform, identity, payment and digital-commerce specifications |
| OASIS | Business documents, messaging, service interoperability and enterprise specifications |
| GS1 | Product identification, catalogue, supply-chain and commerce standards |
| UN/CEFACT | International trade, supply-chain and electronic-business processes |
| IETF | Internet protocols and architecture relevant to application and network systems |
| The Open Group | Enterprise architecture, application architecture and architecture modelling |
| OMG | UML, component modelling and software-system modelling |
| NIST | Software engineering, cybersecurity, component and supply-chain guidance |

Other standards bodies or industry authorities may be added through a documented source-register update when their mandate, reputation, scope and primary-source availability are established.

### E2: Official vendor product and architecture documentation

Use for evidence that a concept is realised in a real system, the product's documented responsibilities, architecture, deployment boundaries, interfaces, release history and lifecycle.

The discovery programme may investigate, without presuming eligibility, vendors and systems from the following groups:

- **Mobile networks:** Ericsson, Nokia, Samsung Networks, Huawei, Cisco, Mavenir and other established network-system providers. Investigate radio access, 4G/5G core, subscriber data, policy, charging, authentication, session management, user-plane processing, network exposure, orchestration and assurance systems.
- **Payment networks and processing:** Visa, Mastercard, FIS, Fiserv, Global Payments, ACI Worldwide, Worldline, Adyen and other established payment technology providers. Investigate issuer processing, acquiring, authorisation, switching, routing, tokenisation, authentication, fraud, clearing and settlement systems.
- **Financial networks and markets:** SWIFT, Nasdaq, LSEG, Deutsche Börse, CME Group, Bloomberg, FIS and specialist market-infrastructure providers. Investigate financial messaging, trading, order management, market data, clearing, settlement, custody and reconciliation systems.
- **E-commerce and digital commerce:** Amazon, Shopify, Adobe Commerce, Salesforce Commerce Cloud, SAP Commerce Cloud, commercetools, Oracle and other established commerce-platform providers. Investigate catalogue, pricing, checkout, order management, inventory, fulfilment, marketplace and commerce orchestration systems.
- **Enterprise application platforms:** SAP, Oracle, Microsoft, IBM, Salesforce and other established providers. Investigate ERP, CRM, finance, HR, procurement, workflow, data, integration and enterprise application execution systems.

The list is a discovery scope, not an endorsement, exhaustive market survey or candidate admission list. The actual product, edition, version and documented implementation responsibility must be recorded. Product marketing pages alone are insufficient for admission.

### E3: Foundation-maintained projects and official implementation repositories

Use for implementation evidence, source structure, release history, architecture documentation, package boundaries, deployment artefacts and project governance.

Approved source families include Apache Software Foundation, Cloud Native Computing Foundation, Eclipse Foundation, Linux Foundation, OWASP and other reputable independent foundations. A project's presence in a foundation directory is discovery evidence only. It does not establish Application Component eligibility.

### E4: Independent technical documentation and research

Use for corroboration, architecture analysis, implementation comparisons and technical context. Record authorship, publication venue, date and independence. E4 evidence must not override an applicable E1 source or replace direct implementation evidence where that is required.

### E5: Secondary directories and discovery material

Commercial directories, analyst listings, market reports, technical blogs, conference presentations and community discussions may be used to discover possible candidates or sources. They are not sufficient evidence for admission and must be corroborated using E1, E2 or E3 primary evidence.

## 6. Excluded sources and vocabulary controls

TM Forum is excluded as a source of authority or supporting evidence for this programme. This exclusion applies to TM Forum publications, models, specifications, taxonomies, APIs, product frameworks, derivative mappings and material whose relevant claims depend on TM Forum content. Search results or vendor pages that merely mention TM Forum must not be used to support a candidate claim.

This CR clarifies the existing contribution rule concerning legacy telecom-standardisation vocabulary: it prohibits importing TM Forum-specific or TM Forum-derived terminology as an authority for this catalogue. It does not prohibit the independent standards and industry authorities explicitly approved in section 5, including 3GPP, ETSI, ITU-T, GSMA and O-RAN Alliance. Their terms may be quoted or mapped as source terminology, with source attribution, while canonical OpenDEA definitions remain authoritative.

If a source combines permitted material with TM Forum-derived claims, only independently substantiated material may be retained. The evidence record must identify the independent source supporting the retained claim.

## 7. Evidence hierarchy and corroboration

Evidence strength is assessed by the claim being supported. A standards document may be authoritative for a logical architecture construct but insufficient to prove that a vendor implements a separately deployable component. A vendor product manual may establish implementation responsibility but may not establish the canonical semantics of an OpenDEA entity.

| Evidence class | Primary use | Admission role |
|---|---|---|
| E1 | Normative architecture, terminology and system boundaries | Strong semantic evidence |
| E2 | Actual vendor implementation and product architecture | Strong implementation evidence |
| E3 | Maintained implementation, source and release evidence | Strong implementation evidence |
| E4 | Independent corroboration and technical analysis | Supporting evidence |
| E5 | Candidate discovery and market context | Discovery only |

### 7.1 Three-vendor corroboration

The existing catalogue admission requirement of at least three distinct vendor-system implementations remains in force.

For each candidate proposed for admission:

1. Identify at least three distinct vendor systems from three distinct vendors.
2. Cite primary documentation for each implementation.
3. Demonstrate that each implementation has a comparable architectural responsibility and component boundary.
4. Explain material differences in scope, deployment, composition or implementation approach.
5. Distinguish independent vendor implementations from reseller pages, rebranded products, editions, versions or multiple documents describing the same system.
6. Do not count three products from one vendor as three independent implementations.
7. Record any ambiguity about whether the implementations are genuinely comparable.

The criterion is conceptual equivalence, not identical feature sets or identical product packaging. A candidate that lacks three credible independent implementations may remain in the discovery register, but it is not ready for admission under this programme. Any proposed exception requires a separate, explicit governance decision and must not be silently applied.

## 8. Domain discovery scope

Discovery will be organised into the following streams. The streams are research groupings and do not create new taxonomy domains or metamodel entities.

### 8.1 Mobile networks and telecommunications systems

Investigate mobile and network systems defined or described by 3GPP, ETSI, ITU-T, GSMA and O-RAN Alliance. Initial discovery areas include radio access systems, 4G/5G core systems, access and mobility management, session management, user-plane processing, subscriber data management, policy control, network repositories, exposure functions, authentication, charging, network slicing, orchestration, assurance and operations systems.

3GPP network-function constructs such as AMF, SMF, UPF, NRF, PCF, UDM and NEF are logical discovery leads. They must not be declared as Application Components solely because they appear in a standard architecture. The assessment must determine how vendor systems realise the construct, whether the implementation boundary is identifiable, whether the realisation is an Application Component or another component specialisation, and whether the three-vendor rule is met.

### 8.2 Payment networks and payment systems

Investigate card networks, account-to-account payment systems, payment processors and payment technology platforms. Initial discovery areas include issuer and acquirer processing, authorisation, routing, switching, tokenisation, authentication, fraud and risk processing, clearing, settlement, reconciliation and payment orchestration.

Payment schemes, message standards, security standards and network rules are evidence about the domain. They are not components in themselves.

### 8.3 Financial networks and market infrastructure

Investigate financial messaging, trading venues, broker and dealer platforms, market data, order management, clearing, settlement, custody, collateral and reconciliation systems. Distinguish network services and messaging standards from the application systems that implement processing responsibilities.

### 8.4 E-commerce and digital commerce

Investigate commerce platforms, marketplaces and supporting systems. Initial areas include product information and catalogue management, pricing, promotion, cart, checkout, order management, inventory, fulfilment, returns, merchant management, payment orchestration and digital experience composition.

### 8.5 Enterprise and cross-domain application platforms

Investigate finance and accounting, human resources, procurement, supply chain, customer management, records, workflow, integration, data management, analytics, identity, security and AI-enabled application execution.

### 8.6 Additional domains

Further domains may be proposed where reputable standards authorities and vendor implementations establish a coherent, material system family. Expansion requires a documented rationale and must not fragment the taxonomy without evidence.

## 9. Candidate eligibility and exclusion test

A candidate must pass all applicable checks before it can be proposed for admission:

1. **Metamodel fit:** the concept conforms to the current canonical definition and a valid concrete specialisation.
2. **Implementation responsibility:** the concept denotes an identifiable application implementation responsibility or execution structure, rather than merely an outcome, business function or abstract capability.
3. **Component boundary:** the evidence supports a meaningful component boundary in the relevant application architecture and the catalogue's decomposition model.
4. **Distinctness:** the concept is distinguishable from existing catalogue records, aliases, synonyms, parent concepts and narrower implementation details.
5. **Vendor neutrality:** the proposed canonical identity and definition describe the concept, not one vendor's product or terminology.
6. **Implementation corroboration:** at least three distinct vendor-system implementations meet section 7.1.
7. **Evidence quality:** all material claims are traceable to acceptable primary sources and exact evidence locations.
8. **Classification:** the candidate is assigned to the correct component specialisation, domain and decomposition level under existing catalogue rules.
9. **Governance readiness:** the proposed record can satisfy the existing schema, documentation, provenance, lifecycle and conformance requirements.

The following are not Application Components solely by virtue of their names or existence:

- Business capabilities, business processes and business functions.
- Information System Functions.
- Information System Services and exposed service contracts.
- Integration Interfaces, APIs, protocols and message schemas.
- Standards-defined logical functions without demonstrated application implementation boundaries.
- Infrastructure, hardware, network appliances, operating systems and technology resources that belong to another authoritative catalogue.
- Vendor products, editions, licences, bundles and commercial packages as such.
- Features, routines, libraries or implementation details without a defensible component boundary.
- Generic platforms or suites whose component decomposition has not been evidenced.

Where a candidate is better classified as an Integration Component or another metamodel-defined kind, the assessment must record that result rather than force it into Application Component.

## 10. Candidate and evidence register requirements

The discovery work must maintain a candidate register and a separate evidence register. Neither is a substitute for canonical entity declarations.

### 10.1 Candidate register

Each candidate entry must include, at minimum:

- Stable candidate reference.
- Proposed vendor-neutral preferred name and working definition.
- Proposed metamodel entity and concrete specialisation.
- Proposed catalogue domain and F-level, marked provisional until assessed.
- Domain discovery stream.
- Source-defined names, synonyms and aliases.
- Candidate status: discovered, under-assessment, excluded, duplicate, deferred, admission-ready or admitted.
- Semantic eligibility rationale.
- Existing catalogue comparison result.
- Three-vendor corroboration status.
- Material distinctions and unresolved questions.
- Owning CR and review disposition.

### 10.2 Evidence register

Each evidence item must include, at minimum:

- Stable evidence reference.
- Source organisation and source class E1-E5.
- Document, specification, product or system name.
- Version, release or edition where available.
- Publication or revision date where available.
- Retrieval date.
- Canonical source URL and exact section, page, paragraph, table or repository path.
- Claim supported by the source.
- Whether the evidence is normative, implementation, corroborative or discovery-only.
- Candidate references supported.
- Independence and potential source-dependency notes.
- Reviewer assessment and any limitations.

Where a source is updated, preserve the earlier version reference and record the newer evidence separately. Do not silently replace the evidence underlying an existing admission decision.

## 11. Source register governance

The approved source register must record:

- Authority or vendor identity and official domain.
- Organisation type and mandate.
- Relevant technical scope.
- Approved evidence classes and permitted uses.
- Official specification, product documentation or project index.
- Versioning and publication practices.
- Known limitations or conflicts of interest.
- TM Forum exclusion screening.
- Date of review and approval.

Source approval is not blanket approval of every document, product claim or terminology item published by that organisation. Each evidence item remains subject to claim-level assessment.

A new standards body, industry authority or vendor source family may be added where its mandate and relevance are documented. Changes to the approved source policy require a governed CR or an explicitly authorised source-register maintenance change under this CR.

## 12. Relationship to subsequent CRs

This CR establishes the method and evidence controls only. It does not authorise bulk candidate declarations or admission.

| CR | Responsibility | Required output |
|---|---|---|
| CR-IS-CAT-03B | Catalogue baseline and coverage | Reconciled APC population, domain coverage, duplicate/overlap analysis and gap register |
| CR-IS-CAT-03C | Standards-led domain discovery | Source-backed candidate concepts and standards-to-construct mappings |
| CR-IS-CAT-03D | Vendor-system and product discovery | Named implementation evidence and vendor-to-concept mappings |
| CR-IS-CAT-03E | Candidate assessment and prioritisation | Assessed candidate register, exclusion register and admission-ready shortlist |
| CR-IS-CAT-03F onwards | Controlled admission tranches | Canonical records, evidence links, CR traceability and passing conformance results |

Each CR must be implemented in a separate PR under CR-MM-04 R2. Each admission tranche must be coherent, independently reviewable and supported by a reproducible evidence set.

## 13. Acceptance criteria

1. The CR defines a repeatable, evidence-led discovery and admission method.
2. The canonical metamodel remains the sole semantic authority.
3. Application Component and Integration Component eligibility remain distinct.
4. Information System Functions, Information System Services, Integration Interfaces and infrastructure remain distinct from component records.
5. The approved independent standards and industry authorities are explicitly listed with permitted evidential use.
6. TM Forum sources and TM Forum-derived material are explicitly excluded.
7. The existing contribution rule is clarified so the exclusion does not prohibit the independent authorities explicitly approved by this CR.
8. Named vendor systems and products are included as implementation evidence, not canonical entity identities.
9. The three-distinct-vendor corroboration requirement is retained and operationally defined.
10. Candidate and evidence registers have mandatory traceability fields.
11. Source classes distinguish normative, implementation, corroborative and discovery-only evidence.
12. The mobile-network stream treats 3GPP constructs as discovery leads requiring vendor-realisation assessment.
13. The payment, financial-market, e-commerce and enterprise streams are included.
14. Candidate exclusions, duplicate resolution and lifecycle distinctions are defined.
15. The current 1,043-record ISC baseline is correctly distinguished from the APC subset.
16. No bulk candidate admission is performed under this methodology CR.
17. Existing repository CI and governance controls remain satisfied.

## 14. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Standards-defined functions are admitted as components without implementation evidence | Require metamodel fit, vendor realisations and component-boundary assessment |
| Product catalogues become canonical entity lists | Treat products as evidence and retain vendor-neutral identities |
| One vendor's marketing terminology drives the taxonomy | Require three independent vendor implementations and independent semantic assessment |
| Existing records are duplicated | Complete CR-03B baseline and duplicate analysis before population |
| Standards or vendors use conflicting terms | Preserve source terminology separately and map to canonical metamodel concepts |
| TM Forum-derived material enters indirectly | Screen source provenance and require independent support for retained claims |
| Infrastructure or integration concerns are misclassified as APC | Apply concrete metamodel specialisation and catalogue boundary checks |
| Evidence becomes stale or irreproducible | Record exact versions, retrieval dates, source locations and immutable repository references |

## 15. Definition of done

CR-IS-CAT-03A is complete when the approved source classes and authority register, TM Forum exclusion, semantic eligibility controls, evidence hierarchy, three-vendor corroboration rule, candidate/evidence register contracts and subsequent CR sequence are established in repository artefacts; the contribution rule is aligned; and all applicable repository checks pass.

No candidate population is considered admitted through completion of this CR.

## 16. References

- `docs/governance.md` - authority hierarchy, CR-024 declaration contract and lifecycle policy.
- `docs/decomposition-guide.md` - F0-F5 decomposition and component documentation rules.
- `CONTRIBUTING.md` - repository contribution and change controls.
- `entities/v1-alpha/index.yaml` - generated ISC inventory baseline effective 2026-12-23.
- `reports/catalogue-conformance.yaml` - generated record-level conformance evidence.
- `technehub-labs/dea-metamodel` - authoritative Information System Component and specialisation definitions.
- `technehub-labs/dea-governance` - entity governance and identity continuity requirements.

---

End of CR-IS-CAT-03A.
