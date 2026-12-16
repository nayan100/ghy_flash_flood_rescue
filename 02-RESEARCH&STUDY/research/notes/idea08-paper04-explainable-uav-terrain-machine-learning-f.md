[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Sentinel-1 SAR Earth Observation & UAV Rapid Photogrammetry Calibration](../idea-08-sar-uav-mapping.md) > **Paper 4**

# Explainable UAV-Terrain Machine Learning for Urban Flood Susceptibility Mapping

## Metadata
- **Idea Track:** Idea 08 — [Sentinel-1 SAR Earth Observation & UAV Rapid Photogrammetry Calibration](../idea-08-sar-uav-mapping.md)
- **Authors:** Brown Joshua, Godstime Kadiri James, Innocent Ehiaguina Bello, Ajeyomi Adedoyin Samuel, Rekiya A. Idris, Onyedikachi J. Okeke
- **Year:** 2026
- **Venue / Publisher:** Indonesian Journal of Geography
- **DOI:** https://doi.org/10.22146/ijg.120126
- **Citation Count (OpenAlex):** 0
- **Key Topics:** Random forest, Artificial intelligence, Digital elevation model, Machine learning, Impervious surface
- **Verified PDF Link:** [https://journal.ugm.ac.id/ijg/article/download/120126/pdf](https://journal.ugm.ac.id/ijg/article/download/120126/pdf)

---

## Abstract / Core Technical Summary
AbstractUrban flooding is intensifying across rapidly growing sub-Saharan African cities because of climate change, inadequate planning, and poor drainage. In Port Harcourt, Nigeria, the scarcity of detailed, high-resolution flood maps constrains effective mitigation and urban management. This study is, to our knowledge, the first to combine very high-resolution unmanned aerial vehicle (UAV) terrain models (5 cm resolution, resampled to 2 m) with explainable ensemble machine learning and SHapley Additive exPlanations (SHAP) for urban flood susceptibility mapping in this densely built-up Niger Delta metropolis. A terrain- and land-use-focused geospatial artificial intelligence model was developed using a Gradient Boosting Classifier (GBC), Random Forest (RF), and Support Vector Classifier (SVC). UAV surveys provided 5 cm imagery, digital surface models, and digital terrain models, while 1,150 balanced flooded and non-flooded points were collected through field surveys. Eleven terrain, hydrological, and spectral predictors were extracted. The classifiers were trained with StratifiedGroupKFold cross-validation and grid search, with groups defined by profiled locations to prevent spatial leakage, and evaluated using accuracy, precision, recall, F1 score, ROC AUC, and Cohen’s Kappa. The GBC achieved the highest performance (accuracy 89.6%, ROC AUC 0.95, Kappa 0.79), outperforming RF (87.0%, 0.92, 0.74) and SVC (78.3%, 0.88, 0.56). SHAP confirmed that terrain-driven predictors, notably elevation difference and flow accumulation, dominated flood probability. Compared with medium-resolution satellite-based studies in similar Nigerian settings, this terrain-focused UAV approach with explainable ensemble learning yields higher accuracy and interpretability, supporting evidence-based flood mitigation and resilient urban planning.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 08:** Directly informs the design of *Sentinel-1 SAR Earth Observation & UAV Rapid Photogrammetry Calibration*.
- **Guwahati Application:** Provides the 1 m bare-earth DTM prerequisite for 3D flood visualization and tracks monsoon siltation and encroachment across Deepor Beel and Silsako Beel.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Sentinel-1 SAR Earth Observation & UAV Rapid Photogrammetry Calibration](../idea-08-sar-uav-mapping.md) > **Paper 4**
