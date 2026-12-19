# Journal 96 — science training and reversible fuel trade

Five independent emulator starts, 358 timestamped captures (all digests matching archived evidence), 1,198 attempted inputs and 55 curated measurement rows. This is a local set of observations, not a general specification. See the [measurements](../data/measurements_96.csv), [runs](../data/runs_96.csv), [capture index](../data/captures_96.csv) and [archive inventory](../data/archives_96.csv).

## Crew training near saturation

J96-R001 frames 6, 10 and 16: science skill 212 before five paid training sessions, 250 afterward. Gain 38 versus a hypothetical linear 45 (5 × displayed learning rate 9). Navigation 57 unchanged; other skills 30. The apparent boundary at 250 is an observation on this crew member and history, not a confirmed universal maximum. The subsequent attempt was refused for insufficient funds (frame 22), so a funded session at 250 remains untested. Independent reload J96-R005 frame 6 confirms science 250 and navigation 57; frame 28 shows balance 44, down from 1,544 before training, consistent with 1,500 total price. No pro-rated cost for the smaller increase was observed.

## Reversible fuel transaction

J96-R005 frame 28: 33.4 cubic meters fuel, balance 44 MU. Sell quote 1,000 MU per cubic meter (41); transfer prompt permits up to 33.4 (58). A 1.0 sale gives 32.4 fuel and 1,044 MU (64). Buy quote 1,000 (71), allowed purchase up to 1.0 given available balance (86); repurchase 1.0 returns to 33.4 and 44 (92). The measured transaction had no net price spread or volume change. This does not establish price behavior for other cargo or dates. Subsequent branch was not durably saved; pre-trade checkpoint was independently verified.

## Bounded navigation and exploration attempts

J96-R002 frame 46: cargo 66%, fuel 33.4 and no displayed damage. Normal departure attempt stopped at a security prompt (62), no departure. J96-R003 and R004 began from matching surface inventories (frame 6): tungsten 2.6, chromium 7.9, promethium 4.3, fuel 13.4 cubic meters. Both relaunched; R003 accidentally selected another interface and stopped without saving. R004 measured local display-marker displacement in the home system (frames 64, 71, 84, 89, 95, 104); motion and the apparent object locations differed across histories. These are screen-pixel positions, not world coordinates or proof of a particular orbital law. Ended without a confirmed dock (118), so no mineral sale or proceeds observed. Avoid repeating this unresolved route without a new controlled hypothesis.

## Interpretation

The training result, ledger debit and reversible fuel trade are distinct from the failed route and departure trials. Do not treat branch histories as consecutive single play or assume that every attempted input produced a game response. All source links are public checksum and observation rows only; original evidence remains private.
