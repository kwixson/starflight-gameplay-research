# Incremental data partitions

Journals 86 and 87 are published as append-only CSV partitions rather than rewriting the larger historical tables. This makes the updates independently reviewable while preserving the earlier data tables byte-for-byte.

- `data/archives_86.csv` is compatible with `data/archives.csv` and adds one documented trailing field, `archive_crc32`, for the CRC-32 of the private archive file itself. `zip_crc` remains the ZIP member-integrity test result.
- `data/runs_86.csv` uses the same schema as `data/runs.csv`.
- `data/captures_86.csv` uses the same schema as the other capture-index partitions. It contains digests and counts, not images or literal input codes.
- `data/measurements_86.csv` uses the same schema as `data/measurements.csv`.
- `data/validation_exceptions_86.csv` uses the same schema as `data/validation_exceptions.csv`.
- Journal 87's equivalent `*_87.csv` partitions use the same respective schemas. The new validation-exception partition has a header only because all 475 capture digests match.
- `data/corrections_87.csv` records explicit amendments to earlier interpretations: correction journal, target journal/run/frame, metric, prior reading, corrected reading, independently rechecked source-image digest, and reason. A correction can address a contextual statement or corroborating frame even if it does not map one-to-one to an earlier measurement row. Original measurement rows are retained. Apply the corrected readings and qualifications when interpreting affected records; do not count corrections as new trials.

Consumers should concatenate each base table with its numbered incremental partitions, matching columns by name. Deduplicate captures on `(journal, run_id, frame_name, recorded_png_sha256)` (retain line for provenance, especially filename reuse), runs on `(journal, run_id)`, archives on `journal`, and corrections on `(correction_journal, target_journal, target_run_id, target_frame, metric, source_png_sha256)`. The combined snapshot through Journal 87 contains 86 archives, 527 runs, 50,573 capture rows, 50,560 digest matches, 13 retained mismatches, no missing referenced captures, 78,401 attempted inputs, 132 curated measurement rows, and 13 correction records. Historical row counts intentionally include superseded records. Full-size visual rereads and cross-check arithmetic should supplement checksum audits: intact evidence can still be misinterpreted.

