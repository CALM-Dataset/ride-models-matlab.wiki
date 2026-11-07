# Getting started

Install the package, run one drive and read the result.

```mermaid
flowchart LR
    C["ride.config<br/>config/default.json"] --> R["ride.run"]
    R --> L["ride.load<br/>data/models/&lt;model&gt;/params.json"]
    R --> G["ride.scenarios.get"]
    R --> P["ride.profiles.speeds"]
    L --> S["ride.simulate"]
    G --> S
    P --> S
    S -- "r.out" --> E["ride.metrics.evaluate"]
    E -- "r.metrics" --> O["r"]
```

## This implements

- `ride.run`: loads the model, builds the road and the speeds, simulates, evaluates the metrics.
- `ride.config`: reads `config/default.json` and overrides single settings by name and value.
- `setup`: puts `src` and `simulink` on the path for one session.
- Live scripts with plots in `examples/live/getting_started.mlx`.

## Inputs and outputs

`ride.run(cfg)` takes:
- a config struct from `ride.config`, default `config/default.json`.

and returns the struct `r` with:
- `r.model`, `r.P`: model name and parameters.
- `r.scenario`, `r.road`: the road.
- `r.speeds`: the speed at every step.
- `r.out`: the simulated signals, one value per 20 ms step.
- `r.metrics`: the metrics.

<details><summary>Fields of r.out</summary>

| Field | Meaning | Unit |
| --- | --- | --- |
| `t`, `s`, `v` | time, distance, speed | s, m, m/s |
| `z_B`, `z_B_ddot` | body heave and its acceleration | m, m/s^2 |
| `z_W` or `z_Wf`, `z_Wr` | wheel heave (quarter-car, half-car) | m |
| `phi`, `phi_ddot` | pitch angle and acceleration (half-car) | rad, rad/s^2 |

SI units everywhere. A bump is a raised cosine with a start, a height and a length; a negative height is a hole. The road starts at `s = 0` at the front axle.
</details>

## Parameters

Settings in `config/default.json`: `name`: meaning [values].

- `model`: vehicle model [`halfcar`, `quartercar`, others from `ride.models.list()`, default `halfcar`]
- `scenario`: road [`synthetic:<code>`, `real:<name>`, `file:<path>`, `registered:<name>`, default `synthetic:m`]
- `drive.profile`: key of `profiles` [`constant`, `dip`, `reactive`, `mpc`, `ppo`, default `dip`]
- `drive.duration_s`: drive length [`"auto"` (until 5 m past the road) or seconds, default `"auto"`]
- `metrics`: names from `ride.metrics.list()` [default `a_w`, `vdv`, `peak_acc`, `travel_time`, `mean_speed`]

Model parameters are in `data/models/<model>/params.json`.

## Basic use

Install `ride-models-<version>.mltbx` from the [releases](https://github.com/CALM-Dataset/ride-models-matlab/releases) (double-click it in MATLAB), or clone the repository and run `setup` once per session:

```matlab
cd ride-models-matlab
setup
r = ride.run();
disp(r.metrics)
ride.render.animate(r.P, r.road, r.out)
```

This simulates the half-car over a medium bump with a speed reduction before it. It needs no network access.

Override settings by name and value:

```matlab
r = ride.run(ride.config('model', 'quartercar', 'scenario', 'synthetic:s_l', 'drive.profile', 'constant'));
```

- `'model'`: `halfcar` or `quartercar`.
- `'scenario'`: the road, see [Scenarios](Scenarios).
- `'drive.profile'`: a key of `profiles`, see [Speed profiles and metrics](Speed-profiles-and-metrics).

`examples/show_frame.m` saves one frame as an image. `ride.render.animate(..., 'video', 'drive.mp4')` writes a video.

## Notes

> [!NOTE]
> You need MATLAB R2025b. Simulink is only needed for the blocks. The Signal Processing Toolbox is optional; without it `a_w` differs slightly.

> [!NOTE]
> Measured roads and the `mpc` and `ppo` profiles need an approved Hugging Face token. Everything else runs offline.

> [!WARNING]
> A lower speed does not always give a lower `a_w`. Compare drives on the same road, and see [Model accuracy](Model-accuracy) for what the model can and cannot say.

See also: [Scenarios](Scenarios), [Speed profiles and metrics](Speed-profiles-and-metrics), [Model equations](Model-equations)
