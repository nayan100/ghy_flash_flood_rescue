[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 1**

# Rapid Flood Inundation Forecast Using Fourier Neural Operator

## Metadata
- **Idea Track:** Idea 02 — [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md)
- **Authors:** Alexander Y. Sun, Zhi Li, Wonhyun Lee, Qixing Huang, Bridget R. Scanlon, Clint N. Dawson
- **Year:** 2023
- **Venue / Publisher:** IEEE International Conference on Computer Vision Workshops
- **DOI:** https://doi.org/10.1109/iccvw60793.2023.00401
- **Citation Count (OpenAlex):** 47
- **Key Topics:** Flood myth, Predictability, Storm, Baseline (sea), Computer science
- **Verified PDF Link:** [https://arxiv.org/pdf/2307.16090](https://arxiv.org/pdf/2307.16090)

---

## Abstract / Core Technical Summary
Flood inundation forecast provides critical information for emergency planning before and during flood events. Real time flood inundation forecast tools are still lacking. High-resolution hydrodynamic modeling has become more accessible in recent years, however, predicting flood extents at the street and building levels in real-time is still computationally demanding. Here we present a hybrid process-based and data-driven machine learning (ML) approach for flood extent and inundation depth prediction. We used the Fourier neural operator (FNO), a highly efficient ML method, for surrogate modeling. The FNO model is demonstrated over an urban area in Houston (Texas, U.S.) by training using simulated water depths (in 15-min intervals) from six historical storm events and then tested over two holdout events. Results show FNO outperforms the baseline U-Net model. It maintains high predictability at all lead times tested (up to 3 hrs) and performs well when applying to new sites, suggesting strong generalization skill.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 02:** Directly informs the design of *Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting*.
- **Guwahati Application:** Overcomes the multi-hour compute bottleneck of physics solvers during sudden Meghalaya foothill cloudbursts, giving ASDMA and GMDA sub-minute 1–3 hour depth forecasts.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 1**
