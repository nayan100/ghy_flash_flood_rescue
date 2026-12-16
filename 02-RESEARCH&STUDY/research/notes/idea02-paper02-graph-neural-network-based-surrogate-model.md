[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 2**

# Graph neural network-based surrogate modelling for real-time hydraulic prediction of urban drainage networks

## Metadata
- **Idea Track:** Idea 02 — [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md)
- **Authors:** Zhiyu Zhang, Wenchong Tian, Chenkaixiang Lu, Zhenliang Liao, Zhiguo Yuan
- **Year:** 2024
- **Venue / Publisher:** Water Research
- **DOI:** https://doi.org/10.1016/j.watres.2024.122142
- **Citation Count (OpenAlex):** 104
- **Key Topics:** Surrogate model, Drainage, Computer science, Artificial neural network, Interpretability
- **Verified PDF Link:** [https://arxiv.org/pdf/2404.10324](https://arxiv.org/pdf/2404.10324)

---

## Abstract / Core Technical Summary
Physics-based models are computationally time-consuming and infeasible for real-time scenarios of urban drainage networks, and a surrogate model is needed to accelerate the online predictive modelling. Fully-connected neural networks (NNs) are potential surrogate models, but may suffer from low interpretability and efficiency in fitting complex targets. Owing to the state-of-the-art modelling power of graph neural networks (GNNs) and their match with urban drainage networks in the graph structure, this work proposes a GNN-based surrogate of the flow routing model for the hydraulic prediction problem of drainage networks, which regards recent hydraulic states as initial conditions, and future runoff and control policy as boundary conditions. To incorporate hydraulic constraints and physical relationships into drainage modelling, physics-guided mechanisms are designed on top of the surrogate model to restrict the prediction variables with flow balance and flooding occurrence constraints. According to case results in a stormwater network, the GNN-based model is more cost-effective with better hydraulic prediction accuracy than the NN-based model after equal training epochs, and the designed mechanisms further limit prediction errors with interpretable domain knowledge. As the model structure adheres to the flow routing mechanisms and hydraulic constraints in urban drainage networks, it provides an interpretable and effective solution for data-driven surrogate modelling. Simultaneously, the surrogate model accelerates the predictive modelling of urban drainage networks for real-time use compared with the physics-based model.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 02:** Directly informs the design of *Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting*.
- **Guwahati Application:** Overcomes the multi-hour compute bottleneck of physics solvers during sudden Meghalaya foothill cloudbursts, giving ASDMA and GMDA sub-minute 1–3 hour depth forecasts.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 2**
