# Incremental data partitions

Journals 86–315 are published as append-only CSV partitions rather than rewriting the larger historical tables. This makes the updates independently reviewable while preserving the earlier data tables byte-for-byte.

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

- Journal 92 adds equivalent `*_92.csv` partitions: one archive, seven runs, 731 matching captures, 73 measurement rows and zero new exceptions (header-only exception table). Independent reloads verified three saved states. No schema change; use the [machine-readable manifest](../data/manifest.json) for discovery.

- Journal 93 adds equivalent `*_93.csv` partitions: one archive, six runs, 778 matching timestamped captures, 60 curated measurements and zero new validation exceptions (header-only exception table). Two normal save/reload checkpoints verified. The historical filename `captures_84-93.csv` is not a coverage declaration; discover the actual journal values.

- Journal 94 adds equivalent `*_94.csv` partitions: one archive, eight runs, 537 matching timestamped captures, 64 curated measurements and no new validation exceptions (header-only exception table). Three independently reloaded normal saved states.

- Journal 95 adds equivalent `*_95.csv` partitions: one archive, six runs, 373 matching completed capture records, 58 curated measurements and no new digest exceptions (header-only exception table). One normal save/reload verified. R004 final uncompleted capture attempts may not be recorded; see the findings for the procedural limitation.

- Journal 96 adds equivalent `*_96.csv` partitions: one archive, five runs, 358 matching captures, 55 curated measurements and no new exceptions (header-only exception table). One independently verified normal save; no schema or discovery change.

- Journal 97 adds equivalent `*_97.csv` partitions: one archive, five runs, 532 matching captures, 89 curated measurements and no new exceptions (header-only exception table). Two independently verified normal saves. Numeric and categorical measurements use the existing open vocabulary; no schema change.

- Journal 98 adds equivalent `*_98.csv` partitions: one archive, six runs, 602 matching captures, 112 curated measurements and no new validation exceptions (header-only table). Two independently verified normal saves. Existing schemas and dynamic discovery rules unchanged.

- Journal 99 adds equivalent `*_99.csv` partitions: one archive, six runs, 674 matching captures, 78 curated measurements and no new exceptions (header-only table). Two independently verified normal saves. Existing schemas and dynamic discovery rules unchanged.

- Journal 100 adds equivalent `*_100.csv` partitions: one archive, nine runs, 709 matching captures, 102 curated measurements and no new exceptions (header-only table). Four independently verified normal saves. The existing numeric partition discovery supports three-digit journal numbers; no schema change.

- Journal 101 adds equivalent `*_101.csv` partitions: one archive, six runs, 891 matching captures, 82 curated measurements and no new exceptions (header-only table). Two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 102 adds equivalent `*_102.csv` partitions: one archive, seven runs, 606 matching captures, 192 curated measurement rows and no new exceptions (header-only table). Three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 103 adds equivalent `*_103.csv` partitions: one archive, six runs, 606 matching captures, 125 curated measurement rows and no new exceptions (header-only table). Two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 104 adds equivalent `*_104.csv` partitions: one archive, seven runs, 475 matching captures, 116 curated measurement rows and no new exceptions (header-only table). Three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 105 adds equivalent `*_105.csv` partitions: one archive, eight runs, 720 matching captures, 164 curated measurement rows and no new exceptions (header-only table). Four independently verified normal saves. Existing schema and dynamic discovery unchanged.

- Journal 106 adds equivalent `*_106.csv` partitions: one archive, eight runs, 668 matching captures, 151 curated measurement rows and no new exceptions (header-only table). Four independently verified normal saves. Existing schema and dynamic discovery unchanged.

- Journal 107 adds equivalent `*_107.csv` partitions: one archive, ten runs, 669 matching captures, 155 curated measurement rows and no new exceptions (header-only table). Five independently verified normal saves. Existing schema and dynamic discovery unchanged.

- Journal 108 adds equivalent `*_108.csv` partitions: one archive, eight runs, 454 matching captures, 158 curated measurement rows and no new exceptions (header-only table). Three independently verified normal saves. One unintended combat branch explicitly qualified; existing schemas and dynamic discovery unchanged.

- Journal 109 adds equivalent `*_109.csv` partitions: one archive, eight runs, 529 matching captures, 135 curated measurement rows and no new exceptions (header-only table). Four independently verified normal saves. Accidental affirmative response explicitly qualified; existing schemas and dynamic discovery unchanged.

- Journal 110 adds equivalent `*_110.csv` partitions: one archive, nine runs, 555 matching captures, 186 curated measurement rows and no new exceptions (header-only table). Four independently verified normal saves. Adverse contact explicitly qualified; existing schemas and dynamic discovery unchanged.

- Journal 111 adds equivalent `*_111.csv` partitions: one archive, six runs, 388 matching captures, 108 curated measurement rows and no new exceptions (header-only table). Two independently verified normal saves. Unintended affirmative response explicitly qualified; existing schema and dynamic discovery unchanged.

- Journal 112 adds equivalent `*_112.csv` partitions: one archive, eight runs, 475 matching captures, 108 curated measurement rows and no new exceptions (header-only table). Three independently verified normal saves. Hazard-aborted and unsuccessful trials explicitly qualified. Existing schemas and dynamic discovery unchanged.

- Journal 113 adds equivalent `*_113.csv` partitions: one archive, eight runs, 634 matching captures, 134 curated measurement rows and no new exceptions (header-only table). Four independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 114 adds equivalent `*_114.csv` partitions: one archive, seven runs, 519 matching captures, 65 curated measurements and no new exceptions (header-only table). Three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 115 adds equivalent `*_115.csv` partitions: one archive, 6 runs, 452 matching captures, 87 curated measurements and no new exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 116 adds equivalent `*_116.csv` partitions: one archive, 5 runs, 315 matching captures, 66 curated measurements and no new exceptions (header-only table). 1 independently verified normal save. Existing schemas and dynamic discovery unchanged.

- Journal 117 adds equivalent `*_117.csv` partitions: one archive, 6 runs, 479 matching captures, 95 curated measurements and no new exceptions (header-only table). 2 independently verified normal save. Existing schemas and dynamic discovery unchanged.

- Journal 118 adds equivalent `*_118.csv` partitions: one archive, 7 runs, 283 matching captures, 68 curated measurements and no new exceptions (header-only table). 2 independently verified normal save. Existing schemas and dynamic discovery unchanged.

- Journal 119 adds equivalent `*_119.csv` partitions: one archive, 8 runs, 502 matching captures, 97 curated measurements and no new exceptions (header-only table). 4 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 120 adds equivalent `*_120.csv` partitions: one archive, 7 runs, 544 matching captures, 117 curated measurements and no new exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 121 adds equivalent `*_121.csv` partitions: one archive, 8 runs, 614 matching captures, 102 curated measurements and no new exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 122 adds equivalent `*_122.csv` partitions: one archive, 6 runs, 502 matching captures, 66 curated measurements and no new exceptions (header-only table). 2 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 123 adds equivalent `*_123.csv` partitions: one archive, 8 runs, 659 matching captures, 158 curated measurements and no new exceptions (header-only table). 4 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 124 adds equivalent `*_124.csv` partitions: one archive, 8 runs, 472 matching captures, 136 curated measurements and no new exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 125 adds equivalent `*_125.csv` partitions: one archive, 8 runs, 633 matching captures, 115 curated measurements and no new exceptions (header-only table). 4 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 126 adds equivalent `*_126.csv` partitions: one archive, 8 runs, 451 matching captures, 91 curated measurements and no new exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 127 adds equivalent `*_127.csv` partitions: one archive, 7 runs, 461 matching captures, 69 curated measurements and no new exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 128 adds equivalent `*_128.csv` partitions: one archive, 7 runs, 752 matching captures, 104 curated measurements and no new exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 129 adds equivalent `*_129.csv` partitions: one archive, 7 runs, 441 matching captures, 106 curated measurements and no new exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 130 adds equivalent `*_130.csv` partitions: one archive, 6 runs, 533 matching captures, 105 curated measurements and no new exceptions (header-only table). 2 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 131 adds equivalent `*_131.csv` partitions: one archive, 8 runs, 585 matching captures, 94 curated measurements and no new digest exceptions (header-only table). 3 independently verified normal saves; one premature checkpoint attempt failed and was excluded. Existing schemas and dynamic discovery unchanged.

- Journal 132 adds equivalent `*_132.csv` partitions: one archive, 7 runs, 523 matching captures, 104 curated measurements and no new digest exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 133 adds equivalent `*_133.csv` partitions: one archive, 7 runs, 229 matching captures, 107 curated measurements and no new digest exceptions (header-only table). 3 independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 134 adds equivalent `*_134.csv` partitions: one archive, 5 runs, 255 matching captures, 60 curated measurements, no new digest exceptions (header-only table), and one independently verified normal save. Existing schemas and dynamic discovery unchanged.

- Journal 135 adds equivalent `*_135.csv` partitions: one archive, 8 runs, 335 matching captures, 102 curated measurements, no new digest exceptions (header-only table), and four independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 136 adds equivalent `*_136.csv` partitions: one archive, 7 runs, 364 matching captures, 161 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 137 adds equivalent `*_137.csv` partitions: one archive, 7 runs, 281 matching captures, 159 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 138 adds equivalent `*_138.csv` partitions: one archive, 8 runs, 286 matching captures, 168 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 139 adds equivalent `*_139.csv` partitions: one archive, 5 runs, 441 matching captures, 129 curated measurements, no new digest exceptions (header-only table), and one independently verified normal save. Existing schemas and dynamic discovery unchanged.

- Journal 140 adds equivalent `*_140.csv` partitions: one archive, 7 runs, 513 matching captures, 86 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 141 adds equivalent `*_141.csv` partitions: one archive, 7 runs, 380 matching captures, 135 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 142 adds equivalent `*_142.csv` partitions: one archive, 6 runs, 425 matching captures, 58 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 143 adds equivalent `*_143.csv` partitions: one archive, 7 runs, 637 matching captures, 109 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 144 adds equivalent `*_144.csv` partitions: one archive, 6 runs, 345 matching captures, 135 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 145 adds equivalent `*_145.csv` partitions: one archive, 4 runs, 253 matching captures, 106 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 146 adds equivalent `*_146.csv` partitions: one archive, 6 runs, 373 matching captures, 173 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 147 adds equivalent `*_147.csv` partitions: one archive, 6 runs, 384 matching captures, 147 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 148 adds equivalent `*_148.csv` partitions: one archive, 6 runs, 223 matching captures, 131 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 149 adds equivalent `*_149.csv` partitions: one archive, 8 runs, 400 matching captures, 210 curated measurements, no new digest exceptions (header-only table), and four independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 150 adds equivalent `*_150.csv` partitions: one archive, 8 runs, 476 matching captures, 163 curated measurements, no new digest exceptions (header-only table), and three independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 151 adds equivalent `*_151.csv` partitions: one archive, 6 runs, 602 matching captures, 237 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 152 adds equivalent `*_152.csv` partitions: one archive, 4 runs, 197 matching captures, 128 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 153 adds equivalent `*_153.csv` partitions: one archive, 4 runs, 206 matching captures, 66 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 154 adds equivalent `*_154.csv` partitions: one archive, 4 runs, 336 matching captures, 99 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 155 adds equivalent `*_155.csv` partitions: one archive, 4 runs, 326 matching captures, 129 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 156 adds equivalent `*_156.csv` partitions: one archive, 4 runs, 340 matching captures, 84 curated measurements, no new digest exceptions (header-only table), and two independently verified normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 157 adds equivalent `*_157.csv` partitions: one archive, 4 runs, 253 matching captures, 92 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves (one adverse encounter advanced during boot). Existing schemas and dynamic discovery unchanged.

- Journal 158 adds equivalent `*_158.csv` partitions: one archive, 4 runs, 278 matching captures, 138 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 159 adds equivalent `*_159.csv` partitions: one archive, 6 runs, 319 matching captures, 71 curated measurements, no new digest exceptions (header-only table), and three reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 160 adds equivalent `*_160.csv` partitions: one archive, 4 runs, 447 matching captures, 90 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 161 adds equivalent `*_161.csv` partitions: one archive, 4 runs, 245 matching captures, 49 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 162 adds equivalent `*_162.csv` partitions: one archive, 4 runs, 467 matching captures, 84 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 163 adds equivalent `*_163.csv` partitions: one archive, 4 runs, 253 matching captures, 82 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 164 adds equivalent `*_164.csv` partitions: one archive, 4 runs, 339 matching captures, 128 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 165 adds equivalent `*_165.csv` partitions: one archive, 4 runs, 264 matching captures, 56 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 166 adds equivalent `*_166.csv` partitions: one archive, 4 runs, 368 matching captures, 50 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 167 adds equivalent `*_167.csv` partitions: one archive, 6 runs, 701 matching captures, 92 curated measurements, no new digest exceptions (header-only table), and three reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 168 adds equivalent `*_168.csv` partitions: one archive, 5 runs, 472 matching captures, 102 curated measurements, no new digest exceptions (header-only table), and two reopened normal saves. Existing schemas and dynamic discovery unchanged.

- Journal 169 adds equivalent `*_169.csv` partitions: one archive, 6 runs, 648 matching captures, 142 curated observations, no new digest exceptions (header-only table), and two reopened normal saves. The aborted terrain trial is not a matched comparison. The historical J12 sale-list interpretation is clarified in the findings.

- Journal 170 adds equivalent `*_170.csv` partitions: one archive, 6 runs, 990 matching captures, 133 curated observations, no new digest exceptions (header-only table), and three independently reopened normal saves. The matched purchase attempts include one partially filled request; the contact trial is not a universal causal result.

- Journal 171 adds equivalent `*_171.csv` partitions: one archive, 7 runs, 933 canonical matching captures, 169 curated observations, and three independently reopened normal saves. One scratch capture overlap caused 70 raw records to be excluded (25 hash mismatch excluded, 45 other ambiguous overlap excluded); each original line 107–176 is in the validation table under J171-R003. Only its first 106 digest-matched consecutive frames are canonical. The mismatch and attempted-input totals below refer to canonical rows only; excluded records are preserved separately in private evidence, not counted again.

- Journal 172 adds equivalent `*_172.csv` partitions: one archive, 4 runs, 487 matching captures, 114 curated observations, no new digest exceptions (header-only table), and one independently reopened normal save. Prior exclusions and corrections remain in place.

- Journal 173 adds equivalent `*_173.csv` partitions: one archive, 7 runs, 774 matching captures, 133 curated observations, no new digest exceptions (header-only table), and three independently reopened normal saves. No untreated medical comparator was established.

- Journal 174 adds equivalent `*_174.csv` partitions: one archive, 7 runs, 924 matching captures, 155 curated observations, no new digest exceptions (header-only table), and three independently reopened normal saves. A wounded crew member had no active-treatment indication after attempting to switch to a healthy second crew member; no elapsed-time efficacy test.

- Journal 175 adds equivalent `*_175.csv` partitions: one archive, 7 runs, 712 matching captures, 124 curated observations, no new digest exceptions (header-only table), and three independently reopened normal saves. Docked shield state persisted through reboot; no in-flight defensive efficacy or elapsed-time healing trial.

- Journal 176 adds equivalent `*_176.csv` partitions: one archive, 7 runs, 611 matching captures, 62 curated observations, no new digest exceptions. Android treatment initiated; no measured healing rate.

- Journal 177 adds equivalent `*_177.csv` partitions: one archive, 7 runs, 443 matching captures, 60 curated observations, no new digest exceptions. Three pairs independently reopened; weapon firing and stun efficacy unconfirmed.

- Journal 178 adds equivalent `*_178.csv` partitions: one archive, 8 runs, 841 matching captures, 64 curated observations, no new digest exceptions. Three pairs independently reopened; weapon firing and treatment causality unconfirmed; untreated comparison diverged.

- Journal 179 adds equivalent `*_179.csv` partitions: one archive, 9 runs, 897 matching captures, 93 curated observations, no new digest exceptions. Four pairs independently reopened; duplicate recommendation refused, mineral removal measured, local departure unverified.

- Journal 180 adds equivalent `*_180.csv` partitions: one archive, 8 runs, 724 matching captures, 123 curated observations, no new digest exceptions. Four pairs independently reopened; long-distance sector displacement, treatment persistence after role change and fractional exchange measured, no stellar entry verified.

- Journal 181 adds equivalent `*_181.csv` partitions: one archive, 8 runs, 894 matching captures, 128 curated observations, no new digest exceptions. Four pairs independently reopened; actual stellar entry and orbit, engineering training cap, care persistence, and same-site rover redeployment measured.

- Journal 182 adds equivalent `*_182.csv` partitions: one archive, 6 runs, 350 matching captures, 92 curated observations, no new digest exceptions. Two pairs independently reopened; actual engine sale and purchase, partial sensor repair, safe landing and bounded unsuccessful second orbit.

- Journal 183 adds equivalent `*_183.csv` partitions: one archive, 8 runs, 387 matching captures, 101 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; distinct stellar arrival, surface injury and treatment, depot testing.

- Journal 184 adds equivalent `*_184.csv` partitions: one archive, 7 runs, 481 matching captures, 74 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; bank ledger corroboration, medical skill training, targeted mineral recovery and bounded negative trials.

- Journal 185 adds equivalent `*_185.csv` partitions: one archive, 7 runs, 603 matching captures, 97 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; medical skill persistence, treatment follow-up, affordability boundary and bounded storm and docking trials.

- Journal 186 adds equivalent `*_186.csv` partitions: one archive, 8 runs, 924 matching captures, 83 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; normal docking, candidate training, polar survey and player log persistence.

- Journal 187 adds equivalent `*_187.csv` partitions: one archive, 9 runs, 839 matching captures, 72 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; chromium sale and bank reconciliation, doctor assignment and story-sector arrival.

- Journal 188 adds equivalent `*_188.csv` partitions: one archive, 7 runs, 695 matching captures, 77 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; combined defensive readiness, paired docked care and frozen planet survey.

- Journal 189 adds equivalent `*_189.csv` partitions: one archive, 10 runs, 712 matching captures, 122 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; Orbital care timing, silver recovery, selective resale, and stellar entry.

- Journal 190 adds equivalent `*_190.csv` partitions: one archive, 7 runs, 521 matching captures, 67 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; Care threshold, silver ascent, last-pod sale, and bounded navigation trial.

- Journal 191 adds equivalent `*_191.csv` partitions: one archive, 6 runs, 439 matching captures, 83 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; Southern navigation, distinct landing environments, and personnel deletion trial.

- Journal 192 adds equivalent `*_192.csv` partitions: one archive, 9 runs, 609 matching captures, 105 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; Targeted orbital entry, ascent fuel, maintenance job switch, and live statements.

- Journal 193 adds equivalent `*_193.csv` partitions: one archive, 8 runs, 897 matching captures, 103 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; Contrasting surface measurements, cargo-capacity intervention, contact survey and crew reassignment.

- Journal 194 adds equivalent `*_194.csv` partitions: one archive, 7 runs, 467 matching captures, 85 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; New surface, cargo transactions, navigation and personnel observations.

- Journal 195 adds equivalent `*_195.csv` partitions: one archive, 8 runs, 414 matching captures, 90 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; Landing, separate trade visits, bearing loss and dual-role assignment.

- Journal 196 adds equivalent `*_196.csv` partitions: one archive, 7 runs, 481 matching captures, 98 curated observations, no new digest exceptions. Independent reopens check normal-save outcomes; Mining survey, repeated separate sales, navigation and crew deletion test.

- Journal 197 adds equivalent `*_197.csv` partitions: one archive, 8 runs, 370 matching captures, 98 curated observations, no new digest exceptions. Four independently reopened checkpoints.

- Journal 198 adds equivalent `*_198.csv` partitions: one archive, 8 runs, 557 matching captures, 128 curated observations, no new digest exceptions. Four independently reopened checkpoints.

- Journal 199 adds equivalent `*_199.csv` partitions: one archive, 7 runs, 409 matching captures, 94 curated observations, no new digest exceptions. Two independently reopened checkpoints.

- Journal 200 adds equivalent `*_200.csv` partitions: one archive, 7 runs, 457 matching captures, 93 curated observations, no new digest exceptions. Three independently reopened checkpoints.

- Journal 201 adds equivalent `*_201.csv` partitions: one archive, 6 runs, 299 matching captures, 83 curated observations, no new digest exceptions. Two independently reopened checkpoints.

- Journal 202 adds equivalent `*_202.csv` partitions: one archive, 6 runs, 442 matching captures, 86 curated observations, no new digest exceptions. Two independently reopened checkpoints.

- Journal 203 adds equivalent `*_203.csv` partitions: one archive, 8 runs, 534 matching captures, 95 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 204 adds equivalent `*_204.csv` partitions: one archive, 7 runs, 744 matching captures, 41 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 205 adds equivalent `*_205.csv` partitions: one archive, 7 runs, 547 matching captures, 61 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 206 adds equivalent `*_206.csv` partitions: one archive, 9 runs, 829 matching captures, 117 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 207 adds equivalent `*_207.csv` partitions: one archive, 10 runs, 473 matching captures, 108 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 208 adds equivalent `*_208.csv` partitions: one archive, 8 runs, 736 matching captures, 125 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 209 adds equivalent `*_209.csv` partitions: one archive, 10 runs, 617 matching captures, 101 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 210 adds equivalent `*_210.csv` partitions: one archive, 7 runs, 410 matching captures, 105 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 211 adds equivalent `*_211.csv` partitions: one archive, 8 runs, 527 matching captures, 113 curated observations, no new digest exceptions. Independently reopened checkpoints.

- Journal 212 adds equivalent `*_212.csv` partitions: one archive, 8 runs, 524 matching captures, 101 curated observations, no new digest exceptions. Four independently reopened checkpoints.

- Journal 213 adds equivalent `*_213.csv` partitions: one archive, 8 runs, 484 matching captures, 134 curated observations, no new digest exceptions. Four independently reopened checkpoints.

- Journal 214 adds equivalent `*_214.csv` partitions: one archive, 6 runs, 391 matching captures, 102 curated observations, no new digest exceptions. Three independently reopened checkpoints.

- Journal 215 adds equivalent `*_215.csv` partitions: one archive, 6 runs, 261 matching captures, 73 curated observations, no new digest exceptions. Two independently reopened checkpoints and one separately retained failed setup.

- Journal 216 adds equivalent `*_216.csv` partitions: one archive, 5 runs, 498 matching captures, 98 curated observations, no new digest exceptions. Two independently reopened checkpoints.

- Journal 217 adds equivalent `*_217.csv` partitions: one archive, 7 runs, 788 matching captures, 125 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 218 adds equivalent `*_218.csv` partitions: one archive, 6 runs, 342 matching captures, 112 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 219 adds equivalent `*_219.csv` partitions: one archive, 7 runs, 394 matching captures, 114 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 220 adds equivalent `*_220.csv` partitions: one archive, 8 runs, 450 capture records (449 matching), 94 curated observations, one retained filename-reuse digest mismatch at R003 line 72 (later matching line 77); measurement frame references are filename numbers, not event-line numbers. Independent normal-save reopenings.

- Journal 221 adds equivalent `*_221.csv` partitions: one archive, 8 runs, 547 matching captures, 126 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 222 adds equivalent `*_222.csv` partitions: one archive, 8 runs, 466 matching captures, 131 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 223 adds equivalent `*_223.csv` partitions: one archive, 10 runs, 456 matching captures, 152 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 224 adds equivalent `*_224.csv` partitions: one archive, 8 runs, 567 matching captures, 158 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 225 adds equivalent `*_225.csv` partitions: one archive, 8 runs, 511 matching captures, 132 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 226 adds equivalent `*_226.csv` partitions: one archive, 8 runs, 527 matching captures, 72 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 227 adds equivalent `*_227.csv` partitions: one archive, 8 runs, 412 matching captures, 91 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 228 adds equivalent `*_228.csv` partitions: one archive, 10 runs, 581 matching captures, 121 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 229 adds equivalent `*_229.csv` partitions: one archive, 8 runs, 601 matching captures, 132 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 230 adds equivalent `*_230.csv` partitions: one archive, 9 runs, 609 matching captures, 104 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 231 adds equivalent `*_231.csv` partitions: one archive, 8 runs, 748 matching captures, 104 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 232 adds equivalent `*_232.csv` partitions: one archive, 8 runs, 740 matching captures, 114 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 233 adds equivalent `*_233.csv` partitions: one archive, 8 runs, 844 matching captures, 141 curated observations, no new digest exceptions. Independent normal-save reopenings.

- Journal 234 adds equivalent `*_234.csv` partitions: one archive, 7 runs, 594 matching captures, 139 curated observations, no new digest exceptions. Three independent normal-save reopenings.

- Journal 235 adds equivalent `*_235.csv` partitions: one archive, 7 runs, 849 matching captures, 127 curated observations, no new digest exceptions. Three independent normal-save reopenings.

- Journal 236 adds equivalent `*_236.csv` partitions: one archive, 8 runs, 622 matching captures, 106 curated observations, no new digest exceptions. Three independent normal-save reopenings.

- Journal 237 adds equivalent `*_237.csv` partitions: one archive, 7 runs, 614 matching captures, 95 curated observations, no new digest exceptions. Three independent normal-save reopenings.

- Journal 238 adds equivalent `*_238.csv` partitions: one archive, 9 runs, 704 capture records (701 matches, three explicit digest mismatches), 100 curated observations. Four independent normal-save reopenings and one failed capture attempt. The collision run R008 retained distinct recorded frame/digest keys; no gameplay measurement relies on its mismatched captures.

- Journal 239 adds equivalent `*_239.csv` partitions: one archive, 8 runs, 705 unique capture records (all match), 127 curated observations. Three independently reopened normal saves. No new capture validation exception; unsuccessful gameplay trials and unintended dialogue responses are explicitly qualified in findings and measurements.

- Journal 240 adds equivalent `*_240.csv` partitions: one archive, 8 runs, 791 unique capture records (all match), 128 curated observations. Four independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 241 adds equivalent `*_241.csv` partitions: one archive, 10 runs, 779 unique capture records (all match), 115 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 242 adds equivalent `*_242.csv` partitions: one archive, 9 runs, 944 unique capture records (all match), 125 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 243 adds equivalent `*_243.csv` partitions: one archive, 10 runs, 924 unique capture records (all match), 122 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 244 adds equivalent `*_244.csv` partitions: one archive, 10 runs, 882 unique capture records (all match), 107 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 245 adds equivalent `*_245.csv` partitions: one archive, 9 runs, 999 unique capture records (997 match, 2 retained filename-reuse mismatches), 126 curated observations. Independently reopened normal saves. The aborted bootstrap-collision run R009 has two digest mismatches, no measurements; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 246 adds equivalent `*_246.csv` partitions: one archive, 8 runs, 750 unique capture records (all match), 105 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 247 adds equivalent `*_247.csv` partitions: one archive, 7 runs, 549 unique capture records (all match), 64 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 248 adds equivalent `*_248.csv` partitions: one archive, 8 runs, 641 unique capture records (all match), 77 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 249 adds equivalent `*_249.csv` partitions: one archive, 9 runs, 705 unique capture records (all match), 107 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 250 adds equivalent `*_250.csv` partitions: one archive, 10 runs, 737 unique capture records (all match), 97 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 251 adds equivalent `*_251.csv` partitions: one archive, 9 runs, 748 unique capture records (all match), 79 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 252 adds equivalent `*_252.csv` partitions: one archive, 10 runs, 874 unique capture records (all match), 95 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 253 adds equivalent `*_253.csv` partitions: one archive, 9 runs, 914 unique capture records (all match), 105 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 254 adds equivalent `*_254.csv` partitions: one archive, 8 runs, 1300 unique capture records (all match), 91 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 255 adds equivalent `*_255.csv` partitions: one archive, 11 runs, 1055 unique capture records (all match), 101 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 256 adds equivalent `*_256.csv` partitions: one archive, 12 runs, 1246 unique capture records (all match), 108 curated observations. Independently reopened normal saves. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 257 adds equivalent `*_257.csv` partitions: one archive, 10 runs, 1133 unique capture records (all match), 130 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 258 adds equivalent `*_258.csv` partitions: one archive, 10 runs, 1108 unique capture records (all match), 100 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 259 adds equivalent `*_259.csv` partitions: one archive, 11 runs, 1111 unique capture records (all match), 150 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 260 adds equivalent `*_260.csv` partitions: one archive, 11 runs, 1026 unique capture records (all match), 161 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 261 adds equivalent `*_261.csv` partitions: one archive, 12 runs, 1035 unique capture records (all match), 117 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 262 adds equivalent `*_262.csv` partitions: one archive, 9 runs, 1129 unique capture records (all match), 131 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 263 adds equivalent `*_263.csv` partitions: one archive, 10 runs, 1124 unique capture records (all match), 144 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 264 adds equivalent `*_264.csv` partitions: one archive, 8 runs, 1133 unique capture records (all match), 139 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 265 adds equivalent `*_265.csv` partitions: one archive, 10 runs, 919 unique capture records (all match), 143 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 266 adds equivalent `*_266.csv` partitions: one archive, 10 runs, 1197 unique capture records (all match), 153 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 267 adds equivalent `*_267.csv` partitions: one archive, 10 runs, 1024 unique capture records (all match), 149 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 268 adds equivalent `*_268.csv` partitions: one archive, 9 runs, 1097 unique capture records (all match), 207 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 269 adds equivalent `*_269.csv` partitions: one archive, 9 runs, 915 unique capture records (all match), 156 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 270 adds equivalent `*_270.csv` partitions: one archive, 8 runs, 958 unique capture records (all match), 97 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 271 adds equivalent `*_271.csv` partitions: one archive, 10 runs, 1232 unique capture records (all match), 258 curated observations. No new capture validation exception; unsuccessful and bounded gameplay trials are explicitly qualified in findings and measurements.

- Journal 272 adds equivalent `*_272.csv` partitions: one archive, 6 runs, 754 unique capture records (739 match, 15 filename-reuse mismatches, zero missing), 66 curated observations; three duplicate raw frame/digest rows excluded. R002 is a failed instrumentation trial; R003 fresh retry succeeded. No measurements rely on R002.

- Journal 273 adds equivalent numbered partitions: one archive, 6 runs, 741 capture rows (all match), 34 curated observations; bounded and unsuccessful trials explicitly qualified.

- Journal 274 adds equivalent numbered partitions: One validated archive, 10 logged runs, 1135 capture rows (1135 matches, 0 mismatches, 0 missing), 672 attempted inputs, 82 curated observations. Bounded unsuccessful gameplay trials retained and qualified.

- Journal 275 adds equivalent numbered partitions: One validated archive, 7 logged runs, 766 capture rows (766 matches, 0 mismatches, 0 missing), 417 attempted inputs, 71 curated observations. Bounded unsuccessful gameplay trials retained and qualified.

- Journal 276 adds equivalent numbered partitions: One validated archive, 9 logged runs, 885 capture rows (885 matches, 0 mismatches, 0 missing), 542 attempted inputs, 80 curated observations. Bounded unsuccessful gameplay trials retained and qualified.

- Journal 277 adds equivalent numbered partitions: One validated archive, 8 logged runs, 1001 capture rows (1001 matches, 0 mismatches, 0 missing), 877 attempted inputs, 50 curated observations. Bounded unsuccessful gameplay trials retained and qualified.

- Journal 278 adds equivalent numbered partitions: One validated archive, 9 logged runs, 958 capture rows (958 matches, 0 mismatches, 0 missing), 337 attempted inputs, 39 curated observations. Bounded unsuccessful gameplay trials retained and qualified.

- Journal 279 adds equivalent numbered partitions: One validated archive, 11 logged runs, 1024 capture rows (1024 matches, 0 mismatches, 0 missing), 707 attempted inputs, 82 curated observations. Bounded unsuccessful gameplay trials retained and qualified.

- Journal 280 adds equivalent numbered partitions: One validated archive, 10 logged runs, 771 capture rows (771 matches, 0 mismatches, 0 missing), 1439 attempted inputs, 46 curated observations. Bounded unsuccessful gameplay trials retained and qualified. Journal 280 adds a separately documented correction in data/corrections_280.csv (journal, corrected_journal, source_reference, prior_interpretation, corrected_interpretation, correction_evidence, qualification); preserve earlier rows and apply the correction to the attribution only.

- Journal 281 adds equivalent numbered partitions: One validated archive, 13 logged runs, 924 capture rows (924 matches, 0 mismatches, 0 missing), 1056 attempted inputs, 56 curated observations. Bounded unsuccessful gameplay trials retained and qualified; paired observational contrast is not a rate estimate.

- Journal 282 adds equivalent numbered partitions: One validated archive, 11 logged runs, 815 capture rows (815 matches, 0 mismatches, 0 missing), 448 attempted inputs, 69 curated observations. Failed departure, adverse contact and surface trials retained; visible bar lengths are not internal health values. The untreated comparator is invalid.

- Journal 283 adds equivalent numbered partitions: One validated archive, 11 logged runs, 828 capture rows (828 matches, 0 mismatches, 0 missing), 577 attempted inputs, 61 curated observations. Map estimate distinguished from measured consumption; conversation claims are attributed; three separately reopened checkpoints.

- Journal 284 adds equivalent numbered partitions: One validated archive, 14 logged runs, 955 capture rows (955 matches, 0 mismatches, 0 missing), 471 attempted inputs, 71 curated observations. Failed matched departure is distinguished from measured outcomes; conversational claims are attributed; checkpoint pairs separately reopened.

- Journal 285 adds equivalent numbered partitions: One validated archive, 15 logged runs, 1123 capture rows (1123 matches, 0 mismatches, 0 missing), 871 attempted inputs, 94 curated observations. Failed transit and sensor trials are distinguished from measured outcomes; conversational claims are attributed; checkpoint pairs separately reopened.

- Journal 286 adds equivalent numbered partitions: One validated archive, 17 logged runs, 1227 capture rows (1227 matches, 0 mismatches, 0 missing), 1031 attempted inputs, 99 curated observations. Failed transit and hail trials are distinguished from measured outcomes; voluntary log entry is distinguished from acquired story evidence; checkpoint pairs separately reopened.

- Journal 287 adds equivalent numbered partitions: One validated archive, 10 logged runs, 805 capture rows (805 matches, 0 mismatches, 0 missing), 766 attempted inputs, 81 curated observations. Whole specimen and separate biological record settlement are distinguished from volume-priced mineral transactions; failed hail and prospecting are retained.

- Journal 288 adds equivalent numbered partitions: One validated archive, 10 logged runs, 950 capture rows (950 matches, 0 mismatches, 0 missing), 407 attempted inputs, 70 curated observations. A separate correction (data/corrections_288.csv) corrects the earlier mineral quantity; original rows remain available.

- Journal 289 adds equivalent numbered partitions: One validated archive, 11 logged runs, 890 capture rows (890 matches, 0 mismatches, 0 missing), 384 attempted inputs, 75 curated observations. Successful trades and surface observations are distinguished from failed hail and withdrawal.

- Journal 290 adds equivalent numbered partitions: One validated archive, 14 logged runs, 1049 capture rows (1049 matches, 0 mismatches, 0 missing), 601 attempted inputs, 89 curated observations. Actual transactions and site observations are distinguished from unresolved contact and survey attempts.

- Journal 291 adds equivalent numbered partitions: One validated archive, 13 logged runs, 830 capture rows (830 matches, 0 mismatches, 0 missing), 481 attempted inputs, 57 curated observations. Actual transactions, contact replies and site observations are distinguished from unresolved navigation and assignment persistence; corrections_291.csv adds one interpretation correction.

- Journal 292 adds equivalent numbered partitions: One validated archive, 13 logged runs, 736 capture rows (736 matches, 0 mismatches, 0 missing), 836 attempted inputs, 49 curated observations. Actual observations are distinguished from failed or incomplete trials.

- Journal 293 adds equivalent numbered partitions: One validated archive, 11 logged runs, 548 capture rows (548 matches, 0 mismatches, 0 missing), 415 attempted inputs, 60 curated observations. Actual transactions, field observations and controlled comparisons are distinguished from incomplete trials.

- Journal 294 adds equivalent numbered partitions: One validated archive, 12 logged runs, 705 capture rows (705 matches, 0 mismatches, 0 missing), 554 attempted inputs, 67 curated observations. Actual transactions, field observations and controlled comparisons are distinguished from incomplete trials.

- Journal 295 adds equivalent numbered partitions: One validated archive, 3 logged runs, 482 capture rows (482 matches, 0 mismatches, 0 missing), 949 attempted inputs, 31 curated observations. Linked campaign runs distinguish reported leads from observed navigation, failed access and survival.

- Journal 296 adds equivalent numbered partitions: One validated archive, 7 logged runs, 917 capture rows (917 matches, 0 mismatches, 0 missing), 669 attempted inputs, 49 curated observations. Branch labels describe intent. Trials are classified by visible outcomes and kept separate from campaign continuity.

- Journal 297 adds equivalent numbered partitions: One validated archive, 3 logged runs, 365 capture rows (365 matches, 0 mismatches, 0 missing), 880 attempted inputs, 48 curated observations. Compare fuel within a single display type. A depot reading differed from the earlier dockside manifest.

- Journal 298 adds equivalent numbered partitions: One validated archive, 7 logged runs, 1337 capture rows (1337 matches, 0 mismatches, 0 missing), 3409 attempted inputs, 58 curated observations. Discard the unreliable coordinates of the first trial for distance calculations. The revised expedition restarts from an earlier port save.

- Journal 299 adds equivalent numbered partitions: One validated archive, 4 logged runs, 998 capture rows (998 matches, 0 mismatches, 0 missing), 1562 attempted inputs, 52 curated observations. Orbital analysis distinguishes the three planets visited in the candidate system.

- Journal 300 adds equivalent numbered partitions: One validated archive, 5 logged runs, 919 capture rows (919 matches, 0 mismatches, 0 missing), 1918 attempted inputs, 51 curated observations. Do not pool the retrieval branch with the independent return to the ruins.

- Journal 301 adds equivalent numbered partitions: One validated archive, 5 logged runs, 929 capture rows (929 matches, 0 mismatches, 0 missing), 2906 attempted inputs, 56 curated observations. Starting copies are separate trials. Use the findings for lineage.

- Journal 302 adds equivalent numbered partitions: One validated archive, 6 logged runs, 1128 capture rows (1128 matches, 0 mismatches, 0 missing), 4020 attempted inputs, 72 curated observations. Starting copies are separate trials. Use the findings for lineage.

- Journal 303 adds equivalent numbered partitions: One validated archive, 7 logged runs, 964 capture rows (964 matches, 0 mismatches, 0 missing), 2291 attempted inputs, 80 curated observations. R001, R002, R003 and R006 form the retained route. R004 and R005 are separate tests. R007 verifies the aftermath. The [reference](research-reference.md) distinguishes 22 matched save handoffs from separate experimental branches. The 259 cited captures across 16 journals were checked against their recorded digests. They are already counted in the inventory.

- Journal 304 adds three runs, 260 matching captures, 388 attempted inputs and 18 measurements. R002 checks the postgame save. R003 separately revisits an earlier orbit. The surface comparison counts only the new frames in this partition.

- Journal 305 adds two concurrent independent starts, 165 matching captures, 186 attempts and 12 measurements. Run order denotes treatment, not start time.

- Journal 306 adds two independent orbital departures and returns from a shared save, 441 matching captures, 601 attempted inputs and 24 measurements. The comparison counts differing RGB pixel positions in the upper left 320 × 264 region. The older comparison frames remain in their original partitions.

- Journal 307 adds two runs, 276 matching captures, 191 attempts and 30 measurements. Offsets are local steps relative to the original deposit. A zero entry count means no tungsten listing at that position. Multiple readings of one sample must not be summed as production.

- Journal 308 adds three runs, 531 matching captures, 355 attempted inputs and 41 measurements. Active exposure sums monotonic host intervals between pause release and pause request after frame 69. UTC capture differences include inspection pauses and should not be used as exposure. Terrain changes count unequal successive RGB crops, not distance.

- Journal 309 adds two runs, 292 matching captures, 162 attempted inputs and 41 measurements. Both starts matched through the initial organism menu at five selected frames. Counts use visible inventory rows or actions. Displayed volume and value are transcribed at screen precision. Retrieval after dropping was varied separately from initial recording.

- Journal 310 adds five runs, 508 matching captures, 199 attempted inputs and 95 measurements. Compare matched demand images at frame 31. Damage widths use green pixels on 160-pixel bars. Timing sums unpaused host intervals. The two navigation trials diverged in enemy timing before the movement comparison.

- Journal 311 adds four runs, 722 matching captures, 3,658 attempted inputs and 92 measurements. Match first approaches at frame 89 and returns at frame 55. Binary indicators use 1 for presence and 0 for absence. Host durations sum unpaused intervals inclusive of the stated endpoints. Green widths count pixels in complete 160-pixel bars. Numeric efficiencies come from independent engineering readouts.

- Journal 312 adds two runs, 536 matching captures, 1,140 attempted inputs and 108 measurements. Binary indicators use 1 for presence or availability. In 640 by 400 captures, count nonblack pixels below the ship at x 16–303 and y 160–255 inclusive. Compare paired RGB pixels at x 16–303 and y 16–263. Paired differences are recorded once under R001 against the same frame in R002.

- Journal 313 adds two runs, 360 matching captures, 318 attempted inputs and 86 measurements. For each run, follow the depot balances in frame order. Signed transaction changes exclude report fees. Report costs, total purchases and bank debits are positive magnitudes. Use the bank entry as a cross-check and avoid adding it to the item amounts. Count priced items only where a numeric sale value appears.

- Journal 314 adds six runs, 723 matching captures, 543 attempted inputs and 195 measurements. Pair R001–003 with R004–006 in order. Timings sum unpaused host seconds from frame 69 unless a different interval is given. Motion pairs are in display order. Indicators use 1 for presence, 0 for absence at the specified sample or within the observation window.

- Journal 315 adds 16 runs, 1,116 matched captures, 872 attempted inputs and 128 measurements. Latitude is positive north and longitude positive east. Site selections are from frame 46. Local reports use frame 66 except R005 frame 64 and R007 frame 73 due to attacks. Status values use frame 66 in every run. Indicators code presence as 1 and absence as 0. See [the comparison table](findings-315.md) for sky categories and exceptions.

Consumers should concatenate each base table with its numbered incremental partitions, matching columns by name. Deduplicate captures on `(journal, run_id, frame_name, recorded_png_sha256)` (retain line for provenance, especially filename reuse), runs on `(journal, run_id)`, archives on `journal`, and corrections on `(correction_journal, target_journal, target_run_id, target_frame, metric, source_png_sha256)`. The combined snapshot through Journal 315 contains 314 archives, 2,225 runs, 196,298 capture rows, 196,261 digest matches, 37 retained mismatches, no missing referenced captures, 244,144 attempted inputs, 23,175 curated measurement rows, and 16 correction records. Historical row counts intentionally include superseded records. Full-size visual rereads and cross-check arithmetic should supplement checksum audits: intact evidence can still be misinterpreted.


Correction inventory reconciliation at J294: the 13 rows in corrections_87.csv use the original fine-grained schema; corrections_280.csv, corrections_288.csv and corrections_291.csv each contain one row using the later narrative schema. Preserve the differing columns and deduplicate later narrative rows by journal, corrected_journal and source_reference rather than forcing them into the earlier schema. Count confirmed by reading all four remote partitions.
