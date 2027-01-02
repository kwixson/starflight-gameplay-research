# Journal 308 · Can a stationary crew suffer injury?

**Yes.** A stationary rover kept 100% energy while crew vitality went from 85% to 59%. The display reported injuries during an electrical storm. Earlier observations had mixed movement with injury near a ruin (J306-R002 f163–175) or exposure with an attack (J289-R001 f41–85). Here the crew did not have to travel or approach a ruin to be hurt.

## Same orbital start, three separate landings

Each trial reopened the same checkpoint with treatment starting (f6) and began the field observations at 85% vitality and 100% energy (f69). All three selected the same planet and longitude, 13°W. The first two landed at 60°N and the third at 61°N (f51,66). The terrain differed even between the two matching coordinate labels. Weather and early injuries also diverged before the planned maneuver. These are comparisons of observed outcomes, insufficient to estimate how driving affects injury risk.

| J308 run | Rover activity | Field observations | Final vitality and energy, f177 |
|---|---|---|---|
| R001 | Parked first, drove in clear conditions | Injury before the first movement command, 85% to 73% (f69–71). No further drop during the drive (f108–128). | 74%, 96% |
| R002 | Entered movement mode but stayed still | 85%, 82%, 79%, 76%, 64%, 65%, 59% (f69,71,87,128,130,132,158). | 59%, 100% |
| R003 | Drove during a thunderstorm, then stopped | 85% to 73% with injury reported (f85,96–97), then 74% in rain (f133). | 74%, 92% |

In R002 the entire local terrain view remained identical across 109 samples (f69–177). Two menu actions selected movement (f83–84). No directional driving attempts followed. An electrical storm was reported at f126, an injury at f127 and vitality fell from 79% to 76% to 64% by f130. A one-point rise at f132 preceded another injury notice at f157 and a six-point fall at f158. This was a net loss of 26 points, with 27 points of observed decreases and one of increase. Consecutive lower readings need not be distinct damage events. No attack notice was observed. Weather is a plausible contributor, but the injury mechanism and treatment effect remain open.

## Efficiency while stationary

With the R001 rover stationary and energy unchanged at 96%, efficiency fell from 43% in clear conditions to 32% in rain and 21% in a thunderstorm (f153,157,177). R002 showed 19% during an electrical storm, 29% in fog and 19% again during an electrical storm (f71,96,137). At f126 the initial electrical warning still coincided with 29%, so a single transition frame can be misleading. These associations do not establish a fixed multiplier.

## Timing and checks

The capture controller measured elapsed host time between releasing and requesting each pause, including input processing. Cumulative time from the end of f69 to f177 was 101.23, 101.19 and 101.22 seconds respectively. This excludes pauses for inspection and approximates exposure, without measuring game ticks. In roughly 20 seconds each, the R001 and R003 drives produced 20 and 19 changes in the cropped terrain view from 20 movement attempts apiece (f109–128 and f86–105). Energy fell four and eight points respectively. The different terrain, weather and accepted movement prevent assigning that difference to weather alone. View checks compare decoded RGB pixels in the same 288 × 248 interior region at each capture, excluding coordinate text and status.
