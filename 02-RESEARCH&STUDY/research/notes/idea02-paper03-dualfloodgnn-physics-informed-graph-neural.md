[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 3**

# DUALFloodGNN: Physics-informed Graph Neural Network for Operational Flood Modeling

## Metadata
- **Idea Track:** Idea 02 — [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md)
- **Authors:** Carlo Malapad Acosta, Herath Mudiyanselage Viraj Vidura Herath, Jia Yu Lim, Abhishek Saha, Sanka Rasnayaka, Lucy Amanda Marshall
- **Year:** 2026
- **Venue / Publisher:** International Joint Conference on Artificial Intelligence
- **DOI:** https://doi.org/10.24963/ijcai.2026/713
- **Citation Count (OpenAlex):** 11
- **Key Topics:** Computer science, Flood myth, Autoregressive model, Artificial neural network, Graph
- **Verified PDF Link:** [https://ijcai.org/proceedings/2026/0713.pdf](https://ijcai.org/proceedings/2026/0713.pdf)

---

## Abstract / Core Technical Summary
Flood models inform strategic disaster management by simulating the spatiotemporal hydrodynamics of flooding. While physics-based numerical flood models are accurate, their substantial computational cost limits their use in operational settings where rapid predictions are essential. Models designed with graph neural networks (GNNs) provide both speed and accuracy while having the ability to process unstructured spatial domains. Given its flexible input and architecture, GNNs can be leveraged alongside physics-informed techniques with ease, significantly improving interpretability and generalizability. We introduce a novel flood GNN architecture, DUALFloodGNN, which embeds physical constraints at both global and local scales through explicit loss terms. The model jointly predicts water volume at nodes and flow along edges through a shared message-passing framework. To improve performance for autoregressive inference, model training is conducted with a multi-step loss enhanced with dynamic curriculum learning. Compared with standard GNN architectures and state-of-the-art GNN flood models, DUALFloodGNN achieves substantial improvements in predicting multiple hydrologic variables (e.g., water volume, flow, and depth) while maintaining high computational efficiency. The model is open sourced at https://github.com/acostacos/dual_flood_gnn. The dataset is open sourced at https://doi.org/10.25910/9xav-0s86.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 02:** Directly informs the design of *Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting*.
- **Guwahati Application:** Overcomes the multi-hour compute bottleneck of physics solvers during sudden Meghalaya foothill cloudbursts, giving ASDMA and GMDA sub-minute 1–3 hour depth forecasts.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 3**
