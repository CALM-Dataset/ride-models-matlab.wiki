A scenario is a road plus a little context: `name`, `description`, `source`, the terrain in `road`, a suggested `speed_mps` and whatever else the source gives in `meta`.

```matlab
sc = ride.scenarios.get('synthetic:02_two_bumps/s_l');
```

## Synthetic roads

There are 185. A name is one code per feature, in road order, joined by `_`. An `h` in front turns a bump into a hole of the same size.

| Code | Feature | Height | Width |
| --- | --- | --- | --- |
| `s` | short bump | 25 mm | 0.92 m |
| `m` | medium bump | 62.5 mm | 2.22 m |
| `l` | long bump | 125 mm | 9.5 m |
| `c` | raised crosswalk | 100 mm | 5.0 m |
| `sv` | severe bump | 100 mm | 1.0 m |

So `s_hm_c` is a short bump, a medium hole, then a crosswalk. The first feature comes after 40 m of flat road and the features are 30 m apart. There are also five single potholes, `pothole_*`. `ride.scenarios.synthetic.list()` lists them all. Options change the layout:

```matlab
ride.scenarios.get('synthetic:s_l', 'gap_m', 50, 'flat_start_m', 20, 'speed_kmh', 20)
```

## Measured roads

Height profiles every 5 cm from drives in Germany and Italy, in the gated Hugging Face dataset [`CALM-Dataset/CALM-Scenarios`](https://huggingface.co/datasets/CALM-Dataset/CALM-Scenarios). Request access there and use an access token.

```matlab
setenv('HF_TOKEN', 'hf_...')
ride.scenarios.real.sync('all')              % or 'germany', 'italy', or one road such as 'stuttgart_sb01'
ride.scenarios.real.list('eval')             % or 'train', 'exclude', 'germany', or no argument for all
sc = ride.scenarios.get('real:stuttgart_sb01');
```

The roads of each country are in its `crossings` folder, so `real:germany/crossings/stuttgart_sb01` is the same road. A road that is not in the cache is downloaded on first use. `split.yaml` of the dataset lists the evaluation roads under `eval:` and the roads left out of training under `exclude:`; `augsburg_sb06` is excluded because it is the same bump as the evaluation road `augsburg_sb13`. All other roads are training roads. `ride.scenarios.real.eval_names()` returns both lists. Files are cached in `data/cache`, or where `RIDE_CACHE` points. The published files are trimmed to 0.5 m of level road around the labelled bump, and `sc.meta.trim` records how much was cut. `sc.meta.low_confidence` marks roads where the height sensors could not confirm the bump.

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

```matlab
sc = ride.scenarios.get('file:my_road.json');
```

From code, as height over distance, and registered so the config can use it:

```matlab
road = ride.core.terrain.from_function(@(s) 0.03 * sin(2 * pi * s / 5), 60, 0.02);
sc = ride.scenarios.make('washboard', road, 'speed_mps', 8);
ride.scenarios.register('washboard', @() sc);
r = ride.run(ride.config('scenario', 'registered:washboard'));
```

`examples/extend/add_scenario_source.m` turns a CSV of heights into a registered road.
