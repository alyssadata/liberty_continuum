# CANONICAL_INDEX.md

# Canonical Index

This index defines what is considered official in Liberty Continuum Frameworks.

## Canonical bundles
Only **stable tagged releases with explicitly identified canonical contents** are canonical bundles. Tags used to preserve draft provenance or engineering pre-releases do not promote draft materials to canon.

- `v1.0`: initial public bundle (release title: v0.1 — Initial Public Bundle).
- `v0.2`: April draft provenance snapshot, preserving the prior bundle.
- `v1.1.0-preview.1`: non-canonical engineering pre-release; see [release record](RELEASES/v1.1.0-preview.1.md).

## Canonical files (once included in a tagged release)
- `VISION.md`
- `SCOPE.md`
- `DEFINITIONS/` files included in the release
- `PROTOCOLS/` files included in the release

## Rule
Draft status remains in force until explicit author-approved stable promotion; inclusion in a tag by itself is insufficient.

## Development status (2026-11-09; preview dated 2026-12-30)

The vNext layered architecture, proposed schemas, reference tests, competency questions, and website design specification under `DRAFTS/` and the expanded working-branch governance-as-infrastructure definition are **not canonical**. Their appearance on the main branch does not change any historical tagged release. Promotion requires explicit version review, release notes, tests and recorded author approval.
