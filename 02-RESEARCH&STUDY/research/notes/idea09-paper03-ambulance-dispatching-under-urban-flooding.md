[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Dynamic Flood-Aware Routing, Vehicle-Depth Thresholding & Emergency Dispatch](../idea-09-flood-aware-routing.md) > **Paper 3**

# Ambulance Dispatching Under Urban Flooding: An integrated simulation framework and MIP-Inspired Sequential Heuristic

## Metadata
- **Idea Track:** Idea 09 — [Dynamic Flood-Aware Routing, Vehicle-Depth Thresholding & Emergency Dispatch](../idea-09-flood-aware-routing.md)
- **Authors:** Yunxuan Li, Miguel Costa, Serio Agriesti, Francisco C. Pereira
- **Year:** 2026
- **Venue / Publisher:** arXiv
- **DOI:** https://doi.org/10.48550/arxiv.2612.07477
- **Citation Count (OpenAlex):** 0
- **Key Topics:** Flooding (psychology), Flood myth, Computer science, Service (business), Event (particle physics)
- **Verified PDF Link:** [https://arxiv.org/pdf/2612.07477](https://arxiv.org/pdf/2612.07477)

---

## Abstract / Core Technical Summary
Urban flooding severely disrupts road networks, undermining the operational assumptions on which emergency medical service (EMS) dispatching is built. As longer response times reduce patient survival, these disruptions carry wide societal implications. While robust dispatching has been widely studied, the impact of flooding has received far less attention, as it can only be assessed with tools that jointly model flood propagation and the routing constraints it creates. In this paper, we extend an integrated flood-transport simulator with time-dependent flood dynamics and a MIP-inspired sequential dispatching heuristic, and apply it to Copenhagen (Denmark). Rainfall is fed into a flooding model that produces delays and closures across the city. Each incoming emergency request is then framed as a three-stage time-minimization problem enforcing vehicle availability while flood-induced travel times are considered and unfeasible routes discarded. At current demand levels, the share of calls reached within 15 minutes drops from 100% without rain to 96.3% over the day for a 1000-year event, and to 91.8% during peak flooding, when up to 7.3% of calls are cut off from the network. Under a surge in emergency calls, secondary closures caused by abandoned vehicles can amplify these impacts to the point of service breakdown. Climate adaptation measures mitigate service degradation. For example, for a 100-year event under increased demand levels, pervious concrete raises the share of calls reached within 15 minutes from 88.8% to 93.5%. Our framework reveals structural network vulnerabilities that dispatching algorithms cannot resolve alone, and supports the evaluation of adaptation strategies with emergency services in mind.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 09:** Directly informs the design of *Dynamic Flood-Aware Routing, Vehicle-Depth Thresholding & Emergency Dispatch*.
- **Guwahati Application:** Prevents traffic gridlock and stalled vehicles on GS Road, RG Baruah Road, and underpasses while cutting SDRF/NDRF boat and ambulance dispatch times.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Dynamic Flood-Aware Routing, Vehicle-Depth Thresholding & Emergency Dispatch](../idea-09-flood-aware-routing.md) > **Paper 3**
