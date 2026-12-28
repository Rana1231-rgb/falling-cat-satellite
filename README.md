# The falling cat satellite: residual spacecraft rotation after a two-joint reach with a flexible payload

Can a satellite turn like a falling cat even when its robotic arm retraces its path? A falling cat turns by changing its shape. On a free-floating satellite, the arm can retrace its joint angles while the beam it carries bends differently on the return stroke.

The timing grid cut worst pointing error in training by 15.8% compared with simple rounding. On 16 fresh cases its worst error was 20.0% higher. This makes rounding a useful reference for further testing.

**[Explore the interactive model](https://rana1231-rgb.github.io/falling-cat-satellite/)**

[![](docs/preview.gif)](https://rana1231-rgb.github.io/falling-cat-satellite/)

[Open the model](https://rana1231-rgb.github.io/falling-cat-satellite/) · [Paper](paper/paper.pdf)

**Sarah Irfan** · Computational mechanics · December 2026 · v1.2.0

Use **Home outline** to compare against the initial pose. Drag either spacecraft to rotate both views. Try **1s**, **Peak A**, **Peak B** and **4s stop**. Switch to the rigid payload. Scrub through the hold and magnify the second heading trace. The animation above skips from 5s to 16s. Download the showcase and open `docs/index.html` offline. The viewer includes all 961 frames per run and needs no server.

## What survives the return?

The sequential arm reverses its joint path. A rigid payload returns the bus to zero within numerical precision. The flexible beam bends differently on the return, leaving the bus 0.019152° clockwise at 16s. The motors finish at 4s, when the bus is still turning clockwise at 2.488°/s.

| 4s schedule | Peak tip at 60Hz (mm) | Heading at 4s (°) | Max absolute heading 4–16s (°) | Heading at 16s (°) | Rigid at 16s (°) |
|---|---:|---:|---:|---:|---:|
| Sequential | 66.92 | +0.295549 | 0.295549 | −0.019152 | ≈0 |
| Second strict retrace | 81.86 | +0.306107 | 0.306107 | −0.018557 | ≈0 |
| Nominal overlap | 34.59 | −0.00000077 | 0.000667 | ≈0 | +0.005643 |
| Rounded fit | 34.64 | +0.001937 | 0.002270 | +0.000922 | +0.006566 |

Each joint moves 35° out and back. Positive heading is anticlockwise. The tip coordinate measures transverse displacement from the gripper axis. The main solver takes 960 steps/s and splits steps at motor events. At 1,920 steps and samples per second the first and nominal peaks are 66.9187 and 34.6026mm. Sampling matters even at two decimal places.

Peak times differ. The sequential tip peaks at frame 113 (1.88s) and the nominal tip at frame 149 (2.48s). Use Peak A and Peak B to inspect each event. Hold peak measures the largest absolute heading relative to home. The sequential bus also moves as much as 0.314701° away from its 16s heading during the hold.

Overlap changes the path, speed and acceleration. Peak acceleration falls from 202.07 to 71.40°/s². The comparison cannot isolate acceleration from the path change. The rigid overlap turns +0.005643°. The flexible response on that path almost offsets it. Both main schedules swing through more than 51° in absolute heading. The nominal bus continues to wobble despite a near-zero endpoint. The exact sign at motor stop changes under refinement.

## Does rounding improve performance under uncertainty?

Five candidate timings were screened on eight combinations of elbow start error (±10ms), stiffness (±10%) and damping time (±20%). The lowest worst hold heading selected (0.19, 0.09, 1.68)s. In 12 separate tests the worst hold was **0.020019°** for that schedule, **0.019646°** for the nominal fit and **0.336705°** for sequential commands at 480 steps/s. A start 1ms late alone left the nominal bus at −0.000370° at 16s. These scenarios cannot establish achievable tolerance, general superiority or a probability of failure.

Both overlaps beat the sequential hold peak in all 12 paired cases. The rounded fit beat the nominal overlap in just 3 of 12 (cases 2, 3 and 10). In case 3 the elbow starts 4ms late, stiffness falls 8% and damping time falls 15%. Nominal heading changes from −0.019646° at motor stop to −0.001546° at 16s. Quoting only the endpoint would conceal the peak.

The inputs are assumed. Tracking error, torque limits, flexible joints, uncertain damping, out-of-plane motion or external torque could change the comparison. No flight or bench data were used. See the [paper](paper/paper.pdf) for derivations, convergence and input assumptions.

## Does a local timing search help?

In the viewer open **Tests → Timing search**. The earlier five-candidate winner coincides with simple 10ms rounding. We compared it with the best of 45 neighbouring commands on the same eight training corners. Minimising worst absolute heading during the hold selected (200, 100, 1670)ms. The last coordinate lies at the lower search boundary.

| Schedule | Worst training (°) | Fresh median (°) | Fresh worst (°) | Fresh worst bend (mm) |
|---|---:|---:|---:|---:|
| Sequential | — | 0.289612 | 0.342361 | 81.44 |
| Nominal | 0.029820 | 0.008137 | 0.017275 | 39.93 |
| Simple rounding | 0.027630 | 0.009944 | 0.015127 | 39.98 |
| Grid choice | 0.023266 | 0.011891 | 0.018149 | 40.15 |

The grid choice lowered the worst training error by 15.8% relative to rounding. Its worst error on 16 fresh combinations was 20.0% higher. It beat simple rounding in 4 of 16 individual cases. Nominal timing gave the lowest median. The selection criterion and the operating conditions both matter.

Experimental design fixes the grid, seed and 16 stratified combinations. Each input takes all 16 bin midpoints once in a separately permuted order. The earlier 12 cases were excluded. Results store the 45 training rows plus the full precision comparator as the final row. Indices are zero-based. Training used 240 steps/s and four terms. Rechecks used 480 steps/s and eight terms. The table gives fresh results at 960 steps/s with eight terms. Tip displacement is sampled at 60Hz throughout. These are assumed cases with no assigned probabilities.

## Which modes matter?

Select **Tests → Damping**. Releasing the platform with its joints held changes the first two calculated natural frequencies from 0.983 and 6.161Hz to 1.632 and 6.838Hz. Under the assumed Kelvin–Voigt law the second free mode has a damping ratio of 1.074. At 40ms damping time that ratio falls to 0.859. These are local linear predictions at the home pose.

The alternative matrix matches the first free mode at home and assigns that damping ratio to the other home modes. With the nominal timing, the unperturbed hold peak changes from 2.403 to 2.395 arcseconds, while the signed final heading shifts from effectively zero to +0.059 arcseconds. No damping law has been fitted to measurements. The comparison does not cover combined changes in law and timing error.

## Proposed physical tests

The study is numerical. Section 11 of the [paper](paper/paper.pdf) proposes measuring static compliance and free decay on a fixed cantilever, then testing heading recovery on a platform free to translate and rotate. No physical test results are included.

The computational implementation is available to academic researchers upon reasonable request.
