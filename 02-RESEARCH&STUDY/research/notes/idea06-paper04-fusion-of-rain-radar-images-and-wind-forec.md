[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [X-Band Weather Radar & Satellite-Fusion Convective Rainfall Nowcasting](../idea-06-xband-radar-nowcasting.md) > **Paper 4**

# Fusion of Rain Radar Images and Wind Forecasts in a Deep Learning Model Applied to Rain Nowcasting

## Metadata
- **Idea Track:** Idea 06 — [X-Band Weather Radar & Satellite-Fusion Convective Rainfall Nowcasting](../idea-06-xband-radar-nowcasting.md)
- **Authors:** Vincent Bouget, Dominique Béréziat, Julien Brajard, Anastase Charantonis, Arthur Filoche
- **Year:** 2021
- **Venue / Publisher:** Remote Sensing
- **DOI:** https://doi.org/10.3390/rs13020246
- **Citation Count (OpenAlex):** 69
- **Key Topics:** Nowcasting, Quantitative precipitation forecast, Radar, Meteorology, Precipitation
- **Verified PDF Link:** [https://mdpi-res.com/d_attachment/remotesensing/remotesensing-13-00246/article_deploy/remotesensing-13-00246.pdf?version=1610521279](https://mdpi-res.com/d_attachment/remotesensing/remotesensing-13-00246/article_deploy/remotesensing-13-00246.pdf?version=1610521279)

---

## Abstract / Core Technical Summary
Short- or mid-term rainfall forecasting is a major task with several environmental applications such as agricultural management or flood risk monitoring. Existing data-driven approaches, especially deep learning models, have shown significant skill at this task, using only rainfall radar images as inputs. In order to determine whether using other meteorological parameters such as wind would improve forecasts, we trained a deep learning model on a fusion of rainfall radar images and wind velocity produced by a weather forecast model. The network was compared to a similar architecture trained only on radar data, to a basic persistence model and to an approach based on optical flow. Our network outperforms by 8% the F1-score calculated for the optical flow on moderate and higher rain events for forecasts at a horizon time of 30 min. Furthermore, it outperforms by 7% the same architecture trained using only rainfall radar images. Merging rain and wind data has also proven to stabilize the training process and enabled significant improvement especially on the difficult-to-predict high precipitation rainfalls.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 06:** Directly informs the design of *X-Band Weather Radar & Satellite-Fusion Convective Rainfall Nowcasting*.
- **Guwahati Application:** Captures hyper-local convective cloudbursts over the Meghalaya plateau foothills south of Guwahati before hill runoff surges down Bahini and Basistha.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [X-Band Weather Radar & Satellite-Fusion Convective Rainfall Nowcasting](../idea-06-xband-radar-nowcasting.md) > **Paper 4**
