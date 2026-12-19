# Journal 89 — Travel and crew recovery, new contact, and an equipment package

Seven runs: two initial medical branches, one outfitting branch, two independent response trials from a shared contact checkpoint, and two additional independent reloads. See [run inventory](../data/runs_89.csv), [capture index](../data/captures_89.csv), [measurements](../data/measurements_89.csv), and [validation exceptions](../data/validation_exceptions_89.csv).

## Extended medical observation

Two independent boots began with the same wounded crew member, vitality 39 and durability 6 (J89-R001 and R007, frame 9). One initiated treatment; a fresh examination still displayed 39 but indicated active treatment. Both remained at 39 after ascent and entry into orbit (85). Actual interstellar travel then produced a new contact in both histories. The treated branch reached vitality 43 (R007 frame 188), and independently reloaded with the same fresh exam result and ongoing treatment (R006 frame 14).

Two untreated descendants of the control contact later reached 41 and 42 after safe conversation termination (R003 frame 87, R005 frame 90). These were later at the same displayed in-game date as the treated measurement, but differed in location, movement and contact history; even the untreated descendants differ from each other. The results support continued recovery during play and treatment persistence, but are not a single-variable estimate of treatment effect, a healing rate, or proof of a particular time-step rule.

## A different speaking contact

An unsolicited incoming greeting from a group self-identifying as Spemin appeared in two independent travel histories (R001 frame 136 and R007 frame 166). A checkpoint was saved before responding. Two independent boots from that checkpoint used different attitudes (peaceful and deferential). Both entered the normal conversation menu, with different outgoing phrasing but similar, largely self-promoting replies. Neither suffered ship damage during the recorded exchange. The replies offered little useful external story information; they are speaker claims, not verified game-world history.

Three paired incoming replies were compared using the yellow-pixel mask in the original capture message band (x 0–639, y 298–393; RGB thresholds R and G greater than 150, B less than 150). Only the same yellow color was selected in each pair. The mask counts were 8,360, 6,848 and 5,008 pixels, respectively; each pair had **zero differing mask pixels** (R005 frames 16, 28, 51 vs R003 frames 21, 33, 61). This is a direct quantitative comparison of three incoming renderings from the shared checkpoint, not a statement that posture never affects a reply. No original text, graphics or masks are distributed. Both conversations were terminated safely, with displayed energy 11.20 and no ship damage (R005 frame 74, R003 frame 71).

## Equipment and trade

The crew outfitting branch began with 33445 MU and a 110-ton ship, displayed acceleration 4 G (R002 frame 53). Single armor purchase cost 1500 MU and added 9 tons (62). A four-purchase package including armor, shielding and weapons cost 25500 MU in all, weight increased to 134 tons and displayed acceleration fell to 3 G (82). This is a station readout, not measured acceleration or combat performance. Fuel remained 13.4 until a separate 7.9-volume purchase for 7900 MU; the displayed balance was then 45 MU and fuel 21.3 (149). A separate reload confirmed energy 21.30 and no damage (R004 frame 9). Raising shielding and arming both weapon types succeeded at the dock (34) with 21.30 displayed energy; no firing or actual combat was tested. Thus a fresh equipped checkpoint is established, not a combat efficacy result.

## Evidence quality

803 raw capture events, 802 canonical capture index rows, 799 matches, 3 mismatches and no missing files. Three first occurrences at reused filenames no longer match their stored recorded digests. They remain in the canonical index with explicit mismatch status; the later occurrences have different recorded digests and match the extant files. One additional passive repeat, R007 raw line 101 (frame 100), has the same frame and digest as raw line 100, so is omitted only from the canonical index under the documented deduplication key. Both raw events remain private. All measurement source frames have a matching retained digest. No mismatched record is used as a measurement source. Capture-number reuse arose from batch-length miscounting, not from altered prior archives. Future capture numbering should be based on the maximum filename and check for overlap before capture.

All six files of the three new private checkpoint pairs were independently verified against fresh reload inputs. The private ZIP passed member CRC checks and all extant images were hashed again. No game material or private links are distributed here. Prior J87 corrections remain applicable to J86 findings.
