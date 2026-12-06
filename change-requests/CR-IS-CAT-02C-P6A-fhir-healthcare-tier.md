# CR-IS-CAT-02C-P6A: Healthcare Tier Completion (159 FHIR Components)

| Field | Value |
|---|---|
| CR id | CR-IS-CAT-02C-P6A |
| Owner | Emmanuel A. Otchere |
| Author | Emmanuel A. Otchere |
| **Reviewer** | Emmanuel A. Otchere |
| Status | Proposed |
| Date | 2026-12-06 |
| Scope | dea-catalog-application-components (entities/, reports/, scripts/) |
| Metamodel | dea-metamodel (`dea:ApplicationComponent` under the ISC family) |
| Related | CR-IS-CAT-02C-P6 (the tranche this completes), CR-022F resolution programme |

## Objective

Complete CR-IS-CAT-02C-P6's healthcare tier (its "B1" row): 159
vendor-neutral healthcare component archetypes grounded one-to-one in
the **HL7 FHIR R5** published resource set — the normative industry
architecture — landing the catalogue at **1,043 records** (1,043/1,043
README-covered, 10/10 domains, reports idempotent).

## Corpus

- **Normative source**: HL7 FHIR R5 `profiles-resources` bundle
  (hl7.org/fhir/R5) — 162 resources; the abstract type-hierarchy roots
  (Resource, DomainResource, MetadataResource) are excluded as
  non-domain components.
- **Sub-classification denoted** per record: `industry extension:
  healthcare (HL7 FHIR R5 resource)`; industries pair
  `[cross-industry, healthcare]`.
- **Corroboration (G3)**: the EHR-cloud FHIR implementation surface —
  Epic (fhir.epic.com), Oracle Health, Google Cloud Healthcare API,
  Azure Health Data Services — cited per record alongside the normative
  spec page (hl7.org/fhir/<Resource>.html).
- Records per the six-gate cadence of P6 (archetype-not-product G-12;
  uniform citations; v2-schema hold; family-level, no composition
  edges).

## Acceptance criteria

1. 1,043/1,043 records v2-schema-valid with 19-section READMEs and
   registered domains.
2. Conformance reports green and idempotent (documentation-coverage
   1043/1043; taxonomy 10/10; reference-integrity unresolved=0).
3. CI green (validate-entities, validate-taxonomy, validate-catalogue,
   validate-allocation).

## NOT-List

- Does NOT admit vendor products as records (G-12).
- Does NOT reference TMF artifacts or sources (owner directive).
- Does NOT modify P1–P6 records.
- Does NOT claim per-resource vendor support beyond the corpus-level
  implementation surface cited.
