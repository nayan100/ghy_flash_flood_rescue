[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md) > **Paper 1**

# Deep Learning Semantic Segmentation for Water Level Estimation Using Surveillance Camera

## Metadata
- **Idea Track:** Idea 03 — [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md)
- **Authors:** Nur Atirah Muhadi, Ahmad Fikri Abdullah, Siti Khairunniza Bejo, Muhammad Razif Mahadi, Ana Mijić
- **Year:** 2021
- **Venue / Publisher:** Applied Sciences
- **DOI:** https://doi.org/10.3390/app11209691
- **Citation Count (OpenAlex):** 110
- **Key Topics:** Computer science, Segmentation, Artificial intelligence, Spearman's rank correlation coefficient, Convolutional neural network
- **Verified PDF Link:** [https://mdpi-res.com/d_attachment/applsci/applsci-11-09691/article_deploy/applsci-11-09691-v2.pdf?version=1634892199](https://mdpi-res.com/d_attachment/applsci/applsci-11-09691/article_deploy/applsci-11-09691-v2.pdf?version=1634892199)

---

## Abstract / Core Technical Summary
The interest in visual-based surveillance systems, especially in natural disaster applications, such as flood detection and monitoring, has increased due to the blooming of surveillance technology. In this work, semantic segmentation based on convolutional neural networks (CNN) was proposed to identify water regions from the surveillance images. This work presented two well-established deep learning algorithms, DeepLabv3+ and SegNet networks, and evaluated their performances using several evaluation metrics. Overall, both networks attained high accuracy when compared to the measurement data but the DeepLabv3+ network performed better than the SegNet network, achieving over 90% for overall accuracy and IoU metrics, and around 80% for boundary F1 score (BF score), respectively. When predicting new images using both trained networks, the results show that both networks successfully distinguished water regions from the background but the outputs from DeepLabv3+ were more accurate than the results from the SegNet network. Therefore, the DeepLabv3+ network was used for practical application using a set of images captured at five consecutive days in the study area. The segmentation result and water level markers extracted from light detection and ranging (LiDAR) data were overlaid to estimate river water levels and observe the water fluctuation. River water levels were predicted based on the elevation from the predefined markers. The proposed water level framework was evaluated according to Spearman’s rank-order correlation coefficient. The correlation coefficient was 0.91, which indicates a strong relationship between the estimated water level and observed water level. Based on these findings, it can be concluded that the proposed approach has high potential as an alternative monitoring system that offers water region information and water level estimation for flood management and related activities.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 03:** Directly informs the design of *Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing*.
- **Guwahati Application:** Zero new pole construction across Guwahati Smart City camera corridors; spots flash waterlogging on GS Road/Chandmari and garbage chokes along Bharalu and Bahini bridges.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md) > **Paper 1**
