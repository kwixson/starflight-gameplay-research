# Journal 132 — Trade aggregation, crew vacancy recovery, eastward transit

Observed in separate DOS gameplay branches on 20 December 2026 Michigan time (21 December UTC). Frame references correspond to the capture inventory. Seven independent emulator boots, including three fresh normal-save verifiers. Findings are observations and measured samples, not a general implementation specification.

## Trade: a visit's net balance appears as one bank line

A controlled visit began at 9,022 MU. Four operations were confirmed by changes in inventory and balance (J132-R003 f9, f18, f25, f42, f53, f73):

| Operation | Amount (m³) | Displayed unit quote (MU/m³) | Calculated account change (MU) | Balance (MU) |
|---|---:|---:|---:|---:|
| Titanium purchase | 4.0 | 480 | −1,920 | 7,102 |
| Promethium purchase | 0.5 | 600 | −300 | 6,802 |
| Molybdenum purchase | 1.2 | 320 | −384 | 6,418 |
| Molybdenum partial sale | 0.2 | 160 | +32 | 6,450 |

Molybdenum remaining 1.0 m³; net account decrease 2,572 MU. On leaving the depot and inspecting the bank, the final trade-depot ledger entry was a debit of 2,572 MU, consistent with aggregation of those four operations (R003 f86). Fresh reload preserved this balance and entry (R005 f6); inventory was not re-inspected after reboot. This supports aggregation in this visit, not a universal rule about multiple visits or date boundaries.

## Crew: inspect and recover one vacancy

Initially six filled roles, three distinct crew (J132-R002 f124). Engineering transferred away from the synthetic crew member, leaving that member only in navigation (f133). Deleting that personnel file and re-opening assignment showed exactly one blank role — navigation — while five others remained (f166, f185). This directly resolves the previously uninspected vacancy in the analogous Journal 131 trial. Navigation reassigned to the remaining captain; deleted staff file visibly empty (f189, f191). Further assignment restored six roles using two staff (f196). Boarding completed preflight, with new navigator label confirmed (f220, f230). Fresh save reload preserved that active navigator and completed preflight with no damage, energy 13.40, cargo 14% (R007 f6). Full roster was not re-opened after restart; no launch or performance comparison inferred.

## Navigation: bounded eastbound samples and map estimates

J132-R004 f6 to f42: sector (145,107) to (161,107); displayed energy 26.14 to 19.02, cargo 26% to 19%, no damage. Several intermediate samples showed apparent display lag; no per-step energy formula inferred. At the destination, the map was consulted for several alternative cursor positions; values in the measurements table are displayed estimates, not completed route costs (f46, f51, f55, f58). On leaving the map energy 18.30; independent reload at (161,107) showed 18.24 and no damage (R006 f6). No new contact identity or communication was confirmed.

## Bounded orbital follow-up

J132-R001 f6 began at a cached orbit 2 in system (129,123). Left the orbit and attempted a distinct local approach; an invitation was seen but confirmation did not establish another orbit (f18–81). At f90 displayed energy remained 17.40, cargo 17%, no damage. No new world scan was obtained. This outcome is a bounded failed objective; it does not establish that the approach is impossible, a general fuel rule, or a marker-identification algorithm. Original starting state remains available privately.

## Scope and next research

Prefer positive survey/resource cues, controlled performance and actual communication tests at reachable locations; no repeated deletion or unresolved marker-search trials without new purpose. Public inventories contain only metadata/checksums and original observations. Failed objectives and input-attempt counts are retained; no screenshots, raw inputs, game content or save binaries distributed. See [incremental data](incremental-data.md) and the [machine-readable manifest](../data/manifest.json) for joins and interpretation.
