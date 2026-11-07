# Speed profiles and metrics

A speed profile gives the speed at every step of a drive. A metric turns the simulated signals into one number.

```mermaid
flowchart LR
    CFG["config<br/>profiles, drive.profile"] --> SP["ride.profiles.speeds<br/>+ride/+profiles/+builtin"]
    SC["scenario"] --> SP
    LIB[("comfort_profiles<br/>CALM-Germany, CALM-Italy")] -- "profiles.library.sync" --> SP
    SP -- "speeds" --> SIM["ride.simulate"]
    SIM -- "out" --> ME["ride.metrics.evaluate<br/>+ride/+metrics/+builtin"]
    ME --> V["a_w, vdv, travel_time, ..."]
```

## This implements

- `ride.profiles.speeds(profile, dt, n, scenario)`: returns `n` speeds in m/s, one every `dt` seconds.
- Eleven profile types in `+ride/+profiles/+builtin`, a registry for more (`ride.profiles.register`).
- Ten metrics in `+ride/+metrics/+builtin`, a registry for more (`ride.metrics.register`).
- `ride.profiles.library`: download and read of the MPC and PPO profiles of measured roads.

## Inputs and outputs

Inputs:
- a profile struct with `type` and its parameters. In the config, profiles sit under `profiles` and `drive.profile` picks one.
- for metrics: `out`, `P` and the scenario.

Outputs:
- a column of speeds, or the metric value.

## Parameters

Profile types and their fields. `"speed_mps": "scenario"` uses the suggested speed of the road.

<details><summary>Profile types</summary>

| Type | Parameters |
| --- | --- |
| `constant` | `speed_mps` |
| `dip` | `speed_mps`, `depth_mps`, `center_s`, `width_s` |
| `dip_at_bump` | `speed_mps`, `depth_mps`, `lead_m`, `width_s`; the car is slowest `lead_m` before the first feature, measured along the road, and `width_s` sets the width at the base speed |
| `ramp` | `from_mps`, `to_mps`, `start_s`, `duration_s` |
| `reactive` | `speed_mps`, `v_min_mps`, `preview_m`, `steep_full_slow`, `hole_severity`, `brake_margin`, `a_brake`, `a_accel` |
| `mpc`, `ppo` | speeds of the MPC planner or the PPO policy on a measured road, or `file` |
| `human` | `file`, a profile file with recorded human speeds |
| `recorded` | `source`, `file`, any source in a profile file |
| `table` | `t_s`, `v_mps`, interpolated |
| `handle` | `fn`, a function of time (from code only) |
</details>

Metrics:

| Metric | Meaning |
| --- | --- |
| `a_w` | Wk-weighted RMS body acceleration |
| `vdv` | vibration dose value |
| `peak_a_w`, `peak_acc` | largest weighted and raw body acceleration |
| `rms_acc` | unweighted RMS body acceleration |
| `travel_time`, `mean_speed`, `min_speed` | trip time and speeds |
| `pitch_rms` | RMS pitch angle (half-car) |
| `susp_travel_peak` | largest suspension deflection |

The built-in metrics stop at the end of the road. A metric is `value = f(out, P, scenario)`.

<p align="center">
  <img src="images/metrics-aw-vs-speed.png" alt="a_w against constant speed" width="720"><br>
  <em><code>a_w</code> against constant speed on the single-feature roads, quarter-car and half-car (<code>examples/paper/fig2_aw_vs_speed.m</code>).</em>
</p>

## Basic use

```matlab
v = ride.profiles.speeds(struct('type', 'constant', 'speed_mps', 8), 0.02, 500);
ride.metrics.evaluate(r.out, r.P, r.scenario, {'a_w', 'travel_time'})
```

- `profile`: struct with `type` and its fields.
- `dt`, `n`: step in seconds and number of steps.
- `{'a_w', 'travel_time'}`: metric names from `ride.metrics.list()`.

On a measured road, `mpc` and `ppo` read `comfort_profiles/mpc.json` and `ppo.json` of the road from the gated datasets CALM-Germany and CALM-Italy, with the token in `HF_TOKEN`. Download them ahead with `ride.profiles.library.sync('stuttgart_sb01')` or `sync('all')`.

On any other road, and for `human` and `recorded`, give a profile file in the `file` field. The file has the speed at every `dt_s`:

```json
{"name": "stuttgart_sb01", "dt_s": 0.02,
 "sources": {"mpc": {"v_mps": [8.3, 8.3, 8.2]}, "human": {"v_mps": [7.1, 7.2, 7.2]}}}
```

Add a type or a metric:

```matlab
ride.profiles.register('stop_and_go', @(p, dt, n, sc) ...);
ride.metrics.register('tyre_load_peak', @(out, P, sc) max(abs(out.z_W_ddot)) * 50);
```

To keep a profile, put `v = stop_and_go(profile, dt, n, sc)` in `+ride/+profiles/+builtin/stop_and_go.m`. A registered metric can be listed under `metrics` in the config. See `examples/extend/add_speed_profile.m` and `examples/extend/add_metric.m`.

## Notes

> [!NOTE]
> The `reactive` profile brakes early enough to cross each bump at a speed set by its steepness, then speeds up again. It is deterministic and works on any road.

> [!NOTE]
> `ride.metrics.trip_end(out, P, sc)` gives the last step on the road, so your metric can stop where the built-ins stop.

> [!WARNING]
> The `mpc` and `ppo` profiles exist only for roads whose bump is not marked low confidence. The datasets have no recorded human speeds. A short profile holds its last speed, and one with another time step is resampled.

See also: [Scenarios](Scenarios), [Model equations](Model-equations), [Adding a model](Adding-a-model)
