# Development Plan

I'm a data engineer with a background in statistics and machine learning, and
I'm new to ocean modelling. This is my plan for the first three weeks of the
project (14 December 2026 – 3 January 2027).

- **Week 1 — Reading.** One paper per day to understand the problem, the
  vocabulary and the tools before writing any model code.
- **Week 2 — Data and first simulation.** Download real observations and
  current data, check them, and run a first simulation.
- **Week 3 — Tentative.** Analysis and write-up. I'll refine it once I see what
  the first results look like.

Every change to the plan is listed at the bottom of this file and explained in
the [LEARNING_LOG.md](LEARNING_LOG.md).

**Time budget:** ~2 h on weekdays (I work full-time), more at the weekend.
**Rule of thumb:** one reading per day, at most ~1 h, and only the sections I need.

---

## Overview

| Day | Date | Learn | Build |
|---|---|---|---|
| 1 | Mon 14 Dec | Paper: the Great Pacific Garbage Patch | Start glossary and reading notes |
| 2 | Tue 15 Dec | Paper: ADVECT, The Ocean Cleanup's model | Summarise how ADVECT works |
| 3 | Wed 16 Dec | Paper: Lagrangian ocean analysis (review) | Explain "Lagrangian vs Eulerian" in my own words |
| 4 | Thu 17 Dec | Paper: the Parcels framework | Compare Parcels and ADVECT |
| 5 | Fri 18 Dec | Paper: combining models with observations | Write the project's research question |
| 6 | Sat 19 Dec | Parcels documentation | Run the Parcels tutorial |
| 7 | Sun 20 Dec | Drifting buoy documentation | Download and plot drifter data |
| 8 | Mon 21 Dec | Current dataset documentation | Download current data |
| 9 | Tue 22 Dec | — | Check currents against drifters |
| 10 | Wed 23 Dec | How Parcels moves particles | First simulation: real vs simulated tracks |
| — | 24–26 Dec | *Christmas break* | |
| 11 | Sun 27 Dec | — | Catch-up day; update README |
| 12–17 | 28 Dec – 3 Jan | *Tentative, see below* | Measure the error, investigate it, try ADVECT, write up |

**Reference, not a reading assignment:** *van Sebille et al. (2020)*, "The
physical oceanography of the transport of floating marine debris". It's a long
review, so I'll use it to look up terms when I get stuck.

**Outputs of the reading week:**
- `docs/GLOSSARY.md`: every term I had to look up, in my own words.
- `docs/READING_NOTES.md`: one section per paper covering what it's about, what I
  understood, what I didn't, and what's relevant for this project.

---

## Week 1: Reading

### Day 1: The problem
**Read:** *Lebreton et al. (2018)*, "Evidence that the Great Pacific Garbage
Patch is rapidly accumulating plastic", Scientific Reports. Introduction and
Discussion; skim the rest.
**Build:** start the glossary and reading notes.

### Day 2: The Ocean Cleanup's model
**Read:** *Klink, Peytavin & Lebreton (2022)*, "Size Dependent Transport of
Floating Plastics Modeled in the Global Ocean", Frontiers in Marine Science.
Introduction and the Methods about the ocean surface; skip the 3D parts.
**Build:** reading notes, plus a short summary of what ADVECT takes as input,
what it simulates and what it produces.

### Day 3: The method
**Read:** *van Sebille et al. (2018)*, "Lagrangian ocean analysis: fundamentals
and practices", Ocean Modelling. The first sections only; it's a long review.
**Build:** reading notes, plus a paragraph explaining Lagrangian vs Eulerian
approaches in my own words.

### Day 4: The tool
**Read:** *Delandmeter & van Sebille (2019)*, "The Parcels v2.0 Lagrangian
framework: new field interpolation schemes", Geoscientific Model Development.
Introduction and the overview of how Parcels is structured.
**Build:** reading notes, plus a short comparison of Parcels and ADVECT: what
each is for and how they differ.

### Day 5: Why observations matter
**Read:** *Peytavin et al. (2021)*, "Ocean Plastic Assimilator v0.2:
assimilation of plastic concentration data into Lagrangian dispersion models",
Geoscientific Model Development. Introduction and conclusions.
**Build:** reading notes, plus a first version of this project's research
question in the README, based on what I've read this week.

---

## Week 2: Data and first simulation

### Day 6: Parcels hands-on
**Learn:** the Parcels documentation and quickstart tutorial.
**Build:** check my environment works, record the Parcels version, and
reproduce the quickstart in `notebooks/00_parcels_quickstart.ipynb` with my own
comments.

### Day 7: Real observations
**Learn:** the NOAA Global Drifter Program documentation: how the buoys are
built, what they record and how the data is processed.
**Build:** `src/get_drifters.py` downloads drifter data for a North Pacific
region (around the Garbage Patch) over a few months. Explore it in
`notebooks/01_drifters.ipynb` and commit a map of the tracks.

### Day 8: Ocean currents
**Learn:** find a freely available surface current dataset and read its
documentation. My first candidate is Copernicus GlobCurrent.
**Build:** `src/get_currents.py` downloads currents for the same region and period.

### Day 9: Sanity check
**Build:** do the currents roughly agree with how fast and in which direction
the drifters move? Commit a comparison plot and my observations.

### Day 10: First simulation
**Learn:** how Parcels moves particles through a current field, and what the
main settings (time step, run length) do.
**Build:** `src/simulate.py` releases a virtual particle where each real
drifter started, simulates 30 days, and compares the two paths. Put the map at
the top of the README.

### Christmas break: 24–26 Dec

### Day 11: Catch-up
Finish anything that slipped, tidy the code, and update the README.

---

## Week 3: Tentative (28 Dec – 3 Jan)

These depend on what I find in weeks 1 and 2.

- **Measure the error.** Look up how trajectory predictions are usually
  evaluated, then compute how far simulated tracks end up from the real ones
  over time.
- **Understand the error.** Investigate *why* some simulated tracks diverge
  more than others.
- **Try ADVECT.** Run the same experiment with The Ocean Cleanup's open-source
  model and compare it with Parcels.
- **Write it up (by 3 Jan).** Clean up the code, update the README with results
  and limitations, and tag a `v0.1` release.

---

## Progress
- [ ] Day 1 — Garbage Patch paper
- [ ] Day 2 — ADVECT paper
- [ ] Day 3 — Lagrangian analysis review
- [ ] Day 4 — Parcels paper
- [ ] Day 5 — Assimilation paper + research question
- [ ] Day 6 — Parcels tutorial
- [ ] Day 7 — Drifter data
- [ ] Day 8 — Current data
- [ ] Day 9 — Sanity check
- [ ] Day 10 — First simulation
- [ ] Day 11 — Catch-up
- [ ] Week 3 refined
- [ ] `v0.1` released

## Changes to the plan
- **14 Dec:** The original Day 1 had three papers, which was too much for one
  evening. I extended the plan to three weeks and made the first week a reading
  week, with one paper per day. The van Sebille et al. (2020) review is now a
  reference for looking up terms instead of a full reading.