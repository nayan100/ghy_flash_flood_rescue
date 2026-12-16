[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Dynamic Flood-Aware Routing, Vehicle-Depth Thresholding & Emergency Dispatch](../idea-09-flood-aware-routing.md) > **Paper 2**

# Collaborative route optimization for urban emergency vehicles and drones under dynamic evolution of heavy rainfall-induced urban flooding

## Metadata
- **Idea Track:** Idea 09 — [Dynamic Flood-Aware Routing, Vehicle-Depth Thresholding & Emergency Dispatch](../idea-09-flood-aware-routing.md)
- **Authors:** Yuanbo Zhang, Na Li
- **Year:** 2026
- **Venue / Publisher:** Journal of Industrial and Management Optimization
- **DOI:** https://doi.org/10.3934/jimo.2026136
- **Citation Count (OpenAlex):** 1
- **Key Topics:** Drone, Computer science, Flooding (psychology), Search and rescue, Benchmark (surveying)
- **Verified PDF Link:** [https://www.aimspress.com/aimspress-data/jimo/2026/8/PDF/jimo-22-08-136.pdf](https://www.aimspress.com/aimspress-data/jimo/2026/8/PDF/jimo-22-08-136.pdf)

---

## Abstract / Core Technical Summary
Urban flooding increasingly impairs road network capacity and delays ground-based emergency rescue operations. To address the fundamental conflict between dynamic road obstructions and rescue urgency, we proposed a novel coordinated rescue framework integrating emergency vehicles and drones. A multi-objective mixed-integer programming model was formulated to minimize total rescue time, total cost, and average time-window penalty. The model incorporated a vehicle speed function governed by real-time inundation depth and a time-varying drone ground speed model based on wind speed and direction, collectively capturing the dynamic operational environment. Meteorological risks were further quantified within the collaborative path optimization module, with drone flight safety guaranteed through cumulative risk thresholds. To solve this NP-hard problem, an enhanced adaptive large neighborhood search (EALNS) algorithm was developed, integrating a predictive search mechanism, problem-oriented operator design, and local search enhancement strategies to improve solution efficiency and quality in complex dynamic environments. The validity of the proposed model and algorithm was assessed through numerical experiments based on multiple benchmark instances and a real-world case study from Tianjin, China. Our experimental results demonstrated that EALNS achieved average improvements of 45%, 10.9%, and 37.5% over the genetic algorithm, the standard adaptive large neighborhood search algorithm, and the whale optimization algorithm, respectively. Furthermore, compared with the vehicle-only mode, the collaborative rescue mode reduced total rescue time, total cost, and average time-window penalty by 11.2%, 10.0%, and 39.4%, respectively. These results collectively validate the effectiveness and practical applicability of the proposed approach under dynamic disaster conditions.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 09:** Directly informs the design of *Dynamic Flood-Aware Routing, Vehicle-Depth Thresholding & Emergency Dispatch*.
- **Guwahati Application:** Prevents traffic gridlock and stalled vehicles on GS Road, RG Baruah Road, and underpasses while cutting SDRF/NDRF boat and ambulance dispatch times.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Dynamic Flood-Aware Routing, Vehicle-Depth Thresholding & Emergency Dispatch](../idea-09-flood-aware-routing.md) > **Paper 2**
