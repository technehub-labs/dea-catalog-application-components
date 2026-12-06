# Carrier Ethernet Switching & Bridging Component

# 1. Component name and identifier
- Component name: Carrier Ethernet Switching & Bridging Component
- Identifier: `dea:information-system-component-carrier-ethernet-switching-bridging-component`

# 2. Definition
Vendor-neutral telco network-function archetype: the management class defined by the published standard cited below and realized across independent network-vendor implementations.

# 3. Purpose and scope
Industry extension of the cross-industry base: a telecom network component any operator or vendor can model with; the normative source is the published standard (3GPP / ETSI / O-RAN Alliance) and the corroborating vendors are evidence-only (G-12). TMF sources are excluded per owner directive (2026-12-06).

# 4. Component type
IntegrationComponent

# 5. F-level assignment
F2

# 6. Component-domain assignment
`iscc:domain:integration`

# 7. Orthogonal classification facets
- Component kind: igc
- Industries: cross-industry, telecom
- Sub-classification: industry extension: telco (3GPP / ETSI / O-RAN standards)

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
  - Normative source: IEEE Std 802.1Q (bridging and VLANs) — https://standards.ieee.org
  - Corpus vendor implementations: Cisco IOS-XR NCS; Juniper PTX; Nokia 7750 SR; Ciena Waveserver
