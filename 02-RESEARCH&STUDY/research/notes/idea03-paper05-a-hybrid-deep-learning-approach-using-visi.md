[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md) > **Paper 5**

# A Hybrid Deep Learning Approach Using Vision Transformer and U-Net for Flood Segmentation

## Metadata
- **Idea Track:** Idea 03 — [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md)
- **Authors:** Cyreneo S. Dofitas, Yong‐Woon Kim, Yung-Cheol Byun
- **Year:** 2026
- **Venue / Publisher:** Computers, Materials & Continua
- **DOI:** https://doi.org/10.32604/cmc.2025.069374
- **Citation Count (OpenAlex):** 8
- **Key Topics:** Deep learning, Segmentation, Artificial intelligence, Computer science, Convolutional neural network
- **Verified PDF Link:** [https://cdn.techscience.cn/files/cmc/2025/TSP_CMC-86-2/TSP_CMC_69374/TSP_CMC_69374.pdf](https://cdn.techscience.cn/files/cmc/2025/TSP_CMC-86-2/TSP_CMC_69374/TSP_CMC_69374.pdf)

---

## Abstract / Core Technical Summary
Recent advances in deep learning have significantly improved flood detection and segmentation from aerial and satellite imagery. However, conventional convolutional neural networks (CNNs) often struggle in complex flood scenarios involving reflections, occlusions, or indistinct boundaries due to limited contextual modeling. To address these challenges, we propose a hybrid flood segmentation framework that integrates a Vision Transformer (ViT) encoder with a U-Net decoder, enhanced by a novel Flood-Aware Refinement Block (FARB). The FARB module improves boundary delineation and suppresses noise by combining residual smoothing with spatial-channel attention mechanisms. We evaluate our model on a UAV-acquired flood imagery dataset, demonstrating that the proposed ViT-UNet+FARB architecture outperforms existing CNN and Transformer-based models in terms of accuracy and mean Intersection over Union (mIoU). Detailed ablation studies further validate the contribution of each component, confirming that the FARB design significantly enhances segmentation quality. To its better performance and computational efficiency, the proposed framework is well-suited for flood monitoring and disaster response applications, particularly in resource-constrained environments.

---

## Relevance to Guwahati Flash Flood & 3D Near-Real-Time Solution
- **Contribution to Idea 03:** Directly informs the design of *Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing*.
- **Guwahati Application:** Zero new pole construction across Guwahati Smart City camera corridors; spots flash waterlogging on GS Road/Chandmari and garbage chokes along Bharalu and Bahini bridges.
- **3D Near-Real-Time Integration:** Outputs from this methodology can feed or accelerate the city-wide 3D digital twin pipeline (CesiumJS / Deck.gl + 3D Tiles) through structured spatial grids, sensor telemetry, or rapid surrogate inference.

---
[Home](../../../Readme.md) > [02-RESEARCH&STUDY](../../README.md) > [Research](../README.md) > [Edge-AI CCTV & Computer Vision Water-Depth & Trash-Blockage Sensing](../idea-03-cctv-computer-vision.md) > **Paper 5**
