# Starflight gameplay research

Independent observational research on the original DOS edition of *Starflight*, using color EGA display and DOSBox. It studies the relationships between player actions, game state, and observed outcomes — not a replacement for the original game.

## Contents

- [Research findings](docs/findings.md) — concise results organized by topic, with journal and frame references.
- [Methods and data dictionary](docs/methods.md) — collection procedure, interpretation, reproducibility and known limitations.
- [Archive inventory](data/archives.csv) — all 82 numbered journal ZIPs found (02–83), their authored research titles, checksums, capture counts and dates.
- [Run inventory](data/runs.csv) — 514 logged runs and their UTC timing and integrity metrics.
- [Quantitative observations](data/measurements.csv) — manually curated measured outcomes, units, contexts and qualifications.
- Capture index in [data/](data/): nine CSVs, 49,179 screenshot digest records, including UTC time, input-attempt count and image dimensions.
- [Validation exceptions](data/validation_exceptions.csv) — any missing or nonmatching recorded capture digest (none in this edition).

## Scope and provenance

Snapshot through Journal 83, 18 December 2026 Michigan time (capture timestamps use UTC). This is a public derivative dataset and a research index; the private original journal ZIPs remain preserved independently. The integrity audit checked each archived ZIP's CRC and independently computed every referenced image's SHA-256. Matching bytes establish preservation of the evidence, not the correctness of every interpretation.

No game executable, ROM, proprietary game files, saved-game binaries, original art, source-code disassembly, dialogue transcript, copy-protection material, raw screenshots, or private file links are distributed here. The game itself is not included. Original expressive content belongs to its respective rights holders. All original observations are descriptive research; mechanics are not a license to copy an existing game. No affiliation or endorsement by the original developer or publisher is implied.

## Reading results

Multiple runs can start from the same saved state. Branches are alternative outcomes, not successive events in one history. Host-clock seconds are specific to the emulator and capture procedure. A recorded key attempt is not proof of accepted input; repeated frames are legitimate observations. In-game dates and coordinates are reported only as observed, not as a comprehensive universe map.

Future research should append new numbered observations and keep older evidence and corrections distinguishable. Please report discrepancies by journal number and source frame.
