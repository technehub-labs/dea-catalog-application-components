# ImagingStudy Healthcare Component

# 1. Component name and identifier
- Component name: ImagingStudy Healthcare Component
- Identifier: `dea:information-system-component-fhir-imagingstudy-component`

# 2. Definition
Vendor-neutral healthcare component archetype for the ImagingStudy capability, grounded in the HL7 FHIR R5 ImagingStudy resource: Representation of the content produced in a DICOM imaging study. A study comprises a set of series, each of which includes a set of Service-Object Pair Instances (SOP Instances - images or other data) acquired or produced in a common context.  A series is of only one modality (e.g. X-ray, CT, MR, ul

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
  - Normative source: HL7 FHIR R5 ImagingStudy resource — https://hl7.org/fhir/ImagingStudy.html
  - Corpus EHR-cloud FHIR implementation surface: implemented across the major EHR-cloud FHIR surfaces: Epic (fhir.epic.com), Oracle Health (docs.oracle.com/en/industries/health), Google Cloud Healthcare API (cloud.google.com/healthcare-api/docs) and Azure Health Data Services (learn.microsoft.com/azure/healthcare-apis)
