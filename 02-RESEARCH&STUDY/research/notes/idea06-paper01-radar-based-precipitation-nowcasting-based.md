[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [X-Band Weather Radar & Satellite-Fusion Convective Rainfall Nowcasting](../idea-06-xband-radar-nowcasting.md) > **Paper 1**

# Radar-Based Precipitation Nowcasting Based on Improved U-Net Model

## Metadata
- **Idea Track:** Idea 06 — [X-Band Weather Radar & Satellite-Fusion Convective Rainfall Nowcasting](../idea-06-xband-radar-nowcasting.md)
- **Authors:** Youwei Tan, Ting Zhang, Leijing Li, Jianzhu Li
- **Year:** 2024
- **Venue / Publisher:** Remote Sensing
- **DOI:** https://doi.org/10.3390/rs16101681
- **Citation Count (OpenAlex):** 27
- **Key Topics:** Nowcasting, Remote sensing, Precipitation, Radar, Net (polyhedron)
- **Verified PDF Link:** [https://mdpi-res.com/d_attachment/remotesensing/remotesensing-16-01681/article_deploy/remotesensing-16-01681.pdf?version=1715248442](https://mdpi-res.com/d_attachment/remotesensing/remotesensing-16-01681/article_deploy/remotesensing-16-01681.pdf?version=1715248442)

---

## Abstract / Core Technical Summary
Rainfall nowcasting is the basis of extreme rainfall monitoring, flood prevention, and water resource scheduling. Based on the structural features of the U-Net model, we proposed the Double Recurrent Residual Attention Gates U-Net (DR2A-UNet) deep-learning model to carry out radar echo extrapolation. The model was trained with mean square error (MSE) and balanced mean square error (BMSE) as loss functions, respectively. The dynamic Z-R relationship was applied for quantitative rainfall estimation. The reference U-Net model, U-Net++, and the ConvLSTM were used as control experiments to carry out radar echo extrapolation. The results showed that the model trained by BMSE had better extrapolation. For 1 h lead time, the rainfall nowcasted by each model could reflect the actual rainfall process. DR2A-UNet performed significantly better than other models for intense rainfall, with a higher extrapolation accuracy for echo intensity and variability processes. At the 2 h lead time, the nowcast accuracy of each model was significantly reduced, but the echo extrapolation and rainfall nowcasting of DR2A-UNet were better.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 06:** Directly informs the design of *X-Band Weather Radar & Satellite-Fusion Convective Rainfall Nowcasting*.
- **Guwahati Application:** Captures hyper-local convective cloudbursts over the Meghalaya plateau foothills south of Guwahati before hill runoff surges down Bahini and Basistha.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [X-Band Weather Radar & Satellite-Fusion Convective Rainfall Nowcasting](../idea-06-xband-radar-nowcasting.md) > **Paper 1**
