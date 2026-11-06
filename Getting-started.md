You need MATLAB R2025b. Simulink is only needed for the blocks.

## Install

Install `ride-models-<version>.mltbx` from the [releases](https://github.com/CALM-Dataset/ride-models-matlab/releases) (double-click it in MATLAB), or clone the repository and run `setup` once per session:

```matlab
cd ride-models-matlab
setup
```

## First run

```matlab
r = ride.run();                            % settings from config/default.json
disp(r.metrics)                            % a_w, vdv, peak_acc, travel_time, mean_speed
ride.render.animate(r.P, r.road, r.out)
```

This simulates the half-car over a medium bump with a speed reduction before it. No network access is needed. The same walk-through with plots is in `examples/live/getting_started.mlx`.

`r` holds the model and its parameters (`r.model`, `r.P`), the road (`r.scenario`, `r.road`), the speed at every step (`r.speeds`), the simulated signals (`r.out`) and the scores (`r.metrics`).

`r.out` has one value per 20 ms step:

| Field | Meaning | Unit |
| --- | --- | --- |
| `t`, `s`, `v` | time, distance, speed | s, m, m/s |
| `z_B`, `z_B_ddot` | body heave and its acceleration | m, m/s^2 |
| `z_W` or `z_Wf`, `z_Wr` | wheel heave (quarter-car, half-car) | m |
| `phi`, `phi_ddot` | pitch angle and acceleration (half-car) | rad, rad/s^2 |

## Comfort

ISO 2631-1 weights vertical acceleration with the Wk filter, which emphasises the range from about 4 to 8 Hz where humans are most sensitive. `a_w` is the RMS of the weighted body acceleration over the trip in m/s^2; higher values mean less comfort. `vdv`, the vibration dose value, gives more weight to single shocks.

Lower speed does not always reduce `a_w`. For the shallow and minor potholes, `a_w` peaks at an intermediate speed, and on the medium bump the braking driver has a higher `a_w` than a constant speed.

## The config

`config/default.json` sets the model, the road, the speed profile and the metrics. Override any of them:

```matlab
r = ride.run(ride.config('model', 'quartercar', 'scenario', 'synthetic:s_l', 'drive.profile', 'constant'));
```

| Setting | Values |
| --- | --- |
| `model` | `halfcar`, `quartercar`, see `ride.models.list()` |
| `scenario` | `synthetic:<code>`, `real:<name>`, `file:<path>`, `registered:<name>` |
| `drive.profile` | a profile name from the config: `constant`, `dip`, `reactive`, `mpc`, `ppo` |
| `drive.duration_s` | `"auto"` (until 5 m past the road) or seconds |
| `metrics` | names from `ride.metrics.list()` |

`examples/show_frame.m` saves one frame as an image, and `ride.render.animate(..., 'video', 'drive.mp4')` writes a video.

## Measured roads

159 measured roads are in the gated Hugging Face dataset [`CALM-Dataset/CALM-Scenarios`](https://huggingface.co/datasets/CALM-Dataset/CALM-Scenarios). Request access there, then set a token and sync:

```matlab
setenv('HF_TOKEN', 'hf_...')
ride.scenarios.real.sync('all')
r = ride.run(ride.config('scenario', 'real:stuttgart_sb01', 'drive.profile', 'mpc'));
```

The `mpc` and `ppo` speed profiles of a measured road come from the gated datasets [`CALM-Dataset/CALM-Germany`](https://huggingface.co/datasets/CALM-Dataset/CALM-Germany) and [`CALM-Dataset/CALM-Italy`](https://huggingface.co/datasets/CALM-Dataset/CALM-Italy), with the same token.

Nothing else needs the network.

## Symbols

| Symbol | Meaning |
| --- | --- |
| `z_B`, `phi` | body heave, pitch angle |
| `z_W`, `z_Wf`, `z_Wr` | wheel heave |
| `v`, `s` | speed, distance along the road |
| `k_S`, `D` | spring stiffness, damper coefficient |
| `k_T`, `c_T` | tyre stiffness and damping |
| `DT` | output step, 0.02 s |

SI units everywhere. A bump is a raised cosine with a start, a height and a length; a negative height is a hole. The road starts at `s = 0` at the front axle. Parameters are in `data/models/<model>/params.json`.
