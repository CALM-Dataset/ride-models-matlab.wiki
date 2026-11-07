# Adding a model

A model is a folder `+ride/+models/+<name>` anywhere on the path. It is found by name: `ride.models.list()` shows it, and `ride.run`, the charts and the animation accept it.

```mermaid
flowchart LR
    T["templates/model/+mymodel"] -- "copyfile" --> N["+ride/+models/+linear_qc"]
    N --> I["info.m"]
    I --> P["+params/load.m"]
    I --> S["+sim/simulate.m"]
    I --> W["+view/frame, panels, hud"]
    N --> VA["ride.models.validate"]
    N --> RUN["ride.run, ride.render.animate"]
```

## This implements

- `templates/model/+mymodel`: a working quarter-car with a linear spring and damper.
- `ride.models.validate(name)`: checks parameters, simulation, panels and header.
- `ride.models.register` and `unregister`: add a model without a folder.

```
+mymodel
  info.m                 name, title, description and handles to the parts below
  +params/load.m         P = load()                       parameters, with P.DT
  +sim/simulate.m        out = simulate(P, road, speeds)
  +view/frame.m          frame(ax, P, road, out, k)       draws step k
  +view/panels.m         panels = panels(out)             chart definitions
  +view/hud.m            [labels, values] = hud(out, k)   header strip
```

## Inputs and outputs

`simulate(P, road, speeds)` takes:
- `P`, the parameters with `P.DT`.
- `road`, a terrain struct. Read it with `ride.core.terrain.height(road, s)` and `ride.core.terrain.height_dot(road, s, v)`.
- `speeds`, one speed per step. Step `k` lasts `P.DT` at `speeds(k)`.

and returns:
- a struct of column vectors, one value per step, with at least `t`, `s`, `v` and `z_B_ddot`. Report the value at the end of the step.

A chart panel has `data` (a cell array of vectors), `color`, `style`, `name` and `label`. Names and labels are LaTeX.

## Basic use

```matlab
copyfile('templates/model/+mymodel', 'src/+ride/+models/+linear_qc')
ride.models.validate('linear_qc', 'draw', true)
r = ride.run(ride.config('model', 'linear_qc', 'drive.profile', 'constant'));
```

- `copyfile`: the copy runs as it is. Then change the parameters in `+params/load.m`, the equations in `+sim/simulate.m` and the drawing in `+view`.
- `'draw', true`: also draws a frame.

Without a folder:

```matlab
ride.models.register('mymodel', @my_model_info);
ride.models.unregister('mymodel');
```

`@my_model_info` returns the same struct as `info.m`.

## Notes

> [!NOTE]
> If the car has a wheelbase, set `P.L`, so the trip ends when the rear axle leaves the road.

See also: [Model equations](Model-equations), [Simulink](Simulink), [Development](Development)
