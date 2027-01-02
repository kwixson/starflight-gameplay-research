# Journal 310 · Can the ship survive refusing tribute?

**Yes, in one trial with an immediate westward withdrawal.** The ship left the encounter without indicated damage and retained 17.40 energy. Paying instead left 14.80. Three refusals without movement ended in hull destruction. These are outcomes at one contact, with no estimate of the odds of escape.

## How the trials differ

Earlier observations linked refusal with damage (J253-R001 f69–110) and payment with continued communication (J254-R001 f59–71,140–157). Scans and timing differed, and a later attempted question accidentally accepted payment (J294-R008 f62–80). Here five independent restarts skipped scanning, responded with the same friendly introduction and reached a byte-identical demand screen at f31. Each showed sector (133,116), energy 17.80, cargo 17%, shields down and weapons unarmed. The Veloxi attribution follows the earlier identification at this checkpoint and the subsequent discussion in R003 f63. Each reply was confirmed separately at f34.

| J310 run | Choice and follow-up | Evidence |
|---|---|---|
| R001 | Refused, no movement. Opened medical examination while trying to reach navigation. | Communication ended f39. Wound and class 2 missile reports f63. Hull destroyed f80. |
| R002 | Same refusal and medical diversion. Later menu states differed. | Communication ended f39. Class 2 missile reports f63. Examination showed a slight wound and vitality 95 at f68. Hull destroyed f75. |
| R003 | Paid the requested 3 units. Conversation continued, then the player ended it. | Energy 14.80 and cargo 14% f39. Further response f63. Encounter ended at (132,116) without indicated damage f99. |
| R004 | Refused, entered maneuver and attempted sustained westward withdrawal. | Enemy arming reported f57. Encounter over f113. Energy 17.40 and no indicated damage at (132,116) f117. Shield activation rejected for absent equipment f130. |
| R005 | Refused, entered the same maneuver menu, then gave no directional input. | Enemy arming already reported f49. Class 2 missile f53. Hull destroyed f80, still terminal f113. |

## What the comparison establishes

R004 and R005 followed the same input sequence through f49. Over f50–113 the first attempted 56 westward movements and the second remained passive. The respective monitored intervals totaled 17.137 and 17.162 unpaused host seconds, including time on the terminal display. Enemy timing had already diverged at f49. The evidence shows a successful escape without installed shields and a failed stationary control. It cannot isolate the effect of direction, determine a minimum movement count or guarantee survival. The 2.60 difference in remaining energy compares exit readings across two different paths. It does not establish a universal cost of escape.

R001 and R002 both had 160 green hull pixels at f57 and 132 at f63. By f74 R002 had just 8. R005 fell from 156 at f53 to 80 at f77, then zero at f80. First sampled hull loss occurred 20.397, 17.552 and 13.633 unpaused host seconds after starting the reply in R001, R002 and R005. These are sample times, not impact deadlines. No outgoing hit, enemy destruction or enduring territorial permission was established.

## Measurement

For each selected damage display, count green RGB (0,170,0) in columns 456–615 inclusive at zero-based rows 45, 60, 75 and 90 for hull, engines, sensors and communications. All 160 samples on each line were either green or red. Spans describe the display only. Elapsed intervals sum monotonic host time from releasing pause to requesting it again, including the first and last specified frames. Inspection pauses are excluded. The capture table gives UTC timestamps.
