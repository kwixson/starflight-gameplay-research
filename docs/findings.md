# Findings by research phase

The source identifiers refer to private observational records indexed in this repository. They are not a reconstruction of the original game's narrative, content or level design. See the methods before interpreting comparisons.

## Early expedition, crew and economy (J02–29)

- The original DOS display-mode and launch sequence were observed and a mining round trip established. The first zinc run returned 9 units and realized 1,260 MU, with a separate 4 MU interest entry (J03–04). A transfer message alone was not treated as proof until inspected in ship cargo and later sold.
- Science analysis consumed the previously acquired sensor reading; the visible sensor panel was not a reliable indicator of whether that reading remained available (J05).
- Emergency rescue returned a ship to base with substantial towing charges; ordinary navigation and rescue were distinct (J06–08). Multiple planet evaluations included both accepted and rejected cases. Atmosphere and water influenced decisions in the logged examples, not merely position in a stellar habitable band.
- Early alien contact records demonstrated branching replies, reconnaissance and information exchange (J09–11), biological specimen recovery (J12), and persistent recorded messages playable after a cold restart (J13–16). A fatal high-gravity descent highlighted the need to distinguish a visible planet's ordinal position from its actual orbit number (J14–15). Claims made by speakers were not established facts merely because they appeared in dialogue.
- Mining and returning after travel demonstrated that an emptied resource site could remain empty during a revisit, but permanent depletion was unproven (J17–24). A surface locator can indicate a lost ship even when boarding remains possible (J21). J24 expedition brought back 27.1 units of mixed minerals, listed at 4,276 MU total, before sale.
- Sale proceeds and fuel purchase were reconciled against bank records (J25). Scouting and fuel-budget branches (J26–29) contrasted predicted map cost with actual travel. J28 reached its planned distant system with 3.70 displayed fuel and no visible damage, demonstrating a route was feasible but not a safe round trip.

## Contact, posture and controlled dialogue studies (J30–42)

Late hails in an active hostile encounter may fail before a reply can be transmitted. A visible outgoing greeting does not imply contact succeeded. Multiple starting conditions were recorded: attempted hail before a scanner alert, active player-initiated greeting, and an unsolicited contact to which the player responds. These conditions cannot be collapsed into one probability.

J32–36 discovered that in a hostile contact, a repeated sequence of incoming messages occurred even when questions changed order, were repeated, or were omitted entirely. J33 explicitly corrected an earlier interpretation attributing a particular speech to the preceding selected question. J37–41 examined posture: a hostile response preceded loss in one qualifying run and friendly and submissive responses preceded survival in others, but position, timing and prior encounter state remained confounded. J42 used a surviving checkpoint for planetary analysis and descent without first leaving orbit. These studies establish possible outcomes, not universal dialogue scripts.

## Planetary traversal, recovery and time (J43–57)

At a low-efficiency landing site, 120 horizontal moves reduced displayed rover energy from 100% to 33%; boarding and redeploying restored full rover energy (J43). Isolation of the cost to ship reserves remained unresolved. Polar expeditions and a medical recovery sequence were subsequently studied (J44–47).

J48–52 compared normal in-game training, active medical treatment, and untreated recovery. The strongest matched observations indicated faster recovery with higher displayed medical skill and approximately double vitality gain when treated in the studied conditions. In one fixed comparison (J50), untreated/treated gains were 3/6 at skill 30 and 10/20 at skill 200. Intermediate skill trials (J51–52) supported a gradual change in the intervals between observed increases.

J53–57 tested capture frequency and repeated examination as separate interventions. Holding a crew selection prompt open stopped visible simulation advancement during the sampled interval, while resting on the command list let it advance (J55). Cargo and other modal screens also stopped observed advancement under test (J56–57), whereas ordinary bridge and officer command screens continued. Host-clock timing is not simulation time. No conclusion about exact internal timing constants is warranted.

## Sensor and targeting experiments (J58–66)

J58 compared scan freshness with display persistence. A negative result and a positive scan retained their availability across save/reload before analysis. Analysis generally used the most recent unconsumed scan; the old displayed panel was insufficient evidence for a valid new reading.

J59–65 varied the reticle relative to visible objects, using separate restarts or paused copies, and used image comparisons to classify successful/failed readings. The usable scan region could extend well outside visible sprite pixels; thresholds changed with target location and some matched points contradicted a simple universal screen-space rectangle. J66 included matching silhouettes at different vertical positions rather than confusing silhouette changes with vertical displacement. Target motion or the rendering pose remained potential confounds. This research demonstrates why hit testing should not be inferred from a single captured sprite or from an old sensor panel.

## Surface objects, ship components, trade and alien encounters (J67–80)

- J67–68 showed different outcomes for passive hostile encounters, successful dialogue, rescue/defense attempts, and a safe landing, followed by surface sensor and object collection. J69 reconciled the zinc sale and inspected artefact reports; a report's claimed function was not treated as experimentally proven.
- J70 equipment purchase changed mass and acceleration; deploying shields and arming were separate from merely having installed components. Both shielded and unshielded combat outcomes were observed, and a firing attempt was not counted as a hit without visible evidence.
- J71 compared the presence and absence of an artifact while holding crew and other equipment constant as far as practical. Already readable dialogue was pixel-identical across matched snippets. That negative result does not disprove a use in other encounters.
- J72 confirmed unaided docking. J73–74 compared colony recommendation penalties and returns with biological specimens and information. Conclusions are limited to sampled worlds and specimens.
- J75–76 trained a communicator and tested a related encounter. Higher display skill was associated with more interpretable speech; dates and exact encounters differed. Precise-coordinate descent on an excessively high-gravity planet still failed.
- J77 established a separate safe landing and accepted colony evaluation worth 40,000 MU while also incurring 88,200 MU of towing debt on the disposable comparison history.
- J78 found mineral deposits not necessarily mentioned in the orbital lithosphere list. Terrain, site and officer skill varied together. J79 confirmed ordinary mining return, partial sales, clamping an excessive quantity request, and a fuel buy/sell round trip without an observed spread. A nominal training limit displayed as zero did not prevent a tested additional skill gain; this is a bounded observed exception, not evidence that training is unlimited.
- J80 compared environmental damage/protection on separate histories and a same-save artifact-removal control. This was a specific trial, not proof of universal protection in all hazards.

## Extended missions and contact persistence (J81–83)

J81 independently outfitted two high-communication ships with different engine classes. The class-1 and class-2 routes to a common destination showed different total fuel losses, including route differences. The cost and acceleration changes were directly visible, but the travel comparison did not isolate a fuel-economy formula.

J82 discovered a location-specific recorded message and confirmed that storing it enabled shipboard playback and persistence. The three planetary orbital indices were not consecutive. Two distinct branches were evaluated, yielding one rejected and one accepted colony recommendation. Their emergency rescue charges differed in the same system (96,000 vs 80,000 MU); different engine class and departure state prevent treating this as a single-variable test. A limited expedition on a mineral-bearing world failed to find a deposit; this is not evidence of zero planet-wide minerals.

J83 observed multiple tones of outgoing greeting and a change of tone after changing posture during contact. The other party still refused the same question in the sample, despite altered outgoing phrasing. A separate more successful exchange demonstrated useful topic selection and repeat-topic variation. An later encounter after an intervening save/reload and planetary survey addressed the player as previously recognized, with information access available immediately. This strongly supports persistent relationship state, without determining the exact internal variables.

The most recent Class 2 expedition completed a multi-system round trip, alien contacts, surface descent/ascent, and unaided docking: 31.30 departure fuel, 5.4 fuel in refreshed cargo on return, no towing, unchanged 28 MU bank balance. This was safe in that history but expensive in fuel and yielded no new trade cargo. The recovered checkpoint was independently reloaded. Another species, alternate geological terrain and purposeful economic/crew experiments are sensible next directions.

## Personnel and station transactions (J84)

Nineteen Engineering training sessions at 300 MU each changed the tested human officer's displayed Engineering from 30 to 200 and debited exactly 5,700 MU. An immediate retry produced a maximum-level notice, and an independent fresh reload restored Engineering 200 with the other displayed attributes unchanged. This establishes the displayed ceiling for that officer and skill state, not a universal rule for every skill; the earlier Science edge case remains distinct.

Four class-1 component buy-and-immediate-resale trials produced observed returns of 3,800/4,000 MU for shielding, 1,400/1,500 for armor, 11,400/12,000 for the missile launcher and 7,600/8,000 for the laser cannon. Intact cargo pods were quoted and transacted at 500 MU in both directions. All higher-class buy quotes are retained in the measurements table. These are same-visit prices; damaged equipment, repairs and later-date resale remain untested.

The cargo sequence also exposed short-lived transition frames in which the balance and displayed count did not update simultaneously. Stable frames before and after each transaction reconciled correctly. Two earlier event rows in that run pointed to PNG filenames later reused by the recorder; their recorded digests do not match the later files at those names. They remain explicit validation exceptions and are not the sole support for any published finding.


## Surface attack and protective-cargo comparison (J85)

At a green, vegetated site with rain, high heat, strong gravity and mixed ocean/rock/dirt terrain, a nearby radial lifeform repeatedly attacked an unprotected surface party. Stable vitality states fell from 100% through 91, 76, 61, 50, 41 and 28 to 0; one explicit miss was also recorded. The last transition is a lower bound on damage because the display cannot show overkill. The vehicle interface remained visible at 0% during the final samples.

A related landed checkpoint at the same displayed date and coordinate carried the previously studied flat device. Every visible attack outcome in that run was a miss and vitality remained 100% through the final sample. This is a strong association, not isolated causation: cargo, vehicle efficiency and saved-state history were not perfectly matched. A scan attempt was interrupted before a complete species report, so no scan result is claimed.

The surface icon legend exposed 28 visible categories when its elevation scale is counted once. In the protected branch, ten eastward movement inputs changed vehicle energy from 99% to 96% and ship distance from 1 km to 10 km; three westward inputs changed them to 95% and 7 km. No deposit or cargo was collected. A separate attempt to choose a second global landing coordinate did not reach descent and remains an explicitly failed trial.

## Limits and follow-up

This record is a collection of observations, not exhaustive coverage or a facsimile design. Timing, prior save history, player skill values, equipment, encounter location, and selection state can all affect outcomes. Where experiments were not isolated, comparisons remain associative. Retain disconfirming cases and validation failures; never silently replace earlier conclusions. Repeat tests, append corrections and state whether verified by a new reload or merely observed.

