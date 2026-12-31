# Journal 304 · After victory and a surface location test

## Did the reward reach the account?

Yes. In a continuation of J303-R006, the crew requested emergency retrieval at (192,152) and reached the home dock at (125,100) (J304-R001 f6,30–35). A launch attempt drew an Operations referral (f51–67). Operations assessed 107,200 MU for retrieval and separately acknowledged mission completion (f85,87). The bank showed an actual 500,000 MU bonus, 200 interest and the 107,200 fine (f115). The closing balance reconciles to **393,084 MU** from 84 before departure (J303-R001 f191). J304-R002 f11 reproduced the entire bank frame byte for byte after a normal save and fresh launch. This resolves the payout question left open in [the original reference](research-reference.md). The exact posting trigger and cost of a different rescue remain open.

The same statement also explains the previously unresolved 56 MU difference. The 28 MU balance after outfitting (J298-R002 f91), a 35,000 bonus and 56 interest yield 35,084 before appraisal (J303-R001 f137). The depot later deducted 35,000 in total. The displayed 12% rate alone does not establish a compounding interval.

## What determines whether a surface record is accessible?

A disposable test restarted from the earlier target orbit. The question was whether the displayed coordinates were sufficient and whether a changed approach altered the local terrain. No victory state was imported into this trial.

| Selected landing | Evidence at the record | Ship distance | Record present |
|---|---|---:|---|
| 46°N 44°E | J303-R003 f61,107 | 4 km | Yes |
| 46°N 46°E | J303-R005 f84,145 | 8 km | Yes |
| 48°N 44°E | J304-R003 f62,104 | 5 km | No |
| Same landing, closer to the marker | J304-R003 f114 | 8 km | Yes |

All four inventory checks displayed **47°N 45°E**. At f104 the marker was southwest of the vehicle. After three movement attempts, the record appeared in the inventory at f114. The ship distance increased, illustrating why it is useful as a local reference but insufficient by itself.

For each 640 × 400 capture, count pixels matching RGB (170,85,0) in the view from x=16 to 303 and y=16 to 255 inclusive. Compare the Boolean masks by position, ignoring other colors. All three positive readings had 6,368 matching pixels in exactly the same positions. The negative reading had 4,288 and differed from the first positive at 9,760 positions. These are image measurements, not physical areas. The coordinate strips matched byte for byte. A repeatable local feature and a finer position than displayed degrees explain the evidence well. The measurements cannot distinguish authored terrain, saved state or deterministic generation. No universal activation radius is inferred.

## Sampling variable elements

For future comparisons use the smallest set of contrasting cases that distinguishes the competing explanations. Hold the saved state fixed, vary one candidate factor and measure the response. Separate observed ranges from tested bounds. Track what persists across reloads, exits and elapsed time. Keep fixed story sites separate from potentially generated populations.

| Topic | Candidate factors | Current evidence and next discriminating comparison |
|---|---|---|
| Terrain and interaction | Local offset, landing choice, site identity | This trial supports fine position. Compare adjacent steps across a marker edge on an ordinary mineral world. |
| Supplies | Elapsed time, system exit, prior removal | J300-R005 f97 and J301-R004 f340 differ. Compare an equal wait inside the system against leaving and returning. |
| Encounters | Region, elapsed time, response, equipment | J296-R002 f29–35 documents loss. Measure escape and damage on matched starts with one defense changed. |
| Weather and fauna | Site, weather state, exposure, nearby life | J289-R001 f41–85 mixes storm and attack. Seek matched exposures with only one hazard. |
| Economy | Balance, days, transaction order | J304-R001 f115 separates two interest postings. Compare elapsed days at unchanged balance before estimating a rate formula. |
