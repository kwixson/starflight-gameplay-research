# Incremental data partitions

Journal 86 is published as append-only CSV partitions rather than rewriting the larger historical tables. This makes the update independently reviewable while preserving the existing snapshot byte-for-byte.

- `data/archives_86.csv` is compatible with `data/archives.csv` and adds one documented trailing field, `archive_crc32`, for the CRC-32 of the private archive file itself. `zip_crc` remains the ZIP member-integrity test result.
- `data/runs_86.csv` uses the same schema as `data/runs.csv`.
- `data/captures_86.csv` uses the same schema as the other capture-index partitions. It contains digests and counts, not images or literal input codes.
- `data/measurements_86.csv` uses the same schema as `data/measurements.csv`.
- `data/validation_exceptions_86.csv` uses the same schema as `data/validation_exceptions.csv`.

Consumers should concatenate each base table with its numbered incremental partitions, matching columns by name. Deduplicate captures on `(journal, run_id, line, recorded_png_sha256)`, runs on `(journal, run_id)`, and archives on `journal`. The combined snapshot through Journal 86 contains 85 archives, 524 runs, 50,098 capture rows, 50,085 digest matches, 13 retained mismatches, no missing referenced captures, 77,429 attempted inputs, and 109 curated measurements.

