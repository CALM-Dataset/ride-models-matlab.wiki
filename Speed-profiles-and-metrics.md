## Speed profiles

A profile is a struct with a `type` and its parameters. `ride.profiles.speeds(profile, dt, n, scenario)` returns `n` speeds. In the config, profiles sit under `profiles` and `drive.profile` picks one. `"speed_mps": "scenario"` uses the road's suggested speed.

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

The reactive driver brakes early enough to cross each bump at a speed set by its steepness, then speeds up again. It is deterministic and works on any road.

On a measured road, `mpc` and `ppo` read `comfort_profiles/mpc.json` and `ppo.json` of the road from the gated datasets CALM-Germany and CALM-Italy, with the token in `HF_TOKEN`. `ride.profiles.library.sync('stuttgart_sb01')` or `sync('all')` downloads them ahead. Only roads whose bump is not marked low confidence have them. The datasets have no recorded human speeds.

On any other road, and for `human` and `recorded`, give a profile file in the `file` field. The file has the speed at every `dt_s`:

```json
{"name": "stuttgart_sb01", "dt_s": 0.02,
 "sources": {"mpc": {"v_mps": [8.3, 8.3, 8.2]}, "human": {"v_mps": [7.1, 7.2, 7.2]}}}
```

A short profile holds its last speed, and one with another time step is resampled.

Add a type:

```matlab
ride.profiles.register('stop_and_go', @(p, dt, n, sc) ...);   % returns n speeds
```

To keep it, put `v = stop_and_go(profile, dt, n, sc)` in `+ride/+profiles/+builtin/stop_and_go.m`. See `examples/extend/add_speed_profile.m`.

## Metrics

A metric is `value = f(out, P, scenario)`. The built-ins stop at the end of the road.

| Metric | Meaning |
| --- | --- |
| `a_w` | Wk-weighted RMS body acceleration |
| `vdv` | vibration dose value |
| `peak_a_w`, `peak_acc` | largest weighted and raw body acceleration |
| `rms_acc` | unweighted RMS body acceleration |
| `travel_time`, `mean_speed`, `min_speed` | trip time and speeds |
| `pitch_rms` | RMS pitch angle (half-car) |
| `susp_travel_peak` | largest suspension deflection |

```matlab
ride.metrics.evaluate(r.out, r.P, r.scenario, {'a_w', 'travel_time'})
ride.metrics.register('tyre_load_peak', @(out, P, sc) max(abs(out.z_W_ddot)) * 50);
```

A registered metric can be listed under `metrics` in the config. `ride.metrics.trip_end(out, P, sc)` gives the last step on the road, so your metric can stop where the built-ins stop. See `examples/extend/add_metric.m`.
