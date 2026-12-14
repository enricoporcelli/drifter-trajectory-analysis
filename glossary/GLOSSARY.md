# Glossary

Terms I had to look up while reading, explained in my own words. Each entry
notes where I first met the term and, where I can, why it matters for this
project. I'll add to it as I read more.

**Sources so far**
- Lebreton et al. (2018), *Evidence that the Great Pacific Garbage Patch is rapidly accumulating plastic*, Scientific Reports.

---

## Physics and modelling

### Lagrangian particle-tracking model
**My definition:** A model that follows individual virtual particles as they
are carried by the currents, step by step through time, instead of looking at
what happens at fixed points in space.
**Source:** Lebreton et al. (2018)
**Why it matters here:** It's the type of model this whole project is about
(Parcels and ADVECT are both Lagrangian).

### Advection
**My definition:** Being carried along by a moving fluid, the way a floating
object is moved by a current.
**Source:** Lebreton et al. (2018)
**Why it matters here:** It's the main process the simulation computes.

### Reanalysis
**My definition:** A reconstruction of past ocean or weather conditions, made
by combining a numerical model with real observations, so you get a complete
and consistent dataset over many years.
**Source:** Lebreton et al. (2018), which used ocean currents from the HYCOM
reanalysis and winds from the NCEP/NCAR reanalysis.
**Why it matters here:** The current data I use to move particles will probably
come from a product like this, so its accuracy limits how good my simulation
can be.

### Windage
**My definition:** How much the wind directly pushes a floating object, written
as a percentage of the wind speed measured 10 m above the sea.
**Source:** Lebreton et al. (2018). They tested windage values from 0% to 3%,
and 0% (currents only) matched their measurements best.
**Why it matters here:** Objects that stick out of the water should be pushed
more by the wind. If I see simulated tracks drifting away from real buoys, wind
could be one of the causes.

### Stokes drift
**My definition:** A small net movement in the direction waves travel. Water
particles don't move in perfect circles under waves, so they slowly drift
forward.
**Source:** Lebreton et al. (2018), computed from a wave model (WAVEWATCH III).
**Why it matters here:** It's an extra force on floating objects that a
currents-only simulation would miss.

### Model calibration
**My definition:** Tuning a model's parameters so its outputs match real
measurements as closely as possible.
**Source:** Lebreton et al. (2018), which calibrated its model against the
concentrations measured during the expedition.

---

## Ocean geography and climate

### Subtropical gyre
**My definition:** A very large, slowly rotating system of ocean currents. The
North Pacific Subtropical Gyre circulates clockwise between roughly the equator
and the mid-latitudes.
**Source:** Lebreton et al. (2018)
**Why it matters here:** Floating debris tends to collect towards the centre of
gyres, which is why the Garbage Patch exists.

### Accumulation zone
**My definition:** An area of the ocean where floating debris collects and
stays, because currents bring it in more than they carry it out.
**Source:** Lebreton et al. (2018)

### Great Pacific Garbage Patch (GPGP)
**My definition:** The largest accumulation zone for floating plastic, located
between Hawaii and California. The paper defines its boundary as the area where
the mass of floating microplastics is above 1 kg per km², covering about
1.6 million km².
**Source:** Lebreton et al. (2018)
**Why it matters here:** It's the region I'm studying.

### Kuroshio Extension
**My definition:** A strong current system flowing eastward from Japan into the
North Pacific.
**Source:** Lebreton et al. (2018), which describes it as the link between
plastic sources in Asia and the Garbage Patch.

### ENSO and PDO
**My definition:** Two natural climate patterns in the Pacific that change ocean
and wind conditions over years (ENSO, the El Niño–Southern Oscillation) and
decades (PDO, the Pacific Decadal Oscillation).
**Source:** Lebreton et al. (2018), which chose the model years to match the
ENSO and PDO conditions of the expedition.

---

## Plastic and measurement

### Plastic size classes
**My definition:** Categories based on an object's longest dimension:
- **Microplastics:** 0.05–0.5 cm
- **Mesoplastics:** 0.5–5 cm
- **Macroplastics:** 5–50 cm
- **Megaplastics:** over 50 cm

**Source:** Lebreton et al. (2018). Microplastics were most of the pieces but
only a small part of the total mass.

### Buoyant plastic
**My definition:** Plastic that floats because it's less dense than seawater,
like polyethylene (PE) and polypropylene (PP), the most common types found in
the patch.
**Source:** Lebreton et al. (2018)

### Ghostnets
**My definition:** Fishing nets that were lost or thrown away at sea.
**Source:** Lebreton et al. (2018), where they made up a large share of the
plastic mass in the patch.

### Biofouling
**My definition:** Algae and other organisms growing on floating debris, which
can make it heavier until it sinks.
**Source:** Lebreton et al. (2018)

### Manta trawl
**My definition:** A small net towed along the sea surface to collect floating
particles. It's good for small pieces but misses large, rare objects.
**Source:** Lebreton et al. (2018), which added larger nets and an aerial survey
to measure bigger debris.

### Neuston trawls (mega trawls)
**My definition:** A large net, useful for collecting big pieces of buoyant plastic.
**Source:** Lebreton et al. (2018)

### Mass concentration vs number concentration
**My definition:** Two ways of measuring how much plastic is in an area:
kilograms per km² (mass) or pieces per km² (number). They can give very
different pictures, because a few large objects can weigh more than millions
of small fragments.
**Source:** Lebreton et al. (2018)

---

## Open questions
- Why did 0% windage fit best, if wind should push floating objects? Does it
  depend on the size or shape of the debris?
- How accurate is a reanalysis compared with real measurements of currents?