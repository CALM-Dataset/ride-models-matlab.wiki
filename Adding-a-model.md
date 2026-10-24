A model is a folder `+ride/+models/+<name>` anywhere on the path. It is found by name: `ride.models.list()` shows it, and `ride.run`, the charts and the animation accept it.

## Start from the template

`templates/model/+mymodel` is a working quarter-car with a linear spring and damper.

```matlab
copyfile('templates/model/+mymodel', 'src/+ride/+models/+linear_qc')
ride.models.validate('linear_qc', 'draw', true)
r = ride.run(ride.config('model', 'linear_qc', 'drive.profile', 'constant'));
```

The copy runs as it is. Then change the parameters in `+params/load.m`, the equations in `+sim/simulate.m` and the drawing in `+view`.

```
+mymodel
  info.m                 name, title, description and handles to the parts below
  +params/load.m         P = load()                       parameters, with P.DT
  +sim/simulate.m        out = simulate(P, road, speeds)
  +view/frame.m          frame(ax, P, road, out, k)       draws step k
  +view/panels.m         panels = panels(out)             chart definitions
  +view/hud.m            [labels, values] = hud(out, k)   header strip
```

## What simulate must return

A struct of column vectors, one value per speed step, with at least `t`, `s`, `v` and `z_B_ddot`. Step `k` lasts `P.DT` at `speeds(k)`; report the value at the end of the step. Read the road with `ride.core.terrain.height(road, s)` and `ride.core.terrain.height_dot(road, s, v)`. If the car has a wheelbase, set `P.L`, so the trip ends when the rear axle leaves the road.

A chart panel has `data` (a cell array of vectors), `color`, `style`, `name` and `label`. Names and labels are LaTeX.

```matlab
ride.models.validate('mymodel')                  % parameters, simulation, panels, header
ride.models.validate('mymodel', 'draw', true)    % also draws a frame
```

## Without a folder

```matlab
ride.models.register('mymodel', @my_model_info);   % returns the same struct as info.m
ride.models.unregister('mymodel');
```
