# Starflight gameplay research

Independent observational research on the original DOS edition of *Starflight*, using color EGA display and DOSBox. It studies the relationships between player actions, game state, and observed outcomes — not a replacement for the original game.

## Contents

**For AI agents and automated analysis:** start with [llms.txt](llms.txt), the [machine-readable dataset manifest](data/manifest.json), and the [AI data-access and interpretation guide](docs/ai-data-guide.md). These describe partition discovery, schemas, joins, corrections, provenance, and citation conventions.

- [Research findings](docs/findings.md) — concise results through Journal 85.
- [Journal 86 findings](docs/findings-86.md) — zinc collection, cargo separation and persistence; see the material corrections below before using the traversal comparison.
- [Journal 87 findings](docs/findings-87.md) — actual mineral-sale proceeds, bank persistence, engineering and unsuccessful contact controls, and corrections to Journal 86.
- [Journal 88 findings](docs/findings-88.md) — personnel creation, assignment and training cost; a new surface encounter and successful targeted scan.
- [Journal 89 findings](docs/findings-89.md) — extended medical observations, a distinct alien contact with matched reply comparisons, and measured equipment/fuel costs.
- [Journal 90 findings](docs/findings-90.md) — paired energy observations with shield-state crossover, a short course with weapons armed/unarmed, and local system survey and engineering control.
- [Journal 91 findings](docs/findings-91.md) — damage and successful withdrawal, component repair and persistence, storm-associated surface injury, and a directed survey with no confirmed orbit.
- [Journal 92 findings](docs/findings-92.md) — successful tungsten transfer, cargo-pod transactions to zero pods, colony referral rejection and persisted account fine.
- [Journal 93 findings](docs/findings-93.md) — local candidate screening, zero-pod capacity and purchase boundary, persistent evaluation, and failed navigation trial.
- [Journal 94 findings](docs/findings-94.md) — whole-item artifact exchange, actual titanium sale, persistent player log, and bounded surface and route trials.
- [Journal 95 findings](docs/findings-95.md) — new matched-source hostile contact trial, recovered-message playback and removal, resupply and navigation training.
- [Journal 96 findings](docs/findings-96.md) — science training near saturation, verified fuel sale and repurchase, and a bounded return-route attempt.
- [Journal 97 findings](docs/findings-97.md) — matched equatorial and polar vehicle routes; funded science-maximum refusal with navigation-training positive control.
- [Methods and data dictionary](docs/methods.md) — collection procedure, interpretation, reproducibility and known limitations.
- [Incremental data partitions](docs/incremental-data.md) — how numbered CSV partitions extend historical tables without rewriting them.
- [Archive inventory](data/archives.csv) plus [Journal 86](data/archives_86.csv), [Journal 87](data/archives_87.csv), [Journal 88](data/archives_88.csv), [Journal 89](data/archives_89.csv), [Journal 90](data/archives_90.csv), [Journal 91](data/archives_91.csv), [Journal 92](data/archives_92.csv), [Journal 93](data/archives_93.csv), [Journal 94](data/archives_94.csv), [Journal 95](data/archives_95.csv), [Journal 96](data/archives_96.csv) and [Journal 97](data/archives_97.csv) — all 96 numbered journal ZIPs found (02–97), checksums, capture counts and dates.
- [Run inventory](data/runs.csv) plus [Journal 86](data/runs_86.csv), [Journal 87](data/runs_87.csv), [Journal 88](data/runs_88.csv), [Journal 89](data/runs_89.csv), [Journal 90](data/runs_90.csv), [Journal 91](data/runs_91.csv), [Journal 92](data/runs_92.csv), [Journal 93](data/runs_93.csv), [Journal 94](data/runs_94.csv), [Journal 95](data/runs_95.csv), [Journal 96](data/runs_96.csv) and [Journal 97](data/runs_97.csv) — 586 logged runs and their UTC timing and integrity metrics.
- [Quantitative observations](data/measurements.csv) plus [Journal 86](data/measurements_86.csv), [Journal 87](data/measurements_87.csv), [Journal 88](data/measurements_88.csv), [Journal 89](data/measurements_89.csv), [Journal 90](data/measurements_90.csv), [Journal 91](data/measurements_91.csv), [Journal 92](data/measurements_92.csv), [Journal 93](data/measurements_93.csv), [Journal 94](data/measurements_94.csv), [Journal 95](data/measurements_95.csv), [Journal 96](data/measurements_96.csv) and [Journal 97](data/measurements_97.csv) — 684 historical curated measurement rows, including superseded readings; [13 explicit correction records](data/corrections_87.csv) must be applied when interpreting affected readings.
- Capture index in [data/](data/): 56,065 screenshot digest records, including UTC time, input-attempt count and image dimensions.
- Validation exceptions in [data/validation_exceptions.csv](data/validation_exceptions.csv), [Journal 86](data/validation_exceptions_86.csv), [Journal 87](data/validation_exceptions_87.csv), [Journal 88](data/validation_exceptions_88.csv), [Journal 89](data/validation_exceptions_89.csv), [Journal 90](data/validation_exceptions_90.csv), [Journal 91](data/validation_exceptions_91.csv), [Journal 92](data/validation_exceptions_92.csv), [Journal 93](data/validation_exceptions_93.csv), [Journal 94](data/validation_exceptions_94.csv), [Journal 95](data/validation_exceptions_95.csv), [Journal 96](data/validation_exceptions_96.csv) and [Journal 97](data/validation_exceptions_97.csv) — 16 retained filename-reuse records whose recorded digests do not match the later files at those names. Journal 89 adds three mismatches and one explicitly excluded exact duplicate (passive event). Journals 90–97 add no exceptions. Earlier records preserved.

**Material correction:** Journal 87 rechecked the original Journal 86 captures and found a zinc unit value of 140 rather than 40, a starting vehicle efficiency of 17% rather than 67%, and a control route with displayed energy 100% → 95% → 90% rather than unchanged energy; the earlier route contrast is withdrawn. Distances, directions and one longitude also required correction. The original data and findings remain available with explicit amendments in [Journal 87](docs/findings-87.md) and [corrections_87.csv](data/corrections_87.csv).

## Scope and provenance

Snapshot through Journal 97, 19 December 2026 Michigan time (capture timestamps use UTC). This is a public derivative dataset and a research index; the private original journal ZIPs remain preserved independently. The integrity audit checked each archived ZIP's CRC and independently computed every referenced image's SHA-256. Matching bytes establish preservation of the evidence, not the correctness of every interpretation. Validation exceptions and interpretation corrections remain published rather than silently discarded.

No game executable, ROM, proprietary game files, saved-game binaries, original art, source-code disassembly, dialogue transcript, copy-protection material, raw screenshots, or private file links are distributed here. The game itself is not included. Original expressive content belongs to its respective rights holders. All original observations are descriptive research; mechanics are not a license to copy an existing game. No affiliation or endorsement by the original developer or publisher is implied.

## Reading results

Multiple runs can start from the same saved state. Branches are alternative outcomes, not successive events in one history. Host-clock seconds are specific to the emulator and capture procedure. A recorded key attempt is not proof of accepted input; repeated frames are legitimate observations. In-game dates and coordinates are reported only as observed, not as a comprehensive universe map.

The combined snapshot contains 96 archives, 586 runs, 56,065 capture rows, 56,049 digest matches, 16 retained mismatches, no missing referenced captures, 86,899 attempted inputs, 684 curated measurement rows, and 13 separate correction records. Journal 89 contains 803 raw events but 802 canonical capture rows after excluding one identical frame/digest repeat; all input-attempt counts are preserved. Measurement rows count original records, not independently verified unique truths. Future research should append new numbered observations and keep older evidence and corrections distinguishable. Please report discrepancies by journal number and source frame.

