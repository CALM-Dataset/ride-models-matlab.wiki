Three checks, from narrow to broad: the code against an independent implementation, the code against the CALM study it was built for, and the model against a real car.

## Against an independent implementation

`data/models/<model>/reference` holds three drives per model, computed by a separate Python implementation of the same equations: a 6 cm bump at 6 m/s, a speed change over a 5 cm bump, and two bumps at changing speed. The tests replay them and compare every step.

| | Body heave | Wheels | Pitch | `a_w` |
| --- | --- | --- | --- | --- |
| Quarter-car | 2.3e-16 | 1.1e-15 | | 1.6e-13 |
| Half-car | 8.0e-16 | | 6.7e-16 | 1.4e-13 |

Largest difference relative to the signal peak, on R2025b. The tolerances are 1e-6 for the signals and 2 % for `a_w`. The Simulink blocks match the same runs to 1e-13 to 7e-12.

This shows the MATLAB code, the Simulink blocks and the Python code compute the same thing. It does not show that the equations describe a real car.

## Against the CALM study

The CALM Python environment exported, for 1012 drives (constant speed, MPC and RL on 540 synthetic drives; human, constant, MPC and RL on 472 measured-road drives), the speed and body acceleration at every step. `examples/paper/replay_calm_profiles.m` drives the half-car with those speeds.

| | Synthetic roads | Measured roads |
| --- | --- | --- |
| Largest step difference in body acceleration | 0.31 % (median 0.018 %) | 2.9 % (median 0.011 %) |
| `a_w` against the exported acceleration | max 1.8e-4 | max 3.2e-3 |

The exported numbers are rounded, which limits how close the replay can get. The synthetic roads are rebuilt from this package's catalog, so this also confirms the catalog matches the study.

## Against the real car

The CALM recordings hold, for each drive, the car's pose, the road under each wheel and the raw IMU. `examples/validation/run_real_data.m` replays the recorded speed over the scenario road and compares `a_w` of the model with `a_w` of the IMU's vertical axis. The recordings are gated research data; the scripts read them in place from paths you set in `examples/validation/paths.json` (copy `paths.example.json`).

The roads are split by `split.yaml` of CALM-Scenarios. The names under `eval:` (14 roads) are the held-out roads, which the RL policy never saw. The name under `exclude:` (`augsburg_sb06`, the same bump as the evaluation road `augsburg_sb13`) is left out. All other roads are training roads. Roads flagged low confidence are reported on their own and left out of the main comparison. That leaves 90 training roads and 14 held-out roads. `ride.validation.find_scenarios` reads the split and gives every road `train`, `eval` or `excluded`.

The error of a road is e = (`a_w` simulated - `a_w` measured) / `a_w` measured. `run_real_data.m` compares these variants:

| Variant | What it is |
| --- | --- |
| Half-car, calibrated | the default half-car, scenario road shifted by `meta.trim.offset_m` |
| Half-car, nominal suspension | the same without the calibration |
| Quarter-car | the quarter-car on the same road |

It reports the median of abs(e), the median of e, the share of roads within 30 % and the Spearman rank correlation, for all usable roads and for the training, held-out, Germany, Italy and low-confidence groups. Run it to get the numbers for the version of the data you have.

The scenario roads are trimmed around the bump, and `meta.trim.offset_m` says by how much. The road has to be shifted by that offset to line up with the recorded drive, so the script applies it. The variant `study` replays the road without the shift, as the original CALM replay did.

`check_calibration.m` runs a grid of spring and damper factors on the same training and held-out roads. It shows how much the error changes with neighbouring settings. The parameters are left as they are.

How to read the comparison:

- Compare the held-out roads with the training roads. A model that fits only the training roads would do worse on the held-out ones.
- The median of e shows bias. The median of abs(e) shows the typical error of one road.
- The rank correlation shows how well the model orders roads by comfort. Comparing speed profiles on the same road is safer than comparing roads.
- The model is a planar model with a body mode and a wheel mode. Use it for weighted comfort, not for spectra or peaks above the body mode.

## Invariants

The other tests check things any correct implementation must do: a car on a flat road does not move, a taller bump gives a higher `a_w`, a sampled road rides like the bump it came from, the Wk filter matches the ISO 2631-1 table within 0.1 dB, metrics stop at the end of the road, every profile type gives the speeds it promises, and anything registered at run time works in `ride.run`.

## Limits

- The models are planar: no roll, no left-right difference, no seat, and the tyre never leaves the road.
- One vehicle. The half-car suspension is calibrated (springs 1.06, dampers 0.16 times nominal); the quarter-car is not.
- Measured roads are interpolated between samples 5 cm apart, so very short features are smoothed.
- Outputs are sampled at 50 Hz, so content above 25 Hz is aliased. Short potholes at high speed are affected.
- `a_w` covers the whole trip, lead-in included. Compare runs on the same road.
- The speed is prescribed. There is no tyre slip or driveline; acceleration only enters through the half-car's load transfer.
- Tested on R2025b with Simulink and the Signal Processing Toolbox. Without the toolbox `a_w` differs slightly.
