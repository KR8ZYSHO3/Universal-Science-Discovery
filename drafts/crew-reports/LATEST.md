# USDR crew briefing

Generated **2026-11-30 17:57 UTC**. Foreman only; not a scientific result.

**Do not promote this run to `cross-domain/`, `unknowns-catalog/`, or `hypotheses/` without a human.**
Wave Factory output stays in gitignored `drafts/wave_factory/`.

Flags: skip_harvest=True, skip_scout=False

## Harvester

- skipped (`--skip-harvest`)

## Scout (Wave Factory)

- wave_factory exit **0**
- staged (gitignored): bridges=0, unknowns=0, hypotheses=0
- these are **candidates**, not findings. Human review before promote.
  `[wave-factory] No candidates survived filtering and dedupe.`

## Unknown miner (unsolvables — you do not need to do this)

- mine_unknowns exit **0**  staged unknowns=0
  `[mine-unknowns] scanned=204 gap-hits=0 (deduped)`
  `[mine-unknowns] staged under drafts/unknowns_harvest`
  `Promote unknowns only: python scripts/harvesters/promote_unknowns.py --apply`
  `Do not promote bridges from this path.`
- promote_unknowns dry-run exit **0**
  `[promote-unknowns] no stage dir /home/runner/work/Universal-Science-Discovery/Universal-Science-Discovery/drafts/unknowns_harvest`
- auto-landed harvested unsolvables exit **0** (u-gap-* only; no bridges)
  `[promote-unknowns] no stage dir /home/runner/work/Universal-Science-Discovery/Universal-Science-Discovery/drafts/unknowns_harvest`
- You do not need to run promote. The clock did it.
- Wave Factory **bridges** are still not auto-promoted.

## Auditor

- `validate_schemas.py` exit **0**
  `OK: all hypothesis, unknown-catalog, cross-domain bridge, crosscheck protocol, phenomenology, pioneer, and breakthrough-gap YAML files validate. (5 crosscheck protocols, 11 phenomenology entries, 18 pioneer entries, 24 breakthrough-gap entr`
- `promote_wave_factory_batch.py` dry-run exit **1** (never `--apply`)
  `[promote-wave-factory] Stage directory not found: /home/runner/work/Universal-Science-Discovery/Universal-Science-Discovery/drafts/wave_factory`
- `audit_quality.py` exit **0**
  `Quality Audit Results:`
  `  ERRORS:   0`
  `  WARNINGS: 0`
  `  INFO:     47`
  `Report written to /home/runner/work/Universal-Science-Discovery/Universal-Science-Discovery/drafts/crew-reports/quality.md`

## Tester (contracts only — no live exponent run)

- habitat JS reports the fit (not a preset result): **yes**
- habitat Python either-wrap estimator present: **yes**
- Crosscheck CI workflow present: **yes**
- live Crosscheck Monte Carlo is **not** this crew's job (too long; human/CI).

## What you do next

1. Read this briefing (and the bot PR if one opened).
2. Open interesting staged YAML under `drafts/wave_factory/` locally.
3. If a triple is real math, promote with `python scripts/harvesters/promote_wave_factory_batch.py --stage drafts/wave_factory --apply` **after** you edited the translation table — never blindly.
4. Do not loosen Crosscheck gates so the night job looks greener.
