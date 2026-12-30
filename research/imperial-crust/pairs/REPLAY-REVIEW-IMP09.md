# IMP-09 independent replay review (draft)

_DRAFT — local only, activation not requested. Independent research, not
Imperial affiliation. Offline only: no live API, venue probe, credentials,
trading, signing, or deployment. 0.25 SOL equivalent unpaid/not escrowed
per BOUNTIES.md; deadline 2027-01-06._

## What was replayed

From the pinned repository revision (`8a46e63`, PR #1206 merge; draft base
`d25bf7d`):

    python research/imperial-crust/pairs/run_pairs.py --check

Result (2026-12-30, local machine):

    check OK: 22 cases, 7 accepted, 15 refused, model and reference agree

## Source pins and checksums (SHA-256)

| File | SHA-256 |
|---|---|
| `pairs_model.crust` | `15E46B1DD2BB71F43DA74323A6932149AC00346F0E527B3279A9BB145D58BEE5` |
| `reference_pairs.py` | `5BB4C724164EB521B1C6FCB20A76C4BB33106D4AEEC2EC12069DC0E23AF73BB4` |
| `fixtures_pairs.json` | `C0AC325BCEED71555A954630C5F6A1C5B8F23F021021379EE81D92B4CE8CF983` |
| `results_pairs.json` | `37EB42C55A3FBE544C10C64CF08305E70FC40A908D16B54F326DAE305A1B4C5D` |
| `SOURCES-PAIRS.md` | `F3616991C28992DFE4CCC67FD863D663C6B562CDEFD580D3DE1BB816BD8716C5` |

## Findings

- Model side (Crust `pairs_model.crust` via repo interpreter) and the
  independent reference (`reference_pairs.py`, shares no code with model)
  agree on all 22 fixture cases: 7 accepted, 15 refused.
- Output is deterministic (sorted keys, no timestamps) per `run_pairs.py`.
- Documented-facts discipline in `SOURCES-PAIRS.md` is sound: wire scales
  marked unknown, no live availability inferred, no live data used.

## Limitations

- Replay covers only the shipped fixtures; it does not establish behavior
  on live markets, other scales, or unlisted pairs.
- Agreement between model and reference shows internal consistency, not
  correctness against any live venue (none was contacted).
- Compiler pin in `SOURCES-PAIRS.md` (`b1eef74c…`) was not re-verified
  against a fresh toolchain download in this offline replay.

## Disclosure

AI assistance used for drafting/review automation; human DCO sign-off
applies. Independent review: this replay was run fresh from the pinned
fixtures rather than trusting committed `results_pairs.json`.
