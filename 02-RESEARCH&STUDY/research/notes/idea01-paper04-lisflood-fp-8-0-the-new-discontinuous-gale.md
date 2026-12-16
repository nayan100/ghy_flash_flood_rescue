[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [City-Wide 3D Digital Twin with GPU-Accelerated Hydrodynamic Nowcasting](../idea-01-3d-digital-twin.md) > **Paper 4**

# LISFLOOD-FP 8.0: the new discontinuous Galerkin shallow-water solver for multi-core CPUs and GPUs

## Metadata
- **Idea Track:** Idea 01 — [City-Wide 3D Digital Twin with GPU-Accelerated Hydrodynamic Nowcasting](../idea-01-3d-digital-twin.md)
- **Authors:** James Shaw, Georges Kesserwani, Jeffrey Charles Neal, Paul Bates, Mohammad Kazem Sharifian
- **Year:** 2021
- **Venue / Publisher:** Geoscientific model development
- **DOI:** https://doi.org/10.5194/gmd-14-3577-2021
- **Citation Count (OpenAlex):** 154
- **Key Topics:** Solver, Shallow water equations, Discontinuous Galerkin method, Computer science, Parallel computing
- **Verified PDF Link:** [https://gmd.copernicus.org/articles/14/3577/2021/gmd-14-3577-2021.pdf](https://gmd.copernicus.org/articles/14/3577/2021/gmd-14-3577-2021.pdf)

---

## Abstract / Core Technical Summary
LISFLOOD-FP 8.0 includes second-order discontinuous Galerkin (DG2) and first-order finite-volume (FV1) solvers of the two-dimensional shallow-water equations for modelling a wide range of flows, including rapidly propagating, supercritical flows, shock waves or flows over very smooth surfaces. The solvers are parallelised on multi-core CPU and Nvidia GPU architectures and run existing LISFLOOD-FP modelling scenarios without modification. These new, fully two-dimensional solvers are available alongside the existing local inertia solver (called ACC), which is optimised for multi-core CPUs and integrates with the LISFLOOD-FP sub-grid channel model. The predictive capabilities and computational scalability of the new DG2 and FV1 solvers are studied for two Environment Agency benchmark tests and a real-world fluvial flood simulation driven by rainfall across a 2500 km 2 catchment. DG2's second-order-accurate, piecewise-planar representation of topography and flow variables enables predictions on coarse grids that are competitive with FV1 and ACC predictions on 2–4 times finer grids, particularly where river channels are wider than half the grid spacing. Despite the simplified formulation of the local inertia solver, ACC is shown to be spatially second-order-accurate and yields predictions that are close to DG2. The DG2-CPU and FV1-CPU solvers achieve near-optimal scalability up to 16 CPU cores and achieve greater efficiency on grids with fewer than 0.1 million elements. The DG2-GPU and FV1-GPU solvers are most efficient on grids with more than 1 million elements, where the GPU solvers are 2.5–4 times faster than the corresponding 16-core CPU solvers. LISFLOOD-FP 8.0 therefore marks a new step towards operational DG2 flood inundation modelling at the catchment scale. LISFLOOD-FP 8.0 is freely available under the GPL v3 license, with additional documentation and case studies at https://www.seamlesswave.com/LISFLOOD8.0 (last access: 2 June 2021).

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 01:** Directly informs the design of *City-Wide 3D Digital Twin with GPU-Accelerated Hydrodynamic Nowcasting*.
- **Guwahati Application:** Essential for visualizing saucer-shaped wards (Anil Nagar, Nabin Nagar, Zoo Road, GS Road) in 3D, checking ground-floor inundation thresholds, and running what-if drain/sluice simulations.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [City-Wide 3D Digital Twin with GPU-Accelerated Hydrodynamic Nowcasting](../idea-01-3d-digital-twin.md) > **Paper 4**
