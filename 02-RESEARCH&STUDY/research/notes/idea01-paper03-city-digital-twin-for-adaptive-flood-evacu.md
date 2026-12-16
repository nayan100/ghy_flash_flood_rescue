[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [City-Wide 3D Digital Twin with GPU-Accelerated Hydrodynamic Nowcasting](../idea-01-3d-digital-twin.md) > **Paper 3**

# City Digital Twin for Adaptive Flood Evacuation Based on Hydrological–hydrodynamic Simulation

## Metadata
- **Idea Track:** Idea 01 — [City-Wide 3D Digital Twin with GPU-Accelerated Hydrodynamic Nowcasting](../idea-01-3d-digital-twin.md)
- **Authors:** Abdurrakhman Prasetyadi, Ary Setijadi Prihatmanto, Ridwan Sutriadi, Ana Hadiana, Ambar Yoganingrum, Rian Andrian
- **Year:** 2026
- **Venue / Publisher:** International journal of intelligent engineering and systems
- **DOI:** https://doi.org/10.22266/ijies2026.1231.22
- **Citation Count (OpenAlex):** 0
- **Key Topics:** Computer science, Flood myth, Real-time computing, Simulation, Operations research
- **Verified PDF Link:** [https://inass.org/wp-content/uploads/2026/08/2026123122-1.pdf](https://inass.org/wp-content/uploads/2026/08/2026123122-1.pdf)

---

## Abstract / Core Technical Summary
Urban flood evacuation requires decision support that links inundation, road accessibility, and shelter locations. This study develops a City Digital Twin prototype for Bandung, Indonesia, that couples Soil Conservation Service Curve Number runoff, a two-dimensional diffusion-wave inundation model, and a multi-shelter Dijkstra router that penalizes flooded roads and removes those deeper than 0.50 m. In a controlled evaluation with synthetic inundation, 40 origins, and six shelters, the router was compared with distance-based Dijkstra and a recent depth-speed rule. It reduced flood exposure for 24 of 40 origins, with a median detour of 3.7 percent, and reported every controlled isolation. However, under guideline depth limits for three travel modes, the ranking changed by mode, and flood-aware routing was correct only when its closure depth matched the mode. A full simulation took about 31 seconds. Agreement with official flood maps remained low, so the prototype supports only offline scenario planning.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 01:** Directly informs the design of *City-Wide 3D Digital Twin with GPU-Accelerated Hydrodynamic Nowcasting*.
- **Guwahati Application:** Essential for visualizing saucer-shaped wards (Anil Nagar, Nabin Nagar, Zoo Road, GS Road) in 3D, checking ground-floor inundation thresholds, and running what-if drain/sluice simulations.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [City-Wide 3D Digital Twin with GPU-Accelerated Hydrodynamic Nowcasting](../idea-01-3d-digital-twin.md) > **Paper 3**
