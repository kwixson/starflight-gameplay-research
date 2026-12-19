# Repository guide for automated research agents

This is a public observational research dataset, not the source code of Starflight.

## Read and interpret

- Start with [llms.txt](llms.txt) and [data/manifest.json](data/manifest.json). Follow the [AI guide](docs/ai-data-guide.md) for retrieval, joins, correction overlays, uncertainty, and citations.
- Enumerate current matching partitions instead of hard-coding a last journal or using filenames as coverage. Pin a commit for reproducible analysis and preserve leading zeros in textual identifiers and digest fields.
- Apply explicit corrections before drawing conclusions. Treat uncertain or failed trials as such; preserve original rows, qualifications and source identity.
- Never assume the original evidence is public. This repository exposes digest references and derived observations, not raw screenshots or journals.

## Maintain

- Preserve existing data, corrections, and unrelated edits. New journals belong in uniquely numbered, append-only partitions; update the README snapshot, incremental-data notes, findings and changelog as appropriate.
- Maintain the manifest's discovery rules and field definitions if table formats change. No change to the manifest is needed just to add a schema-compatible numbered partition.
- Reconcile counts and verify the data at the exact default-branch commit after authorized writes. Do not force-push or change permissions.
- Do not publish original game binaries or assets, screenshots, save files, copied dialogue, raw input or launch codes, private links/IDs, credentials, personal details, or private archives.
