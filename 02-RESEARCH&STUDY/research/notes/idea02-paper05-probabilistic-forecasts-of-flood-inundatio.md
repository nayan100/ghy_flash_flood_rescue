[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 5**

# Probabilistic Forecasts of Flood Inundation Maps Using Surrogate Models

## Metadata
- **Idea Track:** Idea 02 — [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md)
- **Authors:** André D. L. Zanchetta, Paulin Coulibaly
- **Year:** 2022
- **Venue / Publisher:** Geosciences
- **DOI:** https://doi.org/10.3390/geosciences12110426
- **Citation Count (OpenAlex):** 5
- **Key Topics:** Replicate, Probabilistic logic, Flood myth, Environmental science, Precipitation
- **Verified PDF Link:** [https://mdpi-res.com/d_attachment/geosciences/geosciences-12-00426/article_deploy/geosciences-12-00426.pdf?version=1669033048](https://mdpi-res.com/d_attachment/geosciences/geosciences-12-00426/article_deploy/geosciences-12-00426.pdf?version=1669033048)

---

## Abstract / Core Technical Summary
The use of data-driven surrogate models to produce deterministic flood inundation maps in a timely manner has been investigated and proposed as an additional component for flood early warning systems. This study explores the potential of such surrogate models to forecast multiple inundation maps in order to generate probabilistic outputs and assesses the impact of including quantitative precipitation forecasts (QPFs) in the set of predictors. The use of a k-fold approach for training an ensemble of flood inundation surrogate models that replicate the behavior of a physics-based hydraulic model is proposed. The models are used to forecast the inundation maps resulting from three out-of-the-dataset intense rainfall events both using and not using QPFs as a predictor, and the outputs are compared against the maps produced by a physics-based hydrodynamic model. The results show that the k-fold ensemble approach has the potential to capture the uncertainties related to the process of surrogating a hydrodynamic model. Results also indicate that the inclusion of the QPFs has the potential to increase the sharpness, with the tread-off also increasing the bias of the forecasts issued for lead times longer than 2 h.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 02:** Directly informs the design of *Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting*.
- **Guwahati Application:** Overcomes the multi-hour compute bottleneck of physics solvers during sudden Meghalaya foothill cloudbursts, giving ASDMA and GMDA sub-minute 1–3 hour depth forecasts.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Physics-Informed & Graph Neural Network (PINN/GNN) Surrogate 3D Forecasting](../idea-02-pinn-gnn-surrogate.md) > **Paper 5**
