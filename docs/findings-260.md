# Journal 260 — Matched defense, small-order trade and exploration

Six independent gameplay histories and five fresh normal-save reopenings. Observations refer to numbered captures in the private evidence; public CSVs provide independently verified checksums, not images or input sequences.

## Matched shield trial

R005 and R006 started from the same byte-verified checkpoint and common displayed energy 11.40, cargo 12%, undamaged, unarmed, shields down, sector (123,107) (f30/42). R006 raised shields (f45); R005 used a passive control interval. Subsequent attempted movement and menu timing were matched. At f85 both displayed date 07.01, same sector and comparable local view, with energy 11.40 for the control, 11.30 for the raised-shield branch. No damage or weapon use.

After a further stationary interval including passive captures, fresh status f91 showed date 07.07 and energy 11.40 vs 10.70; the raised branch's cargo display changed from 12% to 11%. Capture timestamps span 214.19 and 214.35 seconds from f85 to f91 respectively (includes intervening idle and menu input, not just the programmed capture waits). Energy change over this window was zero at display resolution vs -0.60. The total paired difference was 0.70 at f91. Save reopenings R010/R011 f30 reproduced displayed statuses. This supports continuing shield-associated expenditure in this matched trial, not a universal rate, exact internal time/position, isolated activation cost or combat result.

## Fractional titanium trade

R003 f40: starting balance 32,749 MU, titanium zero, fuel 13.4, purchase rate 480 MU per volume. At f46 a requested 0.05 volume was visible; f51 showed no cash/inventory change and no explicit rejection, so rounding or minimum policy is unresolved. Actual 0.1 purchase f59 increased inventory to 0.1 and reduced cash by 48 MU. Sale quote 240 MU/volume f68; after correcting a selection error and selling the entire 0.1 f93, cash increased by 24 MU (32,725), fuel unchanged. Net loss 24 MU, half initial debit. R009 f45 confirmed zero titanium, fuel 13.4 and cash 32,725. Contrast with the earlier equal-price fuel roundtrip, not an inferred rule for every commodity.

## Sample logistics

R002 f35: actual cargo 4.7 cobalt, fuel 14.9 at the landing site (23S,105E). Ascent completed f65; aborted subsequent landing selection f72. Chart request refused while not in hyperspace (f96); no route or destination was actually reached. Fresh manifest f142 confirmed retained 4.7 cobalt and 14.8 fuel, quoted 80 MU/volume. Fresh status f122 undamaged, cargo 19%, inactive defenses, energy 14.80. R008 f35 independently verified inventory/condition. Quoted gross 376 MU is not realized proceeds. Preserve limited-reserve orbital checkpoint; no speculative departure or delivery claim.

## Exploration and contact

R001 f47 and f53 chart previews from (144,106): candidate (143,110), distance 4, fuel estimate 1; candidate (146,113), distance 7, fuel estimate 3. Neither preview was the actual route. Separate maneuver reached (145,107), where fresh stellar display f73 identified class F, ecosphere 4–6, slightly unstable. Six motion indications f85 did not establish contact: attempted hail f117 found no recipient. Fresh status f143 energy24.40, cargo24%, undamaged, compared with start energy24.80. R007 f29 verified the saved endpoint.

R004 f57 left an earlier verified orbit (143,115). Despite apparent overlap with planetary disk at f105 after directed maneuvers, landing request f153 indicated no orbit, and sensor attempt f186 found no target. This is a bounded unsuccessful approach, not proof that any particular orbit is impossible. Fresh status f194 energy20.30 and cargo20%, no damage. Earlier scan visible at boot was not a fresh observation. No new planet analysis or landing; earlier successful checkpoint remains preferable.

## Limitations and next steps

Observations describe displayed values and actual completed or explicitly unsuccessful interactions, not source code, implementation specification or exhaustive game rules. Next prioritize diverse contact, crew field outcomes and practical exploration/repair, safely routing a retained mineral sample only if reserve is adequate. Avoid repeating completed paired defense or small-volume trades without new controlled questions.
