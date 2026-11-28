# Study guide

## What the model predicts

An electrically controlled solid propellant can carry current before any flame is visible. The pre-ignition model follows the electrical, thermal, and chemical changes in the condensed material during that interval. Current flow generates heat. As that heat spreads through the material, the local temperature changes the modeled decomposition rate. The code tracks the progress of decomposition alongside temperature. The default model uses published data and nominal assumptions and has not been calibrated to a specific sample. 

The reported onset time is the first time the model's criterion is satisfied. An experimental ignition delay can instead refer to the first visible light in a video. Comparing those times requires an explicit definition of the observed event. The current pre-ignition solver does not predict the motion of a gas-phase flame.

## What the studies compare

| Study | Comparison |
| --- | --- |
| Straight electrodes | Eight predefined cases examine how electrode dimensions and spacing affect the simulated fields. |
| Inclined electrodes | The square-domain study changes inclination while holding contact area and the central gap fixed. A companion study examines inclination and width in a rectangular domain. |
| Central gap | The end gaps stay fixed while the gap at the center changes. |
| Segmented electrodes | A segmented layout is compared with a continuous reference. |
| Paired catalogue | Each of 148 fixed geometries is paired with a staggered reference matched by contact area. |

The study families share a common evaluator. The catalogue consists of 143 stored geometries and five generated geometries. The historical NSGA-II studies selected candidates from an evolving population. In a paired catalogue result, “selected design” refers to the candidate, and the staggered layout serves as its reference.

## How to read a result

A pair can yield a valid comparison even if neither case reaches onset within the simulated interval. In that case an onset-time ratio is undefined. The reporting code uses a null value rather than assigning a time to an event that was never observed. Thermal and current-distribution comparisons have their own metrics.

The archived E114 example illustrates this distinction. Its recorded candidate-to-reference ratios are approximately 0.713 for peak temperature rise and 0.231 for the current-congestion metric. Neither member of the pair reached onset, so both ignition ratios are null. The regression test combines those recorded scalars with synthetic context to check the reporting logic. It does not supply an independent simulation or experimental measurement.

## Simulation outputs and experimental records

In the straight-electrode study, the experiment schedule records trials separately from simulated cases. An unfinished trial is counted as pending. A trial excluded from the analysis needs a recorded reason. A completed trial with no visible ignition during its observation window is a valid observation with no measured ignition delay. These distinctions matter when comparing a summary table with simulated onset times.

The parameter study uses a straight reference in its straight-electrode comparisons. The catalogue study uses an area-matched staggered reference for each pair. Ratios in a catalogue report describe one candidate relative to its own reference.

## Software and validation

The [Python evaluator](../python/ecsp_preflame/evaluator.py) assembles the configuration and evaluates each case. The [Python adapter](../python/ecsp_cpp_cuda/) connects it to the compiled CPU and CUDA implementations. Device names in file and configuration names describe an execution backend. Evidence of successful execution on a particular device comes from a test run on that hardware.

A report can provide three different kinds of evidence.

- **Software checks** exercise code paths, compare implementations, and check the reported outputs.
- **Calibration** uses measurements to estimate material or interface parameters for a particular sample.
- **Independent validation** compares predictions with measurements held out of calibration.

The [CPU validation script](../tools/validate_preflame_cpu.sh) checks Python compilation, shell-script syntax, and the Python test suites. The test reports in the repository correspond to the versions named in those reports.

Historical reports retain their original file names and schema keys. Where a validation log previously included the host workspace mount, paths now start at the corresponding directory within that workspace. Their test counts, outcomes, timings, and messages otherwise retain the recorded values.

[Korean project guide](PROJECT_GUIDE_KR.md) · [Project overview](../README.md)
