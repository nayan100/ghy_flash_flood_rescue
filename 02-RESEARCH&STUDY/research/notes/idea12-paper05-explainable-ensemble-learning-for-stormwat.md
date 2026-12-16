[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [City-Wide Drainage Asset Digital Twin & Desilting/Blockage Maintenance Registry](../idea-12-drainage-asset-twin-desilting.md) > **Paper 5**

# Explainable Ensemble Learning for Stormwater-Drainage Failure Prediction under Nonstationary Extreme Precipitation: Integrating LiDAR, Land-Cover, Soil, and Infrastructure Data

## Metadata
- **Idea Track:** Idea 12 — [City-Wide Drainage Asset Digital Twin & Desilting/Blockage Maintenance Registry](../idea-12-drainage-asset-twin-desilting.md)
- **Authors:** Sumaiya Sadmeen Misty
- **Year:** 2024
- **Venue / Publisher:** American Journal of Advanced Technology and Engineering Solutions
- **DOI:** https://doi.org/10.63125/6s60f508
- **Citation Count (OpenAlex):** 10
- **Key Topics:** Impervious surface, Terrain, Drainage, Geospatial analysis, Environmental science
- **Verified PDF Link:** [https://ajates-scholarly.com/index.php/ajates/article/download/122/117](https://ajates-scholarly.com/index.php/ajates/article/download/122/117)

---

## Abstract / Core Technical Summary
This study addresses the growing problem of stormwater-drainage failure under nonstationary extreme precipitation, where conventional rainfall-based or single-factor assessments may not adequately represent the combined effects of terrain, land cover, soil hydrology, infrastructure condition, and changing rainfall extremes. The purpose of the research is to develop and empirically evaluate an explainable ensemble-learning framework for predicting Stormwater-Drainage Failure Susceptibility (SDFS) by integrating LiDAR-derived terrain and surface characteristics (LDTSC), Land-Cover and Imperviousness Conditions (LCIC), Soil Infiltration and Hydrologic Characteristics (SIHC), Stormwater-Drainage Infrastructure Condition (SDIC), and extreme-precipitation variables. A quantitative, cross-sectional, explanatory-predictive case-study design was employed within a selected urban drainage catchment using purposive sampling, structured expert questionnaires, and multimodal geospatial and infrastructure data. Of 320 questionnaires distributed, 306 were returned and 294 were valid, while 48 drainage subcatchments formed the analytical spatial cases. Data analysis combined descriptive statistics, reliability and validity testing, Pearson correlation, multiple regression, Random Forest, XGBoost, LightGBM, ensemble learning, cross-validation, and SHAP-based explainability. SDFS recorded M = 4.21, SD = 0.52, while SDIC showed the strongest correlation with SDFS, r = .76, p < .001, followed by LCIC, r = .72, LDTSC, r = .68, and SIHC, r = .65, all p < .001. The regression model explained 70.3% of SDFS variance, R² = .703, adjusted R² = .699, F (4,289) = 171.42, p < .001, with SDIC the strongest predictor, β = .33. The final ensemble achieved 93% accuracy, .92 precision, .94 recall, .93 F1-score, and ROC-AUC = .97, outperforming the best individual model. SHAP analysis identified reduced drainage capacity, flow accumulation, impervious surface proportion, depression depth, and extreme rainfall intensity as the leading contributors to predicted failure. The findings imply that integrated, interpretable multimodal prediction can strengthen drainage-risk prioritization, infrastructure maintenance, urban flood preparedness, and climate-resilient stormwater planning for municipalities facing increasingly uncertain and spatially heterogeneous rainfall conditions.

---

## Relevance to Guwahati Zoomed-In Proposal (Sensors + Asset Twin)
- **Contribution to Idea 12:** Directly informs [City-Wide Drainage Asset Digital Twin & Desilting/Blockage Maintenance Registry](../idea-12-drainage-asset-twin-desilting.md) and the [Two-Pillar Guwahati Proposal](../../../01-SUMMARY/proposal-20261215-205429.md).
- **Guwahati Application:** Attacks Guwahati's core root cause (clogged drains & silted culverts) and prevents registry staleness by tying contractor billing to photo-verified mobile GIS ticket closure.
- **3D Digital Twin Integration:** Feeds directly into the CesiumJS 3D city view—either via real-time telemetry alerts / fouling flags (Idea 11) or asset blockage scores & desilting schedules (Idea 12).

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [City-Wide Drainage Asset Digital Twin & Desilting/Blockage Maintenance Registry](../idea-12-drainage-asset-twin-desilting.md) > **Paper 5**
