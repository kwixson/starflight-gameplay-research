# Journal 161 — Trade quantity bounds, bank access and orbital approach

2026-12-22. Independent observation of two live-play branches and two matched-pair reboot checks. All 245 captured frames matched their recorded digests, with no new exceptions. References use the run and frame identifiers in the public indexes.

## Two trade bounds, cash reconciliation

J161-R001 began with 50.0 cubic meters of cargo: 1.0 aluminum, 31.6 titanium and 17.4 fuel, and 10,100 MU (frame 6). The titanium sale limit displayed 31.6 cubic meters (frame 11). An attempted entry of 32.0 (frame 12) resulted in 17,684 MU and subsequently zero titanium held (frame 22). The credit of 7,584 exactly matches the initial quantity times the sell quote of 240 MU per cubic meter. The titanium buy quote was 480, but no purchase at that quote was attempted.

Fuel cost 1,000 MU per cubic meter. After the sale, available funds corresponded to 17.684 cubic meters before volume precision, less than the cargo space freed by the sale. The buy prompt displayed 17.6 (frame 32). Attempted entry of 20.0 (frame 33) produced a fuel inventory of 35.0 instead of 17.4, and a remaining balance of 84 MU (frame 37). That is a purchase of 17.6, for a debit of 17,600. Final inventory was 36.0 cubic meters (frame 43), with 14.0 free if the initial 50-unit capacity was unchanged. The net cash change was −10,016 MU.

Both over-limit trial outcomes respected their displayed bounds, without a distinct refusal observed. These are effective normalizations, not evidence of the underlying implementation: parser behavior versus later clamping is unresolved, and recorded input attempts do not independently establish all accepted characters. No inference about unrelated transaction types is made.

The healthy station branch accessed the bank after leaving the depot (R001 frames 51, 60, 66). Its displayed 84 MU matched the depot balance; a 12% rate was displayed, with period not established. No corresponding new entries were confirmed in the bounded review of visible ledger rows; this is not evidence that the ledger omitted them. A normal save reopened directly to the bank with the same balance (R003 frame 6). This contrasts with J160's failed station interior attempts following emergency retrieval but does not establish the cause.

## Bounded local-space survey

J161-R002 frame 6 confirmed the prior frozen orbit at system 157×98, orbit 6, gravity 3.70 G, cargo 12%, and energy 12.60 before movement. Frame 22 captured the departure into local system space, with stellar class M and ecosphere indices 1–3. The trial used coarse and fine positional approaches. Frame 46 showed an orbit invitation together with an out-of-range report; the report persisted across later frames even as relative marker positions changed (frames 59, 74, 92, 104). No new orbit was confirmed by frame 120; no new classification, landing, or mineral measurement followed. This bounded unsuccessful approach does not show that other orbits are inaccessible. A normal save independently reopened to the same local view and coordinates (R004 frame 6); remaining energy was not measured.

## Methods and limits

These are original measurements and limited observational comparisons. Calculations and attempted inputs are explicitly qualified in the measurement table. The capture index records timestamps, dimensions, checksum and number of attempted inputs, not the images or raw input codes. No proprietary game contents are distributed.
