# CR-IS-CAT-02G: CR-024 Declaration Contract and Consumer Baseline

| Field | Value |
|---|---|
| CR | CR-IS-CAT-02G |
| Title | CR-024 Declaration Contract and Consumer Baseline |
| Status | Proposed |
| Type | Governance clarification and catalogue-index reconciliation |
| Repository | technehub-labs/dea-catalog-application-components (canonical target name: dea-catalog-information-system-components) |
| Author | Emmanuel A. Otchere |
| Date | 2026-12-23 |
| Related | dea-governance CR-024; CR-IS-CAT-02D; CR-IS-CAT-02E; CR-IS-CAT-02F |

## 1. Purpose

This change records the catalogue owner's confirmation requested by issue #16 for adoption of the CR-024 cross-catalogue referential-integrity validator. It establishes the authoritative declaration surface, identifier field, lifecycle vocabulary, referenceability policy, admission checks and consumer pinning requirements.

It also reconciles the catalogue-level inventory index to the generated conformance inventory. The current index at the baseline revision reported 735 records, omitted the P6 and P6A population, and duplicated the ISCC-09 and ISCC-10 domain entries. The generated conformance inventory reports 1,043 records.

## 2. Owner confirmation

1. **Authoritative declaration surface:** `entities/v1-alpha/components/<domain>/components/<component-directory>/component.yaml`. Domain indexes and the catalogue-level index are projections, not declaration records.
2. **Canonical identifier:** the individual record's `id` field. The v2 schema validates the `dea:information-system-component-<slug>` identifier pattern.
3. **Lifecycle vocabulary:** `proposed`, `active`, `deprecated`, `retired`, as defined by `schemas/entities/information-system-component.v2.json`.
4. **Referenceability:** only `active` records may be newly referenced. `deprecated` records may be retained only by existing consumers under an explicit migration plan; no new dependencies. `proposed` and `retired` records are not eligible targets.
5. **Admission:** no separate `admission` field exists. Admission is established by record presence and uniqueness, v2 schema validity, registered domain, structural/semantic/governance conformance pass, active lifecycle status, and a catalogue-wide reference-integrity report with zero unresolved endpoints. Declared forward references remain forward and do not become resolved by declaration alone.
6. **Cross-catalogue partial:** a per-record `cross_catalogue: partial` result describes incomplete outgoing relationship coverage. It does not invalidate that record as a target when the target's own mandatory gates pass and the catalogue-wide unresolved count is zero. It does not authorize use of forward-declared outgoing targets.

## 3. Consumer pinning

Consumers MUST pin an immutable Git commit SHA. Branch names are not valid historical pins. The `v1-alpha` designation and internal index history versions are not release tags. Consumer evidence must record the repository URL, immutable SHA, schema version, declaration path and field, lifecycle/referenceability contract, confirmation date and source.

The baseline used for this CR was main commit `71c5b343d17cbd14bb30aad1525ef83e6c69b283` (merged PR #15, 2026-12-06). This is a historical baseline, not the post-merge pin for this CR. Consumers must pin the resulting merge commit after this CR is merged.

## 4. Inventory reconciliation

The catalogue index is corrected to match `reports/catalogue-conformance.yaml` at the baseline: 1,043 unique records across 10 domains. The F-level distribution is F0 34, F1 63, F2 409, F3 509, F4 28 and F5 0. Domain counts are taken from the generated per-record inventory, not inferred from the previous stale index.

## 5. Scope

- Add the owner-confirmed declaration and lifecycle contract to `docs/governance.md`.
- Reconcile `entities/v1-alpha/index.yaml` to the generated conformance inventory and remove duplicate domain entries.
- Register this CR in `change-requests/README.md`.

## 6. Acceptance criteria

1. The declaration path and identifier field match the actual repository structure and v2 schema.
2. Lifecycle values match the v2 schema exactly.
3. Referenceability and admission rules are explicit and distinguish lifecycle from conformance.
4. Forward references are not misrepresented as resolved endpoints.
5. The catalogue index contains each of the 10 domains exactly once.
6. Domain counts sum to 1,043 and F-level counts sum to 1,043.
7. The change is limited to this CR and does not alter component identities, record content, schemas, relationships or validator implementation.
8. Consumer pins are immutable commit SHAs and the post-merge SHA is recorded in the adoption evidence.

## 7. Verification

The inventory reconciliation is based on the 1,043 records in `reports/catalogue-conformance.yaml` and the reference-integrity report's `unresolved_count: 0`. CI must run the repository's existing allocation, taxonomy, entity and catalogue validation workflows. Any generated report drift is to be corrected by the canonical report generator, not by hand-editing report outputs.

---

End of CR-IS-CAT-02G.
