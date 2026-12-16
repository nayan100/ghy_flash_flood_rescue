[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md) > **Paper 3**

# Urban Waterlogging Monitoring and Recognition in Low-Light Scenarios Using Surveillance Videos and Deep Learning

## Metadata
- **Idea Track:** Idea 03 — [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md)
- **Authors:** Jian Zhao, Xing Wang, Cuiyan Zhang, Jing Hu, Jiaquan Wan, Lu Cheng
- **Year:** 2025
- **Venue / Publisher:** Water
- **DOI:** https://doi.org/10.3390/w17050707
- **Citation Count (OpenAlex):** 21
- **Key Topics:** Waterlogging (archaeology), Video monitoring, Deep learning, Environmental science, Computer science
- **Verified PDF Link:** [https://mdpi-res.com/d_attachment/water/water-17-00707/article_deploy/water-17-00707.pdf?version=1740729507](https://mdpi-res.com/d_attachment/water/water-17-00707/article_deploy/water-17-00707.pdf?version=1740729507)

---

## Abstract / Core Technical Summary
With the intensification of global climate change, extreme precipitation events are occurring more frequently, making the monitoring and management of urban flooding a critical global issue. Urban surveillance camera sensor networks, characterized by their large-scale deployment, rapid data transmission, and low cost, have emerged as a key complement to traditional remote sensing techniques. These networks offer new opportunities for high-spatiotemporal-resolution urban flood monitoring, enabling real-time, localized observations that satellite and aerial systems may not capture. However, in low-light environments—such as during nighttime or heavy rainfall—the image features of flooded areas become more complex and variable, posing significant challenges for accurate flood detection and timely warnings. To address these challenges, this study develops an imaging model tailored to flooded areas under low-light conditions and proposes an invariant feature extraction model for flooding areas within surveillance videos. By using extracted image features (i.e., brightness and invariant features of flooded areas) as inputs, a deep learning-based flood segmentation model is built on the U-Net architecture. A new low-light surveillance flood image dataset, named UWs, is constructed for training and testing the model. The experimental results demonstrate the efficacy of the proposed method, achieving an mRecall of 0.88, an mF1_score of 0.91, and an mIoU score of 0.85. These results significantly outperform the comparison algorithms, including LRASPP, DeepLabv3+ with MobileNet and ResNet backbones, and the classic DeepLabv3+, with improvements of 4.9%, 3.0%, and 4.4% in mRecall, mF1_score, and mIoU, respectively, compared to Res-UNet. Additionally, the method maintains its strong performance in real-world tests, and it is also effective for daytime flood monitoring, showcasing its robustness for all-weather applications. The findings of this study provide solid support for the development of an all-weather urban surveillance camera flood monitoring network, with significant practical value for enhancing urban emergency management and disaster reduction efforts.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 03:** Directly informs the design of *Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing*.
- **Guwahati Application:** Zero new pole construction across Guwahati Smart City camera corridors; spots flash waterlogging on GS Road/Chandmari and garbage chokes along Bharalu and Bahini bridges.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md) > **Paper 3**
