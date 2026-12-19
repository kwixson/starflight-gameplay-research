# Journal 86 findings

**Correction notice (Journal 87):** The historical narrative below is retained for provenance, but several readings were mistranscribed. Zinc was listed at 140, not 40; starting efficiency was 17%, not 67%; the control's energy was 100% → 95% → 90%, not a constant 100%. Both sampled 10-input legs and 20-input totals thus show equal displayed declines, and the claimed contrasting energy behavior is withdrawn. Ship distances/directions and the control longitude were also corrected. See the [explicit corrections](../data/corrections_87.csv) and [Journal 87 findings](findings-87.md) for authoritative amended interpretations. The cargo-separation and zinc-volume findings remain supported.

Journal 86 extends the surface-exploration evidence with a clean mineral-collection replay and a second terrain-vehicle control. These are descriptive observations, not a reconstruction of the original game's implementation.

## Cargo separation and persistence

At the zinc checkpoint, ship cargo already contained minerals, while the terrain vehicle displayed 0% cargo immediately after disembarkation. A second independently loaded checkpoint with different ship minerals also began at 0% vehicle cargo. This supports separation between ship-held minerals and the vehicle's displayed load in both sampled states.

A deposit reached by a controlled local traverse listed Zinc 9.0 with value 40. Pickup raised the vehicle cargo display to 18%. After returning and boarding, ship cargo displayed the zinc alongside the prior minerals. A normal save followed by an independent fresh reload reproduced Zinc 9.0 in ship cargo. The listed value has not yet been compared with an actual station sale transaction.

## Traversal comparison

In the zinc branch, vehicle energy began at 100%, displayed 95% after ten eastward movement inputs, and displayed 90% at the deposit after 20 total outbound inputs. In the comparison branch, energy remained visibly 100% after ten eastward and ten westward inputs, while ship distance changed from 0 km to 10 km and back to 0 km.

The routes differed in coordinate, visible weather and terrain, and displayed vehicle efficiency. The result therefore establishes a reproducible contrast between two sampled routes, not a universal energy-cost equation. Whole-percent display rounding may hide small consumption in the comparison branch.

## Validation qualification

The clean replay, independent reload, and cargo-control runs contain 146 capture rows, all matching their recorded SHA-256 digests. The earlier exploratory run contains six retained mismatches caused by filename reuse and an overlapping capture request. It also entered an unintended planet-log value and was not saved. No published measurement depends solely on those affected rows.

