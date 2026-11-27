# Pre-ignition modeling of electrically controlled solid propellants

How does electrode geometry change the way an electrically controlled solid propellant (ECSP) heats before a flame is visible? This project models the current and temperature fields in the solid and records when the first region meets the criterion for **decomposition onset**. The calculation couples ion transport and reactions at the electrodes with heat transfer and chemical decomposition in the material.

## Research questions

- How do changes in electrode spacing or inclination affect the distribution of current and temperature before onset?
- When comparing two layouts, how much of the difference persists after matching their electrode contact areas?
- Which predictions can be checked against measurements, and which depend on material properties taken from the literature?

The parameter studies and the catalogue of 148 fixed geometries use the same pre-ignition model. They differ in how they construct the geometries and choose a reference for comparison. The current studies evaluate predefined cases. Historical reports also describe designs selected by NSGA-II, a multi-objective evolutionary algorithm.

## Reading the repository

| Start here | What it contains |
| --- | --- |
| [Study guide](docs/STUDY_GUIDE.md) | The comparisons, the meaning of a reported onset, and how to read a paired result. |
| [Python model](python/ecsp_preflame/) | The reference implementation and the code that evaluates each case. |
| [C++ and CUDA implementation](cpp/preflame_cpp_cuda/) | The compiled implementation. Its [Python interface](python/ecsp_cpp_cuda/) handles builds and data exchange. |
| [Tests](tests/) | Checks for geometry, study inputs, and reporting. The [model test suite](python/tests/) covers numerical and software behavior. |

## Interpreting the evidence

The default configuration carries the label `literature_nominal_uncalibrated`. It combines published measurements with nominal assumptions. Quantitative predictions for a particular sample require calibration and comparison with independent measurements. The archived test reports document software checks for specific versions.
