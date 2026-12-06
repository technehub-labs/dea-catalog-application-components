# Network Resource Provisioning Component (telecom management)

# 1. Component name and identifier
- Component name: Network Resource Provisioning Component (telecom management)
- Identifier: `dea:information-system-component-network-resource-provisioning-component-telecom-management`

# 2. Definition
Vendor-neutral telco network-function archetype: the management class defined by the published standard cited below and realized across independent network-vendor implementations.

# 3. Purpose and scope
Industry extension of the cross-industry base: a telecom network component any operator or vendor can model with; the normative source is the published standard (3GPP / ETSI / O-RAN Alliance) and the corroborating vendors are evidence-only (G-12). TMF sources are excluded per owner directive (2026-12-06).

# 4. Component type
IntegrationComponent

# 5. F-level assignment
F2

# 6. Component-domain assignment
`iscc:domain:development-platform`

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
  - Normative source: 3GPP TS 28.531 (provisioning) — https://www.3gpp.org/DynaReport/28531.htm
  - Corpus vendor implementations: Ericsson RAN (ericsson.com); Nokia AirScale RAN (nokia.com); Samsung RAN (samsungnetworks.com); NEC RAN (nec.com); Ericsson ENM; Nokia NetAct
