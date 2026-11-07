# Development

Tests, CI, generated files, figures, packaging and releases.

```mermaid
flowchart LR
    SRC["src, data, examples"] --> T["tests/run_tests.m<br/>runtests('tests')"]
    T --> CI[".github/workflows/tests.yml<br/>R2025b"]
    SRC --> PK["toolbox/package_toolbox.m"]
    VER["VERSION, CITATION.cff"] --> PK
    PK --> M["dist/ride-models-&lt;version&gt;.mltbx"]
    M --> REL["GitHub release, Zenodo"]
```

## This implements

- Tests in `tests/`: models against the reference runs, plug-ins, terrain, comfort, version.
- CI in `.github/workflows/tests.yml`.
- Generated Simulink files, live scripts and figures, each with a build script.
- `toolbox/package_toolbox.m`: the `.mltbx` package.

## Inputs and outputs

<details><summary>Generated files and their build scripts</summary>

| File | Built by |
| --- | --- |
| `simulink/ride_lib.slx` | `build_ride_lib` |
| `simulink/ride_demo_*.slx` | `build_demo('halfcar')`, `build_demo('quartercar')` |
| `examples/live/*.mlx` | `examples/live/build_live_scripts.m`, from `examples/live/source` |
| `dist/*.mltbx` | `toolbox/package_toolbox.m` |
| `figures/*` | the figure scripts below |
</details>

<details><summary>Figure scripts</summary>

| Script | Draws |
| --- | --- |
| `examples/paper/make_all.m` | all of the next five |
| `examples/paper/fig1_quarter_vs_half.m` | body acceleration of both models over one bump |
| `examples/paper/fig2_aw_vs_speed.m` | `a_w` against constant speed on the single-feature roads |
| `examples/paper/fig3_profiles.m` | three speed profiles on four roads |
| `examples/paper/fig4_validation.m` | two reference drives against the Python code |
| `examples/paper/fig_architecture.m` | the package layout |
| `examples/show_frame.m` | one frame of the animation |
| `examples/paper/replay_calm_profiles.m` | the CALM replay (needs the CALM export) |
| `examples/validation/*.m` | the comparison with the recorded car (needs the recordings) |
</details>

## Parameters

- `RIDE_FIGURE_STYLE`: environment variable. `paper` gives figures without the footer, in Palatino, in `figures/paper` [default unset: white figures in `figures/`].
- `RIDE_CACHE`: folder for downloads [default `data/cache`].
- `VERSION`: the package version, read by `package_toolbox`.

## Basic use

```matlab
setup
run('tests/run_tests.m')
results = runtests('tests')
```

- `run_tests.m`: models, plug-ins, terrain, comfort; a few seconds.
- `runtests('tests')`: the same plus the Simulink checks.

Package:

```matlab
setup
addpath toolbox
package_toolbox
```

This writes `dist/ride-models-<version>.mltbx`. It rebuilds the Simulink library and packs the code, data, examples and tests. The installed toolbox puts `src` and `simulink` on the path, so `setup` is not needed.

Release:

1. Set the version in `VERSION` and in `CITATION.cff` (`test_version` checks they match).
2. Rebuild the generated files and run `restoredefaultpath; setup; runtests('tests')`.
3. Run `examples/paper/make_all.m` and look at the figures.
4. Build the toolbox, install it in a fresh MATLAB, run `runtests(fullfile(ride.root(), 'tests'))`, uninstall it.
5. Check `CITATION.cff` with `cffconvert --validate`.
6. Push, then draft a GitHub release with tag `v<version>` and attach the `.mltbx`. Zenodo archives it and gives a DOI; add the DOI to `CITATION.cff` and the README afterwards.

## Notes

> [!WARNING]
> Do not change the reference runs or `params.json` to make a test pass. Do not edit generated files by hand: edit the sources and rebuild.

> [!NOTE]
> CI runs `runtests('tests')` on R2025b with Simulink and the Signal Processing Toolbox on every push. In a private fork it needs a MathWorks batch licence token in the secret `MLM_LICENSE_TOKEN` and the variable `RUN_MATLAB_TESTS` set to `true`.

> [!NOTE]
> Code style: `+` package folders, `snake_case`, small functions. Public functions have help text and nothing else is commented. Errors use `ride:` identifiers and say what to do.

See also: [Getting started](Getting-started), [Adding a model](Adding-a-model), [Model accuracy](Model-accuracy)
