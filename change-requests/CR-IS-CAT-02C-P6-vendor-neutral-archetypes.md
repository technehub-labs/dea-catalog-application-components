# CR-IS-CAT-02C-P6: Vendor-Neutral Archetype Tranche (149 Components)

| Field | Value |
|---|---|
| CR id | CR-IS-CAT-02C-P6 |
| Owner | Emmanuel A. Otchere |
| Author | Emmanuel A. Otchere |
| **Reviewer** | Emmanuel A. Otchere |
| Status | Proposed |
| Date | 2026-12-06 |
| Scope | dea-catalog-application-components (entities/, taxonomy indexes, reports/, scripts/) |
| Metamodel | dea-metamodel (`dea:ApplicationComponent` / `dea:IntegrationComponent` under the ISC family) |
| Related | CR-IS-CAT-02C-P4 (vendor-neutral precedent; G-12), CR-IS-CAT-02C-P5 (atomic verbs), CR-022F resolution programme, dea-metamodel CR-MET-023/024 (companions) |

## Objective

Extend the catalogue with the P6 vendor-neutral archetype tranche: **149
new component records** (F2 families + F3 sector forms) built under the
six-gate uniform admission cadence, taking the catalogue to 884 records
(884/884 README-covered; 10/10 domains; reference-integrity 15/12/0;
reports idempotent).

## The six-gate uniform admission cadence

1. **Archetype, not product** (G-12): every record is a reusable
   component class; vendor products appear only as corroboration
   citations (README §19 References).
2. **Uniform citation shape**: every corroboration cites
   `Corpus <name> — <entry>`; normative standards cite the published
   document URL.
3. **≥3 implementations from ≥2 corpora** per record; categories/families
   the fetched corpora cannot double-corroborate are **skipped
   honestly** (not padded).
4. **Industries + sub-classification denoted** per record (README §7):
   cross-industry base first, sector extensions tagged
   `industry extension: <sector> (<normative source>)`.
5. **Full repo hold**: v2 schema (884/884 validate), registered domain,
   facets, 19-section README, composition kinds/depth rules (P6 records
   are family-level; parentless by design with composition deferred to
   the atomic tranches — no edges, hence no cardinality exposure).
6. **Directory safety**: archetype placement per registered domain keeps
   every directory far under the R5 watch line.

## Corpus composition (owner-reviewed; TMF sources excluded per owner directive)

| Tier | Count | Normative source | Corroboration corpora |
|---|---:|---|---|
| A1 self-hosted application families | 17 | awesome-selfhosted category pages (github.com/awesome-selfhosted) | ASH members + curated SaaS stacks |
| A2 cloud-native platform families | 29 | CNCF Landscape subcategories (github.com/cncf/landscape) | CNCF members + curated Debian/SaaS stacks |
| B2 cross-ERP backbone families | 23 | published ERP module catalogues | Odoo 18 (633 modules), ERPNext v15, Dolibarr |
| B3 telco network functions | 33 | **3GPP** TS 23.501/23.228/23.401/28-series, **ETSI** GS NFV 002/003, **O-RAN Alliance** architecture, **ITU-T** G.984/G.9807.1/G.989/G.9701/G.709/M.3010/Y.1540/H.248/H.711-codecs, **IEEE** 802.3/802.11/802.1Q/802.1X | vendor stacks (Ericsson, Nokia, Samsung, Mavenir, Calix, Adtran, Cisco, Juniper, Ciena, ...) |
| B4 curated sector forms | 47 | widely published sector component forms (banking, insurance, utilities, public-sector, education, retail, travel-logistics, healthcare, media, technology, manufacturing, cross-industry) | ≥3 named vendors per form |
| B1 healthcare families | +~148 in a follow-up push of this same tranche | HL7 FHIR R5 resources (hl7.org/fhir) | EHR-cloud FHIR surfaces (Epic, Oracle Health, Google Cloud Healthcare, Azure Health Data Services) |

(TM Forum / TMF artifacts and sources are excluded from this tranche and
all corpus work per the owner's ruling of 2026-12-06; the telco tier is
grounded in 3GPP, ETSI, O-RAN Alliance, ITU-T and IEEE instead.)

## Honest-size statement

The tranche lands at what the fetched published corpora double-corroborate
— 149 records now, with the healthcare (FHIR) tier landing in the same
tranche once its 50 MB normative download completes (same CR, amended
commit). The owner's ~5,000 aspiration for this catalogue is real but
requires the deeper published layers, named here as the follow-up path:
the BIAN v14 service-definition corpus (322 service domains and ~5,000
service definitions — the portal requires a crawl or the licensed
distribution), the licensed TMF-independent fixed/mobile management
layers at atomic granularity, FHIR implementation-guide extensions, and
per-family F2→F3/F4 functional decompositions of the existing P6
families. Those are tranche P7 material with their own evidence CRs;
this tranche does not pad toward a count at the cost of G-12 or the
citation gate.

## Acceptance criteria

1. Local record validation: 884/884 v2-schema-valid, README-covered,
   registered domains.
2. `scripts/generate_conformance_reports.py` green and idempotent
   (re-run byte-stable): documentation-coverage 884/884; taxonomy 10/10;
   reference-integrity unresolved=0.
3. `git diff --quiet` on a second report run (idempotency check).
4. CI green: validate-entities, validate-taxonomy, validate-catalogue
   (14 steps incl. cardinality + id-gate), validate-allocation.

## NOT-List

- Does NOT admit vendor products as records (G-12).
- Does NOT reference TMF artifacts or sources (owner directive).
- Does NOT add composition edges (family-level tranche; no cardinality
  exposure).
- Does NOT modify existing P1–P5 records.
- Does NOT claim instance-level vendor support beyond the cited corpus
  entries and stacks.
