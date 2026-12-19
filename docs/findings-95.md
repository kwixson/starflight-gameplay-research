# Journal 95 — contact escalation, recovered-message management and resupply

December 19, 2026. Six independent boots, 373 completed timestamped capture records, 438 recorded input attempts, 58 curated measurement rows and one independently restored normal saved state. All new capture hashes match. A stopped capture batch near the end of the playback run limits its final input history, as noted below. The dataset records observed gameplay and not a recreation specification.

## Hostile greeting from a previously studied contact

J95-R002 frame 6 restored the same source state as the two peaceful branches tested in Journal 89: no visible damage, 11.20 displayed energy, 27% cargo, inactive shields and weapons. In this new trial a hostile greeting was followed by an opponent weapon-arming report (15), a yes/no challenge (17), and two visible reinforcement notices (30). These are notifications, not counts of distinct ships. Communication ended (38) but the contact remained; damage and heavy injury were visible (44), followed by critical injury (56) and an engine failure indication during an unsuccessful withdrawal (66). No escape confirmed; branch stopped without saving.

- Engine green bar width was 72 of 160 sampled pixels at 44, and 48 at 56. Hull, sensors and communications bars also shortened. Counts sample original RGB green (0,170,0) at x456–615 inclusive, y46,60,74,88 for the four rows. These are display measurements, not calibrated component percentage values.
- The prior J89-R005 frame 74 and J89-R003 frame 71 were independently reread: both peaceful trials terminated encounter without indicated damage. The new branch escalated despite a later affirmative response. Starting save state matched but reply choices and timing were not identical; no deterministic diplomacy or combat formula is implied.

## Recovered-message management

J95-R001 and R004 started from the same preserved state with one recovered-message entry and 11.6 fuel. Selection exposes two management options (R001 20, R004 21), distinct from free-form player log editing. R004 observed at least three distinct playback segments (27, 41, 53), with continuation prompts. No original story or dialogue is transcribed. Final playback exit was not established: overlapping attempted capture batches were interrupted before another valid snapshot, so the final attempted-input history may be incomplete. Completed capture records remain uniquely named and digest-verified. R001 chose erase (22–27); the message category and entry disappeared from the visible inventory while fuel remained 11.6. Deletion persistence untested; both branches were discarded unsaved. R003 confirmed the prior player-authored log but did not successfully access recovered cargo in that branch; analysis used the matched cargo start instead.

## Fuel and navigation training

R005 9, 46, 51: fuel quote 1,000 MU per cubic meter, starting volume 13.4, starting balance 22,444 MU, displayed maximum purchase 22.4. Purchase of 20 increased volume to 33.4, reduced balance to 2,444. The displayed limit is consistent with funds, but not proof of a universal capacity rule.

R005 97, 108, 114, 121: a crew record displayed navigation skill 30 and learning rate 9 before training, quote 300 MU per session, maximum eight sessions with available funds. Three purchased sessions raised navigation to 57; the balance dropped to 1,544, and the reopened prompt allowed five sessions. Gain 27 and expense 900 are calculated differences; other displayed stats unchanged. No actual navigation performance effect tested.

R006 6,12,51 independently restored navigation 57, balance 1,544 and fuel 33.4 after normal save. No further purchase or travel. A new resupplied checkpoint is available privately for safe near-home exploration.

See [measurements](../data/measurements_95.csv), [incremental guide](incremental-data.md), and [corrections](../data/corrections_87.csv) before aggregation. Alternative branches and verification boots are not successive events or independent repetitions of all initial actions.
