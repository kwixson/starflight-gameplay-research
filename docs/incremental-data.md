# Incremental data partitions

Journals 86–91 are published as append-only CSV partitions rather than rewriting the larger historical tables. This makes the updates independently reviewable while preserving the earlier data tables byte-for-byte.

- `data/archives_86.csv` is compatible with `data/archives.csv` and adds one documented trailing field, `archive_crc32`, for the CRC-32 of the private archive file itself. `zip_crc` remains the ZIP member-integrity test result.
- `data/runs_86.csv` uses the same schema as `data/runs.csv`.
- `data/captures_86.csv` uses the same schema as the other capture-index partitions. It contains digests and counts, not images or literal input codes.
- `data/measurements_86.csv` uses the same schema as `data/measurements.csv`.
- `data/validation_exceptions_86.csv` uses the same schema as `data/validation_exceptions.csv`.
- Journal 87's equivalent `*_87.csv` partitions use the same respective schemas. The new validation-exception partition has a header only because all 475 capture digests match.
- `data/corrections_87.csv` records explicit amendments to earlier interpretations: correction journal, target journal/run/frame, metric, prior reading, corrected reading, independently rechecked source-image digest, and reason. A correction can address a contextual statement or corroborating frame even if it does not map one-to-one to an earlier measurement row. Original measurement rows are retained. Apply the corrected readings and qualifications when interpreting affected records; do not count corrections as new trials.

- Journal 88 adds the equivalent `*_88.csv` partitions: 1 archive, 4 runs, 453 capture records, 27 curated measurement records, and no new validation exceptions (header-only exception table).

- Journal 89 adds equivalent `*_89.csv` partitions: one archive, seven runs, 802 canonical capture records, 30 measurement records, three mismatched digests and one exact duplicate excluded. The raw events contain 803 rows. The duplicate has the same journal, run, frame and recorded digest as an earlier row and was passive; it is noted in the exceptions table as `duplicate_same_digest_excluded`. Three mismatches remain canonical because the recorded digests differ from later reused-filename records. The run totals and archive inventory are canonical counts, so the duplicate is not counted again.

- Journal 90 adds equivalent `*_90.csv` partitions: one archive, four runs, 475 canonical captures, 36 measurement rows, zero validation exceptions (header-only exception table). Rechecked unique filenames, dimensions, digests and timestamp order.

- Journal 91 adds equivalent `*_91.csv` partitions: one archive, seven runs, 453 matching captures, 60 measurement rows and zero validation exceptions (header-only exception table). Rechecked unique filenames, dimensions, digests and chronological order. Display-pixel measurements use the specified map region and do not identify a game-world object.

Consumers should concatenate each base table with its numbered incremental partitions, matching columns by name. Deduplicate captures on `(journal, run_id, frame_name, recorded_png_sha256)` (retain line for provenance, especially filename reuse), runs on `(journal, run_id)`, archives on `journal`, and corrections on `(correction_journal, target_journal, target_run_id, target_frame, metric, source_png_sha256)`. The combined snapshot through Journal 91 contains 90 archives, 549 runs, 52,756 capture rows, 52,740 digest matches, 16 retained mismatches, no missing referenced captures, 81,873 attempted inputs, 285 curated measurement rows, and 13 correction records. Historical row counts intentionally include superseded records. Full-size visual rereads and cross-check arithmetic should supplement checksum audits: intact evidence can still be misinterpreted.

