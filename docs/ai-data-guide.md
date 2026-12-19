# AI data access and interpretation

This guide is intended for read-only analysis by AI assistants, agents, and conventional data-processing tools. It describes an observational dataset, not the game's implementation. The [manifest](../data/manifest.json) is a versioned JSON description of the actual CSV schemas, discovery rules, and interpretation policy.

## 1. Retrieve a consistent snapshot

1. Resolve the current default branch of `kwixson/starflight-gameplay-research` and its commit SHA. For public read-only use, use the GitHub repository browser, GitHub connector, REST API, or clone. No private journal access is assumed.
2. List the tree at that commit. For example, the GitHub REST endpoints are `GET /repos/kwixson/starflight-gameplay-research` and `GET /repos/kwixson/starflight-gameplay-research/git/trees/{tree_sha}?recursive=1`. Resolve the tree from the commit first; if recursion is truncated, enumerate `data/` completely instead.
3. Read `data/manifest.json` and the paths matching its table-specific regular expressions. Read each file once at the same commit. Raw files are available at `https://raw.githubusercontent.com/kwixson/starflight-gameplay-research/{commit_sha}/{path}`. Prefer raw CSV to HTML previews (large files may be truncated in browser displays).
4. Parse using a real CSV reader, UTF-8, comma delimiter, quoted-field support, and header-based field names. Match columns by name across partitions. Preserve original strings, filenames, hashes, identifiers and source references; convert numeric/count fields explicitly and times to UTC. Empty or absent data is unknown, not zero.
5. Consult `README.md`, `docs/findings.md`, numbered findings, `docs/methods.md`, `docs/incremental-data.md`, and the changelog at the same commit. The methods file includes an older snapshot, not necessarily the current total. A dedicated manifest schema is not a claim that the publisher has released the underlying game assets.

The `archives` rows determine the actual coverage; calculate the greatest observed journal number and gaps. The filename `captures_84-93.csv` historically holds only journals 84 and 85; its suffix is not coverage evidence. Newer journals append individually numbered files. Do not count the number of CSV files, or expand a filename range into assumed journal records.

## 2. Load and relate the tables

| Table | Identity and role |
|---|---|
| archives | One row per journal; private ZIP inventory and aggregate counts, not a download list. |
| runs | One row per (journal, run_id). Links the archive to a private run log. |
| captures | One canonical row per (journal, run_id, frame_name, recorded_png_sha256). The line number is original JSONL provenance, not necessarily the frame number. |
| measurements | Curated observation; preserve the source CSV and row number. The metric plus journal alone is not a unique observation. |
| validation_exceptions | Audit records, keyed by journal, run, original event line and status. A header-only file legitimately contains none. |
| corrections | Explicit corrections indexed by target journal/run/frame/metric and source digest. Keep original and corrected values distinguishable. |

Join runs to archives on journal, captures to runs on journal and run_id, and validation exceptions to capture events on journal, run_id and line. Corrections can be correlated with captures by target journal, target_run_id, frame number (resolve the actual PNG basename; preserve its spelling) and recorded digest. A frame name can have multiple recorded digests due to filename reuse. The digest distinguishes evidence identities. A correct source may exist in a different corroborating frame; read the correction reason and report uncertainty rather than guessing.

Measurement source_reference is free text; recent lines often include `Jnn-Rnnn frame n`, multiple frames or ranges, but older observations may refer to a named branch or only a range of frames. Resolve against the appropriate journal findings and run inventory. Do not invent a run ID or join a bare numeric frame globally. Measurements have no universally enforced primary key. Track the partition path and its CSV data row or exact content; don't merge distinct observations just because they have the same metric and value.

## 3. Apply the correction overlay and validation rules

- Concatenate all correction partitions. Inspect every correction for the relevant journal/run/frame and metric, including contextual corrections not mapped to one measurement row.
- Prefer explicit corrected readings for interpretation. Preserve the superseded observation and source reference, rather than silently changing the original CSV. Do not sum correction rows into observation or run counts.
- Where a correction changes a supporting readout or conclusion rather than one numeric row, apply its narrative context. Do not assume a generic string-to-number or metric-name join is sufficient. If conflicting corrections cannot be resolved using the published findings, label the conflict.
- Retain hash mismatches as canonical historical events; do not turn them into matches because a later capture has the same filename. A recorded digest is the logged SHA-256, not necessarily the digest of the later file. The public data contain no PNG bytes.
- `duplicate_same_digest_excluded` denotes an event excluded from the canonical capture table. Do not subtract it again from already canonical counts. Journal 89 is a concrete example.
- Do not deduplicate by hash alone: repeated images can be legitimate passive observations from different times, frames or runs. If copies have the same canonical key, keep one count and report differing metadata if present. Keep distinct-digest filename reuse.

## 4. Interpret evidence accurately

- A visible display measurement is an observation at a particular state, and the underlying simulation may have more precision. A displayed estimate is not a measured elapsed duration. Arithmetic differences should cite both contributing readings and be marked derived.
- A trial that failed to acquire a target, establish contact, or collect material does not prove impossibility. Distinguish no confirmed result from observed absence in the tested conditions.
- Host-clock capture timestamps include pauses and emulator overhead. They are not game clock ticks. Key counts describe attempted inputs, not accepted commands, movement steps, or player actions.
- Separate branches may start from the same save and are not a continuous timeline. Do not infer causality, generalized rates, universal thresholds, or a game-wide formula from isolated comparisons. Check controls, sequence, state and qualifiers.
- The dataset is selective, not a comprehensive game specification. Numbers, units and categories are as reported: don't equate different energy displays or treat pixel coordinates as game-world distances. Missing rows do not imply a nonexistent mechanic.

## 5. Worked examples

**Corrected zinc value.** Journal 86 R002 frame 41 originally recorded a listed value of 40. Journal 87's correction table records a corrected reading of 140, with source digest and reason. Journal 87 R003 frames 242, 255 and 265 independently support a displayed unit value of 140 and combined realized credit of 1260 for 9.0 volume. Use 140 for those documented transactions, cite the correction and new sale together, and avoid claiming all markets always have this price.

**Component repair persistence.** Journal 91 R001 and R002 frame 11 show 50% hull efficiency from the same starting checkpoint. R001 selected a communications-component repair and the hull remained 50%; R002 selected the hull and frame 39 showed 53%. R006 frame 4 confirmed 53% and the ongoing repair on reload. The comparator was actively repairing a different component, and later contact and menu timing differ. This supports observed repair and persistence, not a universal repair rate.

**Integrity audit.** To calculate capture counts, discover all capture partitions and count unique canonical capture keys, grouping by journal and recheck_status. Reconcile per-journal counts and summed key_attempt_count with the run and archive inventories. Count measurement rows separately, with corrections separately; report discrepancies rather than silently fixing them. A checksum match confirms the private audit's byte agreement, not an interpretation's accuracy. You cannot independently rehash private screenshot or archive bytes using only the public dataset.

## 6. Citation format

Use the exact Git commit and public source file, plus journal, run and frame when available. For example:

> Journal 91, J91-R006 frame 4, `data/measurements_91.csv`, `hull_efficiency = 53 percent`. See `docs/findings-91.md` for qualification; commit 38dc9a3d867e8402bf1cd3f786f932eb293cc99f.

Link to the exact source: [measurement CSV at the example commit](https://github.com/kwixson/starflight-gameplay-research/blob/38dc9a3d867e8402bf1cd3f786f932eb293cc99f/data/measurements_91.csv). For a capture, include the recorded digest and validation status when relevant. For a correction cite both the original location and correction partition. Do not represent a private screenshot, archive, replay or source code as publicly available.

When returning a result, make clear whether it is directly reported, calculated from observations, a failed or negative trial, or a hypothesis. State uncertainty and incomplete coverage. If using only part of the repository, describe which journals were examined and do not claim to have analyzed the whole corpus.
