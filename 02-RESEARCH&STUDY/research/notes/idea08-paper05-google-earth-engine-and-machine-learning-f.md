[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Sentinel-1 SAR Earth Observation & UAV Rapid Photogrammetry Calibration](../idea-08-sar-uav-mapping.md) > **Paper 5**

# Google Earth Engine and Machine Learning for Flash Flood Exposure Mapping—Case Study: Tetouan, Morocco

## Metadata
- **Idea Track:** Idea 08 — [Sentinel-1 SAR Earth Observation & UAV Rapid Photogrammetry Calibration](../idea-08-sar-uav-mapping.md)
- **Authors:** El Mehdi Sellami, Hassan Rhinane
- **Year:** 2024
- **Venue / Publisher:** Geosciences
- **DOI:** https://doi.org/10.3390/geosciences14060152
- **Citation Count (OpenAlex):** 37
- **Key Topics:** Flash flood, Flood myth, Flash (photography), Earth (classical element), Computer science
- **Verified PDF Link:** [https://mdpi-res.com/d_attachment/geosciences/geosciences-14-00152/article_deploy/geosciences-14-00152-v2.pdf?version=1717550453](https://mdpi-res.com/d_attachment/geosciences/geosciences-14-00152/article_deploy/geosciences-14-00152-v2.pdf?version=1717550453)

---

## Abstract / Core Technical Summary
Recently, the earth’s climate has changed considerably, leading to several hazards, including flash floods (FFs). This study aims to introduce an innovative approach to mapping and identifying FF exposure in the city of Tetouan, Morocco. To address this problem, the study uses different machine learning methods applied to remote sensing imagery within the Google Earth Engine (GEE) platform. To achieve this, the first phase of this study was to map land use and land cover (LULC) using Random Forest (RF), a Support Vector Machine (SVM), and Classification and Regression Trees (CART). By comparing the results of five composite methods (mode, maximum, minimum, mean, and median) based on Sentinel images, LULC was generated for each method. In the second phase, the precise LULC was used as a related factor to others (Stream Power Index (SPI), Topographic Position Index (TPI), Slope, Profile Curvature, Plan Curvature, Aspect, Elevation, and Topographic Wetness Index (TWI)). In addition to 2024 non-flood and flood points to predict and detect FF susceptibility, 70% of the dataset was used to train the model by comparing different algorithms (RF, SVM, Logistic Regression (LR), Multilayer Perceptron (MLP), and Naive Bayes (NB)); the rest of the dataset (30%) was used for evaluation. Model performance was evaluated by five-fold cross-validation to assess the model’s ability on new data using metrics such as precision, score, kappa index, recall, and the receiver operating characteristic (ROC) curve. In the third phase, the high FF susceptibility areas were analyzed for two-way validation with inundated areas generated from Sentinel-1 SAR imagery with coherent change detection (CDD). Finally, the validated inundation map was intersected with the LULC areas and population density for FF exposure and assessment. The initial results of this study in terms of LULC mapping showed that the most appropriate method in this research region is the use of an SVM trained on a mean composite. Similarly, the results of the FF susceptibility assessment showed that the RF algorithm performed best with an accuracy of 96%. In the final analysis, the FF exposure map showed that 2465 hectares were affected and 198,913 inhabitants were at risk. In conclusion, the proposed approach not only allows us to assess the impact of FF in this study area but also provides a versatile approach that can be applied in different regions around the world and can help decision-makers plan FF mitigation strategies.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 08:** Directly informs the design of *Sentinel-1 SAR Earth Observation & UAV Rapid Photogrammetry Calibration*.
- **Guwahati Application:** Provides the 1 m bare-earth DTM prerequisite for 3D flood visualization and tracks monsoon siltation and encroachment across Deepor Beel and Silsako Beel.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Sentinel-1 SAR Earth Observation & UAV Rapid Photogrammetry Calibration](../idea-08-sar-uav-mapping.md) > **Paper 5**
