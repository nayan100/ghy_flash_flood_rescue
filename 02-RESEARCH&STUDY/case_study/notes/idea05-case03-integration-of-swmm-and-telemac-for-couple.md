[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Case Studies](../README.md) > [1D-2D Sub-Surface Stormwater Digital Twin (SWMM) & Pump/Sluice Control](../idea-05-swmm-1d2d-drainage.md) > **Case Study 3**

# Integration of SWMM and TELEMAC for Coupled 1D-2D Urban Modeling (ICWMM)

## Metadata
- **Idea Track:** Idea 05 — [1D-2D Sub-Surface Stormwater Digital Twin (SWMM) & Pump/Sluice Control](../idea-05-swmm-1d2d-drainage.md)
- **Observed Page Title:** Integration of SWMM and TELEMAC for Coupled 1D/2D Modeling
- **Verified Source URL:** [https://www.icwmm.org/Archive/2026-C035-03/integration-of-swmm-and-telemac-for-coupled-1d-2d-modeling](https://www.icwmm.org/Archive/2026-C035-03/integration-of-swmm-and-telemac-for-coupled-1d-2d-modeling)

---

## Operational Summary & Key Facts
**Overview:** Urban flood modeling increasingly requires the integration of one-dimensional hydraulic networks with high-resolution two-dimensional surface flow si…

**Source Excerpt:** Urban flood modeling increasingly requires the integration of one-dimensional hydraulic networks with high-resolution two-dimensional surface flow simulations. This paper presents a robust 1D/2D coupling framework that integrates the EPA SWMM engine with the TELEMAC hydrodynamic modeling system. The framework enables dynamic, two-way exchange between 1D networks and 2D surface domains using physically based hydraulic relationships. SWMM junctions, storage units, and outfalls are connected to designated TELEMAC source points through configurable structures, including orifices, weirs, pumps, outlets, outfalls, and direct runoff transfer. Exchange flows are governed by standard head-based discharge equations and embedded within the TELEMAC time-stepping loop. A custom C-based bridge provides native access to the official 64-bit EPA SWMM dynamic link library without recompilation, ensuring numerical consistency and long-term maintainability. More than 35 Fortran modules were developed or e

---

## Lessons Learned & Adaptation for Guwahati
- **Why It Matters for Guwahati:** Directly addresses Guwahati's core hydraulic bottleneck when high Brahmaputra river stages force Bharalu outfall sluice closures, trapping internal runoff.
- **Implementation Considerations:** Replicating this case in Guwahati requires coordinating with ASDMA/GMDA/GMC (and integrating with the existing LODESTAR / FLEWS ecosystem), accounting for intense southwest monsoon rainfall (June–September), Meghalaya foothill sediment runoff, and Brahmaputra backwater effects.
- **Complexity & Budget Benchmark:** Very High (10–18 mos) | ₹3.5 – ₹7.0 Cr ($410k–$825k) | High Engineering ROI (3–5×).

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Case Studies](../README.md) > [1D-2D Sub-Surface Stormwater Digital Twin (SWMM) & Pump/Sluice Control](../idea-05-swmm-1d2d-drainage.md) > **Case Study 3**
