# Ride models for MATLAB

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![MATLAB R2025b](https://img.shields.io/badge/MATLAB-R2025b-orange)
![Simulink](https://img.shields.io/badge/Simulink-block%20library-0076a8)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-CALM--Dataset-ffd21e)](https://huggingface.co/CALM-Dataset)

<p align="center">
  <img src="images/home-halfcar-frame.png" alt="Half-car crossing a speed bump" width="720"><br>
  <em>The half-car on a medium bump, from <code>ride.render.animate</code>, with the live traces below the scene.</em>
</p>

Quarter-car and half-car models in MATLAB and Simulink. You give them a road and a speed profile, they return the vertical motion of the car and the ISO 2631-1 weighted acceleration `a_w`.

```mermaid
flowchart LR
    S["Scenario<br/>synthetic, real, file, registered<br/>+ride/+scenarios"] -- "road" --> M
    V["Speed profile<br/>constant, dip, reactive, mpc, ppo<br/>+ride/+profiles"] -- "speeds" --> M
    M["Vehicle model<br/>quartercar, halfcar<br/>+ride/+models"] -- "out" --> C["Metrics<br/>a_w, vdv, travel_time<br/>+ride/+metrics"]
    M -- "out" --> R["Render<br/>ride.render.animate<br/>+ride/+render"]
    M -. "same equations" .- B["Simulink library<br/>simulink/ride_lib.slx"]
    K["ride.run<br/>config/default.json"] --> S
    K --> V
    K --> M
    K --> C
```

## Pages

- Getting started
  - [Getting started](Getting-started): install, first run, config
  - [Scenarios](Scenarios): synthetic roads, measured roads, your own roads
  - [Speed profiles and metrics](Speed-profiles-and-metrics): built-in types, extensions
- Models
  - [Model equations](Model-equations): equations of motion, comfort measures, parameter sources
  - [Simulink](Simulink): block library and demo models
  - [Adding a model](Adding-a-model): model folder, template, validation check
- Quality
  - [Model accuracy](Model-accuracy): checks against Python, the CALM study and a real car
  - [Development](Development): tests, CI, figures, packaging, releases

## Part of CALM

The measured roads and the MPC and PPO speed profiles come from the gated datasets on [Hugging Face](https://huggingface.co/CALM-Dataset): CALM-Scenarios, CALM-Germany and CALM-Italy.

## Citing

Cite the thesis the package was written for:

```bibtex
@thesis{abdelazim2026comfort,
  title       = {Comfort-Aware Speed Planning over Road Anomalies: A Reinforcement-Learning Approach},
  author      = {Abdelazim, Mohammed El Said Azab},
  type        = {Bachelor's thesis},
  institution = {Technische Universit{\"a}t Berlin},
  year        = {2026}
}
```

To cite the software, use the Zenodo archive: [doi:10.5281/zenodo.23627533](https://doi.org/10.5281/zenodo.23627533). `CITATION.cff` in the repository holds the same.
