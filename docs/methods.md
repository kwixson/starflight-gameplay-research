# Methods and limitations

## Collection

The private experiments use DOSBox, typically EGA and 12,000 cycles. Each control starts with a known paired, unmodified save in a disposable working copy of the same game installation. The emulator pauses between captured input batches. Keys recorded in the private logs are attempts, and apparent accepted actions are checked against the next visible state. The operator can take passive samples, restore an independently saved game, or compare branches. Some early starts or branches failed, and the original notes distinguish those from valid experimental outcomes.

Observational study is not a statement of the game's source implementation. When independent fresh reloads match visible state, that verifies checkpoint persistence in the tested conditions. It does not prove the state is complete or that an outcome is universal. Host elapsed time includes pauses and capture overhead; the game clock is a distinct measurement and may stop in certain modal menus.

## Data dictionary

All CSVs are UTF-8; decimal values use a dot; times are ISO 8601 UTC. *Journal* is the stable numbered archive identifier (02–85). No Journal 01 ZIP was present in the saved-file inventory. The inventory was checked immediately before creating Journal 85 and again after durable storage.

### archives.csv

- archive_filename, research_title: private archive basename and original research-log title, not a game asset.
- archive_bytes, archive_sha256: byte size and digest of original private ZIP. The public repository does not include these ZIPs.
- zip_crc: ZIP test result.
- run_logs: count of top-level or nested events.jsonl logs.
- capture_records, hash_match, hash_mismatch, file_missing: total parseable capture lines and digest recheck counts.
- key_attempts: total number of recorded key events across capture rows.
- first_utc, last_utc: time span of capture records.

### runs.csv

Run_id is generated as Jnn-Rnnn, sorted on source relative path within each archive. Source_folder refers to a folder inside the corresponding original private ZIP; root denotes the top-level log. Times and counts are per run log. Passive_captures have zero attempted input events. UTC_nondecreasing refers to capture timestamps within that log, not a proof of simulation time advancing.

### captures_NN-NN.csv

One row per parseable JSONL line. Line is the 1-based position in the original run event file. Frame_name is the PNG name recorded there. Capture_utc is its recorded timestamp. Key_attempt_count is a count, not the raw input sequence. Width_px and height_px reflect recorded dimensions. Recorded_png_sha256 is the previously logged SHA-256, and recheck_status is match, hash_mismatch or not_found based on independently reading the corresponding PNG in the private ZIP. The images and literal input codes are deliberately not published.

Reference images, duplicate captures, aborted raw archives nested within an archive, original private checkpoint binaries and auxiliary files are not counted as capture records unless they have their own directly indexed events log. The original evidence remains private. A digest is an integrity reference, not a substitute for visual evidence.

### measurements.csv

Curated measurements extracted from original research notes; context, units, journal numbers, source frames and caveats supplied for interpretation. Value fields are numeric when applicable. One row is one observed quantity; no statistical confidence interval implied by a single sample. This is a selective summary, not exhaustive extraction of every textual or visual datum.

## Verification at snapshot

- 84 archive ZIPs passed CRC checks.
- 520 JSONL logs parsed.
- 49,758 capture records were indexed: 49,751 referenced PNG files matched their recorded SHA-256, seven older records had hash mismatches caused by later filename reuse, and none were missing.
- 77,189 recorded key attempts across those rows.
- All per-run timestamps were nondecreasing.
- No assertion that all images are unique; multiple passive observations often share the same digest.

The archive inventory and digest index were derived by reading the saved journals; the curated measurements derive from journal descriptions rather than a separate replay of every earlier run. A mismatch remains in the public exception table and does not become a match merely because a later event with the same filename validates. Findings that need isolation or repeat experiments remain explicitly qualified.

