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

All 159 measured roads have a recording. 54 are flagged low confidence. The other 105 are used below: 91 from the study's training split and 14 from its evaluation split, which the RL policy never saw.

The error of a road is e = (`a_w` simulated - `a_w` measured) / `a_w` measured.

| Variant | Median abs(e) | Median e | Within 30 % | Spearman |
| --- | --- | --- | --- | --- |
| Half-car, calibrated | 15.8 % | +3.1 % | 80 % | 0.53 |
| Half-car, nominal suspension | 30.5 % | +15.1 % | 50 % | 0.46 |
| Quarter-car | 53.9 % | +52.7 % | 37 % | 0.45 |

| Roads | Number | Median abs(e) | Within 30 % |
| --- | --- | --- | --- |
| Training | 91 | 17.1 % | 79 % |
| Evaluation | 14 | 12.1 % | 86 % |
| Germany | 64 | 17.7 % | 75 % |
| Italy | 41 | 11.7 % | 88 % |
| Low confidence | 54 | 23.5 % | 61 % |

The scenario roads are trimmed around the bump, and `meta.trim.offset_m` says by how much. The road has to be shifted by that offset to line up with the recorded drive. Without it, on the 37 trimmed roads the bump arrives 0.22 s off at the median instead of 0.04 s.

What this says:

- The calibrated half-car gets the level of comfort right, with no real bias, and does as well on the evaluation roads as on the training roads. One road can still be off by up to about 100 %.
- It ranks roads only moderately (Spearman 0.53). Comparing speed profiles on the same road is safer than comparing roads.
- The calibration matters: the nominal suspension and the quarter-car overestimate `a_w`.
- In frequency the model has too much body motion near 1.2 Hz and too little above 2 Hz. The two partly cancel in `a_w`. Use it for weighted comfort, not for spectra or peaks above the body mode.
- A grid of spring and damper factors (`check_calibration.m`) finds a setting 2 to 4 points better on both splits, about as much as neighbouring settings differ. The parameters were left as they are.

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
