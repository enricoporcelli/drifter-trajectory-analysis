# Development Plan: Days 1–10

I'm a data engineer with a background in statistics and machine learning, and
I'm new to ocean modelling. This is my plan for the first ten days of the
project (14–23 December 2026).

The first five days are fairly concrete. Days 6–10 are a rough sketch: I'll
revise them as I learn what's realistic and what's interesting. I'll note every
change to the plan here and explain it in the [LEARNING_LOG.md](LEARNING_LOG.md).

Each day has something to **learn** and something to **build**, and ends with
a commit.

**Time budget:** ~1.5–2 h on weekdays (I work full-time), more at the weekend.

---

## Overview

| Day | Date | Learn | Build |
|---|---|---|---|
| 1 | Mon 14 Dec | Read The Ocean Cleanup's modelling papers | Glossary of the terms I don't know yet |
| 2 | Tue 15 Dec | What "Lagrangian" modelling means; Parcels basics | Run the Parcels tutorial |
| 3 | Wed 16 Dec | What drifting buoys are and what they measure | Download and plot drifter data |
| 4 | Thu 17 Dec | Where ocean current data comes from | Download current data and check it against the drifters |
| 5 | Fri 18 Dec | How Parcels moves particles | First simulation: real vs simulated tracks |
| 6–10 | 19–23 Dec | *Tentative, see below* | Measure the error, investigate it, try ADVECT, write up |

---

## Day 1: Get the context and the vocabulary

**Learn**
- Read The Ocean Cleanup's paper introducing ADVECT: *Klink, Peytavin & Lebreton (2022)*, "Size Dependent Transport of Floating Plastics Modeled in the Global Ocean".
- Read *Lebreton et al. (2018)* on the Great Pacific Garbage Patch.
- Look up the terms I don't understand. If the papers aren't enough, find an introductory review on how floating plastic moves in the ocean.

**Build**
- Start `docs/GLOSSARY.md` with every term I had to look up, explained in my own words.

**Done when:** the glossary is committed and the log has the main takeaways from each paper.

---

## Day 2: Understand the tools

**Learn**
- Find out what "Lagrangian" modelling means and how it differs from other approaches.
- Read the Parcels documentation and quickstart tutorial.

**Build**
- Check my environment works and record the Parcels version.
- Reproduce the quickstart in `notebooks/00_parcels_quickstart.ipynb`, with my own comments explaining each step.

**Done when:** the notebook runs end to end.

---

## Day 3: Look at real observations

**Learn**
- Read the NOAA Global Drifter Program documentation: how the buoys are built, what they record and how the data is processed.

**Build**
- `src/get_drifters.py`: download drifter data for a region of the North Pacific (around the Garbage Patch) over a few months.
- Explore it in `notebooks/01_drifters.ipynb`: how many drifters, how long their tracks are, and which fields look important.

**Done when:** a map of the drifter tracks is committed.

---

## Day 4: Get the ocean currents

**Learn**
- Find a freely available surface current dataset and read its documentation. My first candidate is Copernicus GlobCurrent. I want to understand how it's produced and what its limits are.

**Build**
- `src/get_currents.py`: download currents for the same region and period.
- Sanity check: do the currents roughly agree with how fast and in which direction the drifters move?

**Done when:** a comparison plot is committed, with my first observations in the log.

---

## Day 5: First simulation

**Learn**
- How Parcels moves particles through a current field, and what the main settings (time step, run length) do.

**Build**
- `src/simulate.py`: release a virtual particle where each real drifter started, simulate 30 days, and compare the two paths.

**Done when:** a map of real vs simulated tracks is at the top of the README.

---

## Days 6–10: Tentative

These depend on what I find in the first five days.

- **Measure the error.** Look up how trajectory predictions are usually evaluated in the literature, then compute how far simulated tracks end up from the real ones over time.
- **Understand the error.** Investigate *why* some simulated tracks diverge more than others. Day 3 may already have shown which drifter properties matter.
- **Try ADVECT.** Run the same experiment with The Ocean Cleanup's open-source model and compare it with Parcels.
- **Try one improvement.** Pick one missing factor I've identified and see if adding it reduces the error.
- **Write it up (Day 10).** Clean up the code, update the README with results and limitations, and tag a `v0.1` release.

---

## Progress
- [ ] Day 1
- [ ] Day 2
- [ ] Day 3
- [ ] Day 4
- [ ] Day 5
- [ ] Days 6–10 refined (after Day 5)
- [ ] `v0.1` released
