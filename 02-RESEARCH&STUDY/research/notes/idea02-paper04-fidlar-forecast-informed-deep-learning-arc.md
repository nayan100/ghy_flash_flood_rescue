[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 4**

# FIDLAR: Forecast-Informed Deep Learning Architecture for Flood Mitigation

## Metadata
- **Idea Track:** Idea 02 — [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md)
- **Authors:** Jimeng Shi, Zeda Yin, Arturo S. León, Jayantha T. B. Obeysekera, Giri Narasimhan
- **Year:** 2025
- **Venue / Publisher:** Proceedings of the AAAI Conference on Artificial Intelligence
- **DOI:** https://doi.org/10.1609/aaai.v39i27.35059
- **Citation Count (OpenAlex):** 8
- **Key Topics:** Architecture, Flood myth, Computer science, Deep learning, Artificial intelligence
- **Verified PDF Link:** [https://arxiv.org/pdf/2402.13371](https://arxiv.org/pdf/2402.13371)

---

## Abstract / Core Technical Summary
In coastal river systems, floods, often during major storms or king tides, severely threaten lives and property. However, hydraulic structures such as dams, gates, pumps, and reservoirs exist in these river systems, and these floods can be mitigated or even prevented by strategically releasing water before extreme weather events. A standard approach used by local water management agencies is the “rule-based” method, which specifies predetermined water prereleases based on historical human experience, but which tends to result in excessive or inadequate water release. Iterative optimization methods that rely on detailed physics-based models for prediction are an alternative approach. Whereas, such methods tend to be computationally intensive, requiring hours or even days to solve the problem optimally. In this paper, we propose a Forecast Informed Deep Learning Architecture, FIDLAR, to achieve rapid and near-optimal flood management with precise water prereleases. FIDLAR seamlessly integrates two neural network modules: one called the Flood Manager, which is responsible for generating water pre-release schedules, and another called the Flood Evaluator, which evaluates those generated schedules. The Evaluator module is pre-trained separately, and its gradient-based feedback is utilized to train the Manager model, ensuring near-optimal water pre-releases. We have conducted experiments with a flood-prone coastal area in South Florida. Results show that FIDLAR is several orders of magnitude faster than currently used physics-based approaches while outperforming baseline methods with improved water pre-release schedules.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 02:** Directly informs the design of *Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting*.
- **Guwahati Application:** Overcomes the multi-hour compute bottleneck of physics solvers during sudden Meghalaya foothill cloudbursts, giving ASDMA and GMDA sub-minute 1–3 hour depth forecasts.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 4**
