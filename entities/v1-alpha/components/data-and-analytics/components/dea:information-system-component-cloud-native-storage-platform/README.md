# Cloud Native Storage Component

# 1. Component name and identifier
- Component name: Cloud Native Storage Component
- Identifier: `dea:information-system-component-cloud-native-storage-platform`

# 2. Definition
Generic vendor-neutral platform component family for cloud native storage — the reusable class of cloud-native platform components providing this capability.

# 3. Purpose and scope
Normative archetype for cloud native storage across industries; corroboration spans the CNCF ecosystem and a second implementation corpus. Vendor products remain evidence-only (G-12).

# 4. Component type
ApplicationComponent

# 5. F-level assignment
F2

# 6. Component-domain assignment
`iscc:domain:data-and-analytics`

# 7. Orthogonal classification facets
- Component kind: data
- Industries: cross-industry
- Sub-classification: corpus family: CNCF 'Cloud Native Storage'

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
  - Corpus CNCF Landscape — 'Runtime' / 'Cloud Native Storage' members: [Afi.ai](https://afi.ai/kubernetes-backup); [Alibaba Cloud File Storage](https://www.alibabacloud.com/product/nas); [Alibaba Cloud File Storage CPFS](https://www.alibabacloud.com/); [Alluxio](https://www.alluxio.io/)
  - Corpus second-source — Ceph; MinIO (Debian packages)
  - Corpus registry: CNCF Landscape (https://landscape.cncf.io); source tree https://github.com/cncf/landscape
