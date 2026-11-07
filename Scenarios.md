# Scenarios

A scenario is a road plus context: `name`, `description`, `source`, the terrain in `road`, a suggested `speed_mps` and whatever else the source gives in `meta`.

```mermaid
flowchart LR
    Y["synthetic:&lt;code&gt;<br/>+scenarios/+synthetic"] --> G
    H[("CALM-Scenarios<br/>Hugging Face, gated")] -- "real.sync" --> D["data/cache"]
    D --> RL["real:&lt;name&gt;<br/>+scenarios/+real"] --> G
    F["file:&lt;path&gt;<br/>JSON"] --> G
    X["registered:&lt;name&gt;<br/>ride.scenarios.register"] --> G
    G["ride.scenarios.get"] -- "sc.road" --> M["ride.simulate"]
```

## This implements

- `ride.scenarios.get(spec)`: one entry for all four sources, plus a struct.
- 185 synthetic roads, built from feature codes (`ride.scenarios.synthetic`).
- 159 measured roads from CALM-Scenarios, downloaded on first use (`ride.scenarios.real`).
- Roads from JSON files and from code (`ride.scenarios.from_file`, `make`, `register`).

## Inputs and outputs

Inputs:
- a spec string `synthetic:<code>`, `real:<name>`, `file:<path>` or `registered:<name>`, or a struct. The prefix `synthetic:` is optional.
- name and value options for the source, for example `'gap_m'` or `'trim'`.

Output:
- `sc` with `name`, `description`, `source`, `road`, `speed_mps`, `meta`.

## Synthetic roads

A name is one code per feature, in road order, joined by `_`. An `h` in front turns a bump into a hole of the same size. `ride.scenarios.synthetic.list()` lists all roads.

| Code | Feature | Height | Width |
| --- | --- | --- | --- |
| `s` | short bump | 25 mm | 0.92 m |
| `m` | medium bump | 62.5 mm | 2.22 m |
| `l` | long bump | 125 mm | 9.5 m |
| `c` | raised crosswalk | 100 mm | 5.0 m |
| `sv` | severe bump | 100 mm | 1.0 m |

`s_hm_c` is a short bump, a medium hole, then a crosswalk. The first feature comes after 40 m of flat road and the features are 30 m apart. There are also five single potholes, `pothole_*`.

```matlab
sc = ride.scenarios.get('synthetic:02_two_bumps/s_l');
sc = ride.scenarios.get('synthetic:s_l', 'gap_m', 50, 'flat_start_m', 20, 'speed_kmh', 20);
```

- `'gap_m'`: distance between features.
- `'flat_start_m'`: flat road before the first feature.
- `'speed_kmh'`: suggested speed of the scenario.

## Measured roads

Height profiles every 5 cm from drives in Germany and Italy, in the gated dataset [CALM-Scenarios](https://huggingface.co/datasets/CALM-Dataset/CALM-Scenarios). Request access there and use an access token.

```matlab
setenv('HF_TOKEN', 'hf_...')
ride.scenarios.real.sync('all')
ride.scenarios.real.list('eval')
sc = ride.scenarios.get('real:stuttgart_sb01');
```

- `sync`: `'all'`, `'germany'`, `'italy'` or one road such as `'stuttgart_sb01'`.
- `list`: `'eval'`, `'train'`, `'exclude'`, `'germany'`, or no argument for all roads.
- `ride.scenarios.real.eval_names()` returns the evaluation and the excluded names.

Files are cached in `data/cache`, or where `RIDE_CACHE` points. A road not in the cache is downloaded on first use. `split.yaml` of the dataset lists the evaluation roads under `eval:` and the roads left out of training under `exclude:`. All other roads are training roads.

## Your own roads

From a JSON file, as a bump list or as a profile:

```json
{"name": "my_road", "speed_mps": 5,
 "bumps": [{"start_m": 10, "height_m": 0.05, "length_m": 1.5},
           {"start_m": 30, "height_m": -0.04, "length_m": 0.8}]}
```

```json
{"road": {"ds_m": 0.05, "z": [0, 0, 0.001, 0.003]},
 "bumps": [{"s_start_m": 12, "s_end_m": 14, "peak_z_m": 0.06}]}
```

From code, as height over distance, registered so the config can use it:

```matlab
sc = ride.scenarios.get('file:my_road.json');
road = ride.core.terrain.from_function(@(s) 0.03 * sin(2 * pi * s / 5), 60, 0.02);
sc = ride.scenarios.make('washboard', road, 'speed_mps', 8);
ride.scenarios.register('washboard', @() sc);
r = ride.run(ride.config('scenario', 'registered:washboard'));
```

`examples/extend/add_scenario_source.m` turns a CSV of heights into a registered road.

## Notes

> [!NOTE]
> The roads of each country are in its `crossings` folder, so `real:germany/crossings/stuttgart_sb01` is the same road as `real:stuttgart_sb01`.

> [!NOTE]
> The published files are trimmed to 0.5 m of level road around the labelled bump. `sc.meta.trim` records how much was cut, and `sc.meta.low_confidence` marks roads where the height sensors could not confirm the bump.

> [!WARNING]
> `augsburg_sb06` is excluded from training because it is the same bump as the evaluation road `augsburg_sb13`.

See also: [Getting started](Getting-started), [Speed profiles and metrics](Speed-profiles-and-metrics), [Model equations](Model-equations)
