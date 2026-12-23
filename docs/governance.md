# Governance :  Information System Component catalogue

CR-IS-CAT-02 (2026-10-18). The governance model for the ISC catalogue.

## Authority hierarchy

1. **dea-metamodel**: normative semantic entity definitions, schemas and relationships.
2. **dea-architecture-framework**: OpenDEAM allocation and architecture-level relationships.
3. **dea-governance**: entity governance and identity continuity requirements.
4. **This repository** (`dea-catalog-information-system-components`): ISC taxonomy, catalogue instances, decomposition, documentation and catalogue-level relationships.

The catalogue MUST NOT:
- Redefine `dea:InformationSystemComponent`.
- Introduce competing metamodel entity types.
- Reclassify Business Capabilities as Information System Components.
- Reassign existing entity identifiers.
- Manually modify generated metamodel artefacts.

## Programme-wide governance (G-01..G-12)

| Rule | Requirement |
|---|---|
| G-01 | `dea:InformationSystemComponent` is the only canonical entity for new catalogue records. |
| G-02 | Legacy `dea:ApplicationComponent` identity remains traceable. |
| G-03 | Metamodel definitions remain authoritative in `dea-metamodel`. |
| G-04 | OpenDEAM allocation remains authoritative in `dea-architecture-framework`. |
| G-05 | Taxonomy nodes are catalogue classifications, not metamodel entities. |
| G-06 | Classification and functional decomposition are separate structures. |
| G-07 | Every active component has machine-readable content and individual documentation. |
| G-08 | Every relationship uses an authorized semantic contract. |
| G-09 | Catalogue completeness must be evidenced, not assumed. |
| G-10 | All generated artefacts must be reproducible and validated. |
| G-11 | Metric definitions remain owned by the Metric catalogue. |
| G-12 | No implementation-specific component becomes canonical merely because it exists in an application. |

## CR-024 declaration and lifecycle contract

The authoritative entity declarations are the individual `component.yaml` records under:

```
entities/v1-alpha/components/<domain>/components/<component-directory>/component.yaml
```

The domain-level `index.yaml` files and `entities/v1-alpha/index.yaml` are navigation and inventory projections. They are not substitutes for the component record. The canonical cross-catalogue identifier is the record's `id` field, validated by `schemas/entities/information-system-component.v2.json` against the `dea:information-system-component-<slug>` pattern.

The v2 schema defines the lifecycle values `proposed`, `active`, `deprecated` and `retired`. For cross-catalogue consumers, the owner-adopted referenceability policy is:

| Lifecycle status | New references | Existing references |
|---|---|---|
| `proposed` | Not permitted | Not applicable; proposal is not admitted |
| `active` | Permitted, subject to the admission checks below | Permitted |
| `deprecated` | Not permitted for new dependencies; explicit exception and migration rationale required | May be retained temporarily with a migration plan and review |
| `retired` | Not permitted | Must be removed or redirected; historical snapshots may retain the identifier for audit |

Lifecycle status is not, by itself, an admission decision. There is no separate per-record `admission` field in the v2 schema. Admission is determined by the generated conformance evidence and the repository's mandatory validation gates.

A component is eligible as a new cross-catalogue reference target only when all of the following hold at the consumer's pinned immutable repository revision:

1. The individual `component.yaml` exists at the authoritative path and its `id` is unique in the pinned catalogue snapshot.
2. The record validates against the v2 schema and its component-domain identifier is registered.
3. The record's structural, semantic and governance conformance results are `pass`.
4. Its lifecycle status is `active`.
5. The catalogue-wide reference-integrity report has `unresolved_count: 0`. Forward references must remain explicitly declared with their owning change request; they are not treated as resolved target records.

The per-record `cross_catalogue: partial` result describes incomplete outgoing relationship coverage and does not, by itself, invalidate the component's identity as a target. It does not authorize consumers to treat any forward-declared outgoing target as admitted or resolved. The reference-integrity report remains the decisive gate for unresolved endpoints.

## CR-024 snapshot and pinning

Consumers MUST pin an immutable Git commit SHA, not a moving branch name. The repository's `v1-alpha` label and the catalogue index's internal history version are not release tags. A consumer manifest must record the repository URL, commit SHA, schema version, declaration path/field contract, lifecycle policy, and the date and evidence source of owner confirmation. A newer commit triggers re-validation of continued use; it does not retroactively alter the identity of an artifact already rooted in an earlier pinned snapshot.

The catalogue index is a generated inventory projection and must reconcile to `reports/catalogue-conformance.yaml`. A stale index must not be used as evidence of current population counts.

## DRIFT-4 doctrine (per CR-019)

`dea:InfrastructureComponent` stays under `dea:SolutionComponent` (broader than the IS concern). The IFC records are migrated to a separate catalog (`dea-catalog-infrastructure-components`) in a follow-on CR-IS-CAT-02-IFC.

## Change management

Changes to this catalog are governed by the 5-CR programme template (per the standing rule ratified 2026-10-18). The 5-CR cascade is:
- CR-IS-CAT-02 (this CR; the foundation)
- CR-IS-CAT-02A (taxonomy)
- CR-IS-CAT-02B (documentation)
- CR-IS-CAT-02C (population)
- CR-IS-CAT-02D (integration)

Each CR is a single PR. CR-MM-04 R2 (one CR per PR) is enforced.

## References

- `change-requests/CR-IS-CAT-02-information-system-components-rename.md` (the CR doc)
- `migrations/legacy-application-component-map.yaml` (the migration map)
- `technehub-labs/dea-metamodel/change-requests/CR-019-information-system-component.md` (the canonical entity)
- `technehub-labs/dea-catalog-system-functions/change-requests/CR-IS-CAT-01*.md` (the 5-CR ISF programme; the template)
- `technehub-labs/dea-governance/change-requests/CR-012-*.md` (the entity governance standard)
- `reports/catalogue-conformance.yaml` (per-record conformance evidence)
- `reports/reference-integrity.yaml` (cross-catalogue endpoint resolution evidence)
