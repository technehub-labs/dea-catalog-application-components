# MedicationStatement Healthcare Component

# 1. Component name and identifier
- Component name: MedicationStatement Healthcare Component
- Identifier: `dea:information-system-component-fhir-medicationstatement-component`

# 2. Definition
Vendor-neutral healthcare component archetype for the MedicationStatement capability, grounded in the HL7 FHIR R5 MedicationStatement resource: A record of a medication that is being consumed by a patient.   A MedicationStatement may indicate that the patient may be taking the medication now or has taken the medication in the past or will be taking the medication in the future.  The source of this information can be the patient, significant

# 3. Purpose and scope
Normative archetype for interoperable healthcare information exchange; the industry-extension rule grounds the class in the published FHIR R5 resource definition (sub-classification denoted). Vendor products remain evidence-only (G-12).

# 4. Component type
ApplicationComponent

# 5. F-level assignment
F2

# 6. Component-domain assignment
`iscc:domain:core-operations`

# 7. Orthogonal classification facets
- Component kind: apc
- Industries: cross-industry, healthcare
- Sub-classification: industry extension: healthcare (HL7 FHIR R5 resource)

# 8. Composition (parent, children)
- Parent: (none — P6 archetypes are family-level; composition lands with the atomic decomposition tranches)
- Children: (none)

# 9. Composition edges
(none in this tranche)

# 10. Functional realization (functions realized by this component)
- (populated by a later functional-realization tranche; see the metamodel relationship catalogue)

# 11. Cross-references (components related by other metamodel relationships)
- (populated by a later cross-reference tranche)

# 12. Hosting and deployment
Deferred to per-deployment CRs (P4 precedent): deployment-specific across the corroborating implementations.

# 13. Criticality and security posture
Deferred to per-deployment CRs (P4 precedent).

# 14. Performance characteristics
Deferred to per-deployment CRs (P4 precedent).

# 15. Disaster recovery posture
Deferred to per-deployment CRs (P4 precedent; standard RTO/RPO per criticality class applies when assigned).

# 16. Compliance posture
Deferred to per-deployment CRs (P4 precedent).

# 17. Owner
Emmanuel A. Otchere

# 18. Change history
- 2026-12-06 — CR-IS-CAT-02C-P6: initial vendor-neutral archetype admission (P6 tranche).

# 19. References

Corroborating implementations (G3 gate: >= 3 implementations from >= 2 corpora):
  - Normative source: HL7 FHIR R5 MedicationStatement resource — https://hl7.org/fhir/MedicationStatement.html
  - Corpus EHR-cloud FHIR implementation surface: implemented across the major EHR-cloud FHIR surfaces: Epic (fhir.epic.com), Oracle Health (docs.oracle.com/en/industries/health), Google Cloud Healthcare API (cloud.google.com/healthcare-api/docs) and Azure Health Data Services (learn.microsoft.com/azure/healthcare-apis)
