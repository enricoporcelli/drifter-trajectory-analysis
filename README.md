# Drifter Trajectory Analysis

How well do surface-current products predict where real drifting buoys go
in the North Pacific, and what physics is missing when they don't?

## Approach

1. Real trajectories: NOAA Global Drifter Program (6-hourly, QC'd)
2. Currents: Copernicus GlobCurrent (geostrophic + Ekman, 0.25°)
3. Virtual particles released at drifter start positions, advected with Parcels (and later ADVECT)
4. Compare simulated vs observed tracks (separation distance, skill score)

## Status

* \[x] Repo and environment set up
* \[ ] Download drifter and current data
* \[ ] First simulation + comparison plot

## Setup

conda env create -f environment.yml
conda activate drifters



## Plan

See \[DEVELOPMENT\_PLAN.md](DEVELOPMENT\_PLAN.md) for the 10-day roadmap.



## Learning log

See [LEARNING\_LOG.md](LEARNING_LOG.md) for daily progress.

