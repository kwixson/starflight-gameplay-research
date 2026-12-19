# Starflight gameplay research

Independent observational research on the original DOS edition of *Starflight*, using color EGA display and DOSBox. It studies the relationships between player actions, game state, and observed outcomes — not a replacement for the original game.

## Contents

- [Research findings](docs/findings.md) — concise results through Journal 85.
- [Journal 86 findings](docs/findings-86.md) — zinc collection, cargo separation, persistence, and terrain-vehicle energy comparison.
- [Methods and data dictionary](docs/methods.md) — collection procedure, interpretation, reproducibility and known limitations.
- [Incremental data partitions](docs/incremental-data.md) — how Journal 86 extends the historical tables without rewriting them.
- [Archive inventory](data/archives.csv) plus [Journal 86 archive row](data/archives_86.csv) — all 85 numbered journal ZIPs found (02–86), checksums, capture counts and dates.
- [Run inventory](data/runs.csv) plus [Journal 86 runs](data/runs_86.csv) — 524 logged runs and their UTC timing and integrity metrics.
- [Quantitative observations](data/measurements.csv) plus [Journal 86 measurements](data/measurements_86.csv) — 109 manually curated measured outcomes, units, contexts and qualifications.
- Capture index in [data/](data/): 50,098 screenshot digest records, including UTC time, input-attempt count and image dimensions.
- Validation exceptions in [data/validation_exceptions.csv](data/validation_exceptions.csv) and [data/validation_exceptions_86.csv](data/validation_exceptions_86.csv) — 13 retained filename-reuse records whose recorded digests do not match the later files at those names.

## Scope and provenance

Snapshot through Journal 86, 19 December 2026 Michigan time (capture timestamps use UTC). This is a public derivative dataset and a research index; the private original journal ZIPs remain preserved independently. The integrity audit checked each archived ZIP's CRC and independently computed every referenced image's SHA-256. Matching bytes establish preservation of the evidence, not the correctness of every interpretation. Validation exceptions remain published rather than silently discarded.

No game executable, ROM, proprietary game files, saved-game binaries, original art, source-code disassembly, dialogue transcript, copy-protection material, raw screenshots, or private file links are distributed here. The game itself is not included. Original expressive content belongs to its respective rights holders. All original observations are descriptive research; mechanics are not a license to copy an existing game. No affiliation or endorsement by the original developer or publisher is implied.

## Reading results

Multiple runs can start from the same saved state. Branches are alternative outcomes, not successive events in one history. Host-clock seconds are specific to the emulator and capture procedure. A recorded key attempt is not proof of accepted input; repeated frames are legitimate observations. In-game dates and coordinates are reported only as observed, not as a comprehensive universe map.

The combined snapshot contains 85 archives, 524 runs, 50,098 capture rows, 50,085 digest matches, 13 retained mismatches, no missing referenced captures, 77,429 attempted inputs, and 109 curated measurements. Future research should append new numbered observations and keep older evidence and corrections distinguishable. Please report discrepancies by journal number and source frame.

