# Journal 87 findings

## Trade and persistence

In one station visit, the displayed zinc cargo was 9.0 volume and the listed unit value was 140 MU (J87-R003 frame 242). A partial 0.1-volume sale left 8.9, increasing the balance from 32485 to 32499 MU (frames 234, 255). Selling the remaining 8.9 increased it to 33745 MU (frame 265); the zinc row disappeared, while the titanium and fuel quantities remained 1.1 and 13.4 respectively. The two credits, 14 and 1246 MU, sum to 1260 MU, exactly the original zinc volume times its listed unit value. This confirms the sampled sale rate, not a universal price or rounding rule.

The bank showed one new dated trade entry totaling 1260 MU and the 33745 balance (J87-R003 frame 309). Although there were two sales, the visible statement had one combined new credit in this case. An earlier dated credit of the same amount was distinct. A normal save (frame 337) and independent reload (J87-R002 frame 6) reproduced the balance and latest credit. The independent reload verified finances, not cargo, which was inspected before save.

## Engineering and contact controls

An undamaged orbit checkpoint showed no ship damage (J87-R001 frame 6). Engineering inspection showed 100% hull efficiency (frame 18) and absent shield equipment (frame 23). Subsequent selection did not visibly start a repair. This is not a trial of repairing actual damage. Travel to another observed system showed a class M star, ecosphere 1–3 and slight instability (frame 78). A hail attempt produced no available contact (frame 95); another attempt after local movement still showed no contact (frame 127). The second result may reflect a persistent message rather than an independent response. No dialogue choice or successful encounter was observed. The trial says nothing general about the region's population or encounter probability.

## Correction of Journal 86 readings

The original private images were reread at full size and each cited digest independently checked against its event record. Intact capture bytes had been mistranscribed in several previous observations. No prior CSV has been silently changed.

| Reading | Historical | Corrected | Source |
| --- | --- | --- | --- |
| Initial zinc-route efficiency | 67% | 17% | J86-R002 frame 13 |
| Zinc unit value | 40 | 140 | J86-R002 frame 41; J86-R003 frame 6; confirmed by J87-R003 frame 242 |
| Control longitude | 14 W | 19 W | J86-R004 frame 6 |
| Control energy after ten eastward inputs | 100% | 95% | J86-R004 frame 27 |
| Control energy after twenty out-and-back inputs | 100% | 90% | J86-R004 frame 38 |
| Initial distance to ship, both branches | 0 km | 1 km north | J86-R002 frame 13; J86-R004 frame 14 |
| Ship bearing after ten eastward inputs, both branches | West | Northwest (10 km) | J86-R002 frame 26; J86-R004 frame 27 |
| Control return distance | 0 km | 1 km north | J86-R004 frame 38 |

**Withdrawn inference:** the two routes do not show the previously stated differing displayed energy drain. Both first ten-east legs show 100% → 95%, and both twenty-input totals show 100% → 90%. The twenty-input routes differ in direction and terrain, and the percentage display is discretized; no universal cost law is inferred. Cargo separation and zinc pickup quantity/persistence remain supported. See [corrections_87.csv](../data/corrections_87.csv) for 13 specific frame-level amendments and source digests. The prior findings text remains historical, visibly qualified by a correction notice.

## Validation

Three runs, 475 capture records, 475 matching digests, 972 logged input attempts, no missing captures or mismatches. All references in the new measurement and correction tables point to actual archived observations. A digest verifies evidence preservation, not a visual interpretation or general causal claim. Future tests should use a known visible contact, a distinct crew or biological observation, and a reproducibly damaged ship for an actual repair trial rather than repeat the same controls.
