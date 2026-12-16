[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Sponge-City Retention & Blue-Green Infrastructure Real-Time Control (RTC)](../idea-10-sponge-city-rtc.md) > **Paper 1**

# Real-time regulation of detention ponds via feedback control: Balancing flood mitigation and water quality

## Metadata
- **Idea Track:** Idea 10 — [Sponge-City Retention & Blue-Green Infrastructure Real-Time Control (RTC)](../idea-10-sponge-city-rtc.md)
- **Authors:** Marcus Nóbrega Gomes Júnior, Ahmad F. Taha, Luis Miguel Castillo Rápalo, Eduardo Mário Mendiondo, Marcio H. Giacomoni
- **Year:** 2024
- **Venue / Publisher:** Journal of Hydrology
- **DOI:** https://doi.org/10.1016/j.jhydrol.2024.131866
- **Citation Count (OpenAlex):** 32
- **Key Topics:** Environmental science, Water quality, Detention basin, Flood control, Flood myth
- **Verified PDF Link:** [https://arxiv.org/pdf/2403.04675](https://arxiv.org/pdf/2403.04675)

---

## Abstract / Core Technical Summary
Detention ponds can mitigate flooding and improve water quality by allowing the settlement of pollutants. Typically, they are operated with fully open orifices and weirs (i.e., passive control). Active controls can improve the performance of these systems: orifices can be retrofitted with controlled valves and spillways can have controllable gates. The real-time optimal operation of its hydraulic devices can be achieved with techniques such as Model Predictive Control (MPC). A distributed quasi-2D hydrologic-hydrodynamic coupled with a reservoir flood routing model is developed and integrated with an MPC algorithm to estimate the operation of valves and movable gates. The control optimization problem is adapted to switch from a flood-related algorithm focusing on mitigating floods to a heuristic objective function that aims to increase the detention time when no inflow hydrographs are predicted. The case studies show the potential of applying the methods developed in a catchment in Sao Paulo, Brazil. The performance of MPC compared to alternatives with either fully or partially open valves and gates are tested. Comparisons with HEC-RAS 2D indicate volume and peak flow errors of approximately 1.4% and 0.91% for the watershed module. Simulating two consecutive 10-year storms shows that the MPC strategy can achieve peak flow reductions of 79%. In contrast, passive control has nearly half of the performance. A 1-year continuous simulation results show that the passive scenario with 25% of the valves opened can treat 12% more runoff compared to the developed MPC approach, with an average detention time of approximately 6 hours. For the MPC approach, the average detention time is nearly 14 hours indicating that both control techniques can treat similar volumes; however, the proxy water quality for the MPC approach is enhanced due to the longer detention times.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 10:** Directly informs the design of *Sponge-City Retention & Blue-Green Infrastructure Real-Time Control (RTC)*.
- **Guwahati Application:** Physically reduces peak runoff volume hitting central Guwahati by optimizing retention capacity across Silsako Beel, Deepor Beel, and GMDA Sponge City basins.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Sponge-City Retention & Blue-Green Infrastructure Real-Time Control (RTC)](../idea-10-sponge-city-rtc.md) > **Paper 1**
