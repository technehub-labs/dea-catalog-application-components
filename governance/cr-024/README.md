# CR-024 consumer adoption: System Functions

This repository adopts the owner-confirmed System Functions snapshot pair for
build-time cross-catalogue reference validation.

## Pinned catalogue

- Catalogue: `urn:opendea:catalog:system-functions`
- Authoritative index: `entities/v1-alpha/index.yaml`
- Index entries: `domains`
- Domain index field: `index`
- Entity collection: `functions`
- Canonical identifier: `id`
- Lifecycle field: `lifecycle_status`
- Historical and current label: `v1-alpha/index-1.3`
- Immutable revision: `0bf44e27587a969481f7fdd2259c8f3b26d4a998`

The same owner-approved immutable revision supplies both temporal views.
The `v1-alpha` prefix and index version are source catalogue metadata, not
independent Git release tags. The full commit SHA is the authoritative source
revision.

## Production-referenceability boundary

The pinned System Functions catalogue currently contains functions with
`lifecycle_status: planned`. The CR-024 production validator does not treat
`planned` as eligible for new production references. This consumer adoption
therefore establishes exact snapshot resolution and consumer-side pin
configuration only; it does not assert that planned functions are production
referenceable.

Planning/design-time reference validation requires a separately governed
non-production mode. That mode is not enabled by this adoption.

## Temporal semantics

An upstream change does not retroactively invalidate the identity of a
consumer artifact rooted in this pin. A later approved current revision
triggers continued-use revalidation; it does not rewrite the historical pin.
Resolution is performed at build time, not by runtime catalogue lookup.
