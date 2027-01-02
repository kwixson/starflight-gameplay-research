# Journal 314 · Where did the Veloxi initiate contact?

Three crews took different routes from the same saved position. They reached the same westward coordinate at three different latitudes on the sector display. Each received a Veloxi greeting without hailing. All three received the same demand for 3 units of fuel after a friendly response. A single meeting point would have missed how widely the encounter could occur.

## Approach

J251-R004 f70,101 and R008 f30,40 establish the initial position at (139,114), with motion reports but no recipient on an earlier hail. J252-R004 f129,136 later recorded detection and contact at (133,116). The reopened encounter in J253-R001 f69,80 and J310 f31 was useful for studying replies but already too late to study first detection.

In J314 the three ships shared the same view at (137,114) before separating (f33). They traveled west along northern, central and southern routes, stopping at x = 133 and again at x = 132. At each stop they waited for about 20 unpaused seconds (f46–55 and f59–68). The northern ship reached the earlier encounter coordinates at f43 without an immediate greeting. Motion reports changed on all three routes. The last pair of numbers in the latest report at f50 was (−1,1), (−1,2) or (−1,3), respectively. At f62 it was (0,1) for all three. The displays do not identify those tracks individually.

## Move toward the report or wait?

Each approach was repeated from the original save. In each pair, the two f68 screenshots matched byte for byte. At f69 the first crew tried moving north and the other waited for the same target duration. No further commands were given through f81. The table reports the first sampled alert and the first readable greeting. Seconds are approximate unpaused host time since f68, not a game timer.

| Approach and f68 position | North attempted, J314 | Wait only, J314 |
|---|---|---|
| Northern (132,116) | R001 still (132,116), alert f73 at 6.56 s, greeting f75 | R004 (132,116), alert f73 at 6.56 s, greeting f75 |
| Central (132,114) | R002 (132,115), alert f74 at 8.56 s, greeting f76 | R005 (132,114), motion only through f81 |
| Southern (132,112) | R003 (132,113), alert f74 at 8.56 s, greeting f75 | R006 (132,112), motion only through f81 |

At f81 the paired windows lasted 22.56–22.69 seconds. Contact occurred without a final move on the northern route. In the other two pairs the crews that moved got a greeting earlier than the crews that waited. The northward attempts in R001 changed the local view without changing the displayed coordinates. The screen does not resolve all movement.

**Extending the wait changed the answer.** With no additional inputs, R005 and R006 each showed an unidentified object at f83, 26.57 and 26.69 seconds after f68. Both received the Veloxi greeting at f85 (30.57 and 30.69 seconds). The earlier silence at (132,114) and (132,112) would have been misleading evidence of a boundary. Across the six trials the greeting was observed at x = 132 for every integer y from 112 through 116. This is a record of encounters from one shared starting history. It cannot establish a permanent patrol area, a movement requirement or a universal wait time.

## What followed contact?

Only R001–003 continued into negotiations. All responded at f115, chose friendly at f118 and faced the same demand at f123. The text area matched exactly. After acceptance at f124, R003 received a question about affiliation with the Old Empire at f128. The other two crews had an open conversation menu. At f136 the first two asked about the speakers, who described their society by f145. R003 denied affiliation and was still able to converse. After termination all three displayed 14.30 energy, 14% cargo and no damage (f152). The dates differed. The ship in R003 showed day 20 while R001 and R002 showed day 19. The difference in dialogue cannot be assigned to geography alone. The requested amount is directly visible. Ending energy includes travel and is not an isolated measurement of payment.

## Evidence limits and method

The coordinates, identities and demands are high-confidence screen readings. The timing comparison is descriptive. Each route had just one pair, and the motion reports changed one sample earlier in the passive replays (f49 and f61 versus f50 and f62), before the experimental change. Ship and encounter timing can vary between starts. We measured time from pause release to pause request for each sample, summed from f69 inclusive. The roughly two-second sampling intervals bound how precisely an alert can be timed. Pauses for inspection are excluded. The first recognizable greeting was compared across runs using the decoded RGB region spanning the full width from row 294 through 399 in 640 × 400 captures. No claim is made about whether the same vessel followed each route.
