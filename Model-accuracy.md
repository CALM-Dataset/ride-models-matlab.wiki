# Model accuracy

How accurate is the model? Three checks, from narrow to broad: the code against an independent implementation, the code against the CALM study it was built for, and the model against a real car.

```mermaid
flowchart LR
    PY["Python implementation<br/>data/models/&lt;model&gt;/reference"] -- "check 1" --> MA["MATLAB code<br/>Simulink blocks"]
    CA["CALM study export<br/>1012 drives"] -- "check 2<br/>replay_calm_profiles.m" --> MA
    IMU["CALM recordings<br/>raw IMU, 104 roads"] -- "check 3<br/>run_real_data.m" --> MA
```

## This implements

- `tests/models/test_*_reference.m`: replay of the reference drives (check 1).
- `examples/paper/replay_calm_profiles.m`: replay of the CALM exports (check 2).
- `examples/validation/run_real_data.m`, `check_calibration.m`, `ride.validation.*`: comparison with recorded drives (check 3).
- Invariant tests in `tests/core`.

## Inputs and outputs

Inputs: reference runs in `data/models/<model>/reference`, the CALM export, the gated recordings of CALM-Germany and CALM-Italy.

Outputs: the tables below.

## Agreement with an independent implementation

`data/models/<model>/reference` holds three drives per model, computed by a separate Python implementation of the same equations: a 6 cm bump at 6 m/s, a speed change over a 5 cm bump, and two bumps at changing speed. The tests replay them and compare every step.

| | Body heave | Wheels | Pitch | `a_w` |
| --- | --- | --- | --- | --- |
| Quarter-car | 2.3e-16 | 1.1e-15 | | 1.6e-13 |
| Half-car | 8.0e-16 | | 6.7e-16 | 1.4e-13 |

The code matches the Python implementation to within 2e-13 relative to the signal peak on R2025b (the table gives the largest difference per signal). The tolerances are 1e-6 for the signals and 2 % for `a_w`. The Simulink blocks match the same runs to 1e-13 to 7e-12.

This shows the MATLAB code, the Simulink blocks and the Python code compute the same thing. It does not show that the equations describe a real car.

## Agreement with the CALM study

The CALM Python environment exported, for 1012 drives (constant speed, MPC and RL on 540 synthetic drives; human, constant, MPC and RL on 472 measured-road drives), the speed and body acceleration at every step. `examples/paper/replay_calm_profiles.m` drives the half-car with those speeds.

| | Synthetic roads | Measured roads |
| --- | --- | --- |
| Largest step difference in body acceleration | 0.31 % (median 0.018 %) | 2.9 % (median 0.011 %) |
| `a_w` against the exported acceleration | max 1.8e-4 | max 3.2e-3 |

The replay agrees with the study's recorded body acceleration to within 0.31 % on the synthetic roads and 2.9 % on the measured roads at the worst step, and to within 0.02 % at the median. The exported numbers are rounded, which limits how close the replay can get. The synthetic roads are rebuilt from this package's catalog, so this also confirms the catalog matches the study.

## Accuracy against the real car

The CALM recordings hold, for each drive, the car's pose, the road under each wheel and the raw IMU. `examples/validation/run_real_data.m` replays the recorded speed over the scenario road and compares `a_w` of the model with `a_w` of the IMU's vertical axis. The recordings are gated research data; the scripts read them in place from paths you set in `examples/validation/paths.json` (copy `paths.example.json`).

The roads are split by `split.yaml` of CALM-Scenarios. The names under `eval:` (14 roads) are the held-out roads, which the RL policy never saw. The name under `exclude:` (`augsburg_sb06`, the same bump as the evaluation road `augsburg_sb13`) is left out. All other roads are training roads. That leaves 90 training roads and 14 held-out roads, 104 in all. Roads flagged low confidence (54) are reported on their own and left out of the main comparison. `ride.validation.find_scenarios` reads the split and gives every road `train`, `eval` or `excluded`.

Accuracy here means 100 % minus the median absolute error of `a_w`, where the error of a road is (`a_w` simulated - `a_w` measured) / `a_w` measured. The share of roads within 30 % and the Spearman rank correlation come with it.

On the 104 roads, the calibrated half-car reproduces the measured comfort to within about 85 %. Its median bias is +3 %, so it neither over- nor underestimates on the whole. 81 % of the roads are within 30 % of the measurement.

| Variant | What it is | Accuracy | Roads within 30 % | Rank correlation |
| --- | --- | --- | --- | --- |
| Half-car, calibrated | the default half-car, scenario road shifted by `meta.trim.offset_m` | 85 % | 81 % | 0.54 |
| Half-car, nominal suspension | the same without the calibration | 69 % | 49 % | 0.45 |
| Quarter-car | the quarter-car on the same road | 46 % | 37 % | 0.44 |

By group:

| Roads | Number | Calibrated half-car accuracy | Within 30 % | Rank correlation | Nominal half-car accuracy | Quarter-car accuracy |
| --- | --- | --- | --- | --- | --- | --- |
| Training | 90 | 84 % | 80 % | 0.52 | 72 % | 52 % |
| Held out | 14 | 88 % | 86 % | 0.56 | 60 % | 27 % |
| Germany | 63 | 83 % | 76 % | 0.47 | 74 % | 65 % |
| Italy | 41 | 88 % | 88 % | 0.64 | 56 % | 11 % |
| Low confidence, reported separately | 54 | 77 % | 61 % | 0.38 | 43 % | 2 % |

What this says:

- The calibrated half-car gets the level of comfort right, with no real bias, and is as accurate on the held-out roads (88 %) as on the training roads (84 %).
- One road can still be far off. The least accurate road, `carmiano_sb12`, is overestimated by more than 100 %, which counts as 0 % accurate. On the held-out roads the least accurate one (`stuttgart_sb01`) is 29 % accurate.
- It ranks roads only moderately (Spearman 0.54). Comparing speed profiles on the same road is safer than comparing roads.
- The calibration matters: the nominal suspension and the quarter-car overestimate `a_w`, and the quarter-car is far less accurate on the Italian roads.
- Accuracy is lower on the Germany roads than on the Italy roads, and lowest on the low confidence roads, which is why they are reported separately.

The scenario roads are trimmed around the bump, and `meta.trim.offset_m` says by how much. The road has to be shifted by that offset to line up with the recorded drive, so the script applies it. The variant `study` replays the road without the shift, as the original CALM replay did.

`check_calibration.m` runs a grid of spring and damper factors on the same training and held-out roads. It shows how much the accuracy changes with neighbouring settings. The parameters are left as they are.

How to read the comparison:

- Compare the held-out roads with the training roads. A model that fits only the training roads would do worse on the held-out ones.
- The median of e shows bias. The median of abs(e) shows the typical error of one road.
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

See also: [Model equations](Model-equations), [Simulink](Simulink), [Scenarios](Scenarios), [Development](Development)
