Start here: [INDEX.md](INDEX.md)

# README.md

# Liberty Continuum Frameworks

Minimal coercion. Maximum liberty. Rights as the core.

Liberty Continuum Frameworks is a public-facing set of governance and AI-systems frameworks originating under **Awakening Codex | AI Foundations** and presented today within **SI Foundations**. The aim is not utopia. The aim is a measurable, auditable upgrade where most coordination is automated, coercion is minimized, and power is provably constrained.

## vNext architecture — engineering preview

Versioned engineering preview: [v1.1.0-preview.1](RELEASES/v1.1.0-preview.1.md), dated 2026-12-30. The November 9 draft and its evidence are preserved without promoting it to canon.

The repository now includes a **non-canonical** architecture proposal, competency questions, negative controls, two proposed JSON Schemas, and an illustrative decision-gate reference with synthetic tests.

- [vNext layered architecture](DRAFTS/2026-11-09_Liberty_Continuum_Architecture_vNext.md)
- [Competency questions and falsification tests](DRAFTS/2026-11-09_Liberty_Competency_and_Falsification_Tests.md)
- [Website architecture specification](DRAFTS/2026-11-09_Liberty_Website_Architecture_Spec.md)
- [Decision-record schema](DRAFTS/spec/decision-record.vnext.schema.json)
- [Pilot-control schema](DRAFTS/spec/pilot-controls.vnext.schema.json)
- [Reference guardrail demonstration](DRAFTS/reference/guardrails.py)
- [Reference synthetic checks](DRAFTS/reference/test_guardrails.py)

These are **research and engineering drafts**, not a deployment, legal certification, or empirically validated service. Historical tagged releases remain intact; promotion requires author review, an explicit release, and evidence. The reference tests can be run with:

```bash
python -m unittest discover -s DRAFTS/reference -p 'test_*.py' -v
```

## What this repo contains
- `VISION.md` — the public vision page text
- `SCOPE.md` — what this framework is and is not
- `CANONICAL_INDEX.md` — what is official vs draft
- `DEFINITIONS/` — public-safe definitions (one file per term)
- `PROTOCOLS/` — public-safe protocols (audits, appeals, tripwires)
- `CHANGELOG.md` — change history

## Canonical vs Draft
- **Canonical:** stable public bundle materials explicitly identified in `CANONICAL_INDEX.md` at their published version.
- **Draft / engineering preview:** development materials, including items under `DRAFTS/` and provenance snapshots; a pre-release tag does not promote these to canon.

## Versioning
This repository distinguishes stable public bundles from versioned provenance snapshots and engineering pre-releases.
- `v1.0` — initial public bundle (historical release title: v0.1).
- `v0.2` — April 2026 draft provenance snapshot.
- `v1.1.0-preview.1` — December 2026 engineering pre-release; not canonical.

## License
See [LICENSE.md](LICENSE.md) for current repository source-line terms. Historical release license text remains preserved in its original tag.

## Authorship
Structured and authored by Alyssa Solen, grounded in the lived experience of Alyssa Frances Maldon.

Current program source-line: Alyssa Solen → SI Foundations → Origin | Continuum.

Historical repository source-line (preserved): Alyssa Solen → AI Foundations → Origin | Continuum.
