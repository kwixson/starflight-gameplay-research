# Journal 312 · What does the Ring Device reveal?

**Look at the local flight view when approaching a flux.** Near (217,80), the ship carrying the Ring saw a cluster of points ahead. The other ship saw a much sparser field. Both took the shortcut. The starmap at (217,81) was identical in both runs.

The earlier appraisal suggested a navigation effect (J303-R001 f166–176). J301-R005 f81–106 had established a transit here using a guide-assisted route. Two independent restarts now test the device at that location. J312-R001 retained the Ring. J312-R002 discarded it before departure. Compare f6, 21, 28, 30–32, 35 and 40. Fuel was 18.1 in each. Disposal also changed cargo volume. No manual activation was used.

## Back away and approach again

On the first approach, local views matched at (217,82) in f99. By f112 the Ring branch showed extra points below the ship. The complete chart captures at f121 match byte for byte. After closing the chart the ships moved north six times, then went south in single steps. The extra points disappeared on retreat and reappeared before transit.

| Both runs | Position | Ring | Without Ring | Unequal pixels in local view |
|---|---|---:|---:|---:|
| f112, initial approach | 217,81 | 56 | 24 | 32 |
| f138, after retreat | 217,82 | 0 | 0 | 0 |
| f143, fifth step back | 217,81 | 0 | 0 | 0 |
| f144, sixth step back | 217,81 | 56 | 24 | 80 |
| f149, eleventh step back | 217,80 | 112 | 24 | 160 |
| f151, paused travel | 217,80 | 112 | 24 | 160 |

The middle columns count nonblack pixels below the ship. These include ordinary background points. They measure visible density, not the number of fluxes. The final column compares corresponding RGB pixels across a larger area. The local views matched throughout f131–143. At f144, all 80 differences were below the ship. Five further steps brought the ships to f149, and the next south step triggered transit at f152. The same displayed coordinates can cover different local positions. This brackets a visible change on this pass without establishing a general detection radius.

## Check the chart after transit

| Run | First reading f152 | Interim f157 | Recovered chart f190 |
|---|---|---|---|
| R001 | 176,123 | 158,93 | 176,123 |
| R002 | 175,122 | 194,95 | 175,122 |

Two further south attempts followed the transition before stopping. The chart was unavailable at f168 and f179 in both runs. In each, the recovered position agreed with the first reading. This reinforces J301's warning about navigation immediately after transit. The difference between exits cannot be attributed to the Ring from these two flights. Course corrections, timing, cargo and later contacts differed. A planned post-transit removal failed when R001 encountered another ship (f255–268).

Confidence is high for the visible contrast, identical chart and successful transit in both trials. The Ring is a plausible explanation for the local cue. Other fluxes, approach angles and a mass-matched control remain untested.
