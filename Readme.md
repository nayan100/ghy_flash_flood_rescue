**Home**

# Guwahati City-Wide Near-Real-Time Flash Flood Solution — Knowledge Base

A structured research repository evaluating how to monitor, forecast, visualize in **near real-time 3D**, and mitigate urban flash floods in **Guwahati, Assam** (Bharalu, Bahini, Basistha, Deepor Beel, Silsako Beel, and Brahmaputra backwater dynamics).

---

## Executive Summary

- **Can we display city-wide flood data in near real-time in 3D?**  
  **Yes.** By pairing a **1–2 m bare-earth DTM** (UAV photogrammetry / LiDAR) + **OGC 3D Tiles** buildings in **CesiumJS / Deck.gl** with **GPU-accelerated 2D flood solvers** or **GNN/FNO neural surrogates (<1 s inference)** streaming water-depth textures/binary arrays, Guwahati (~216–328 km²) can render street-level 3D inundation at **60 FPS** with **1–5 minute updates**.
- **Scope Covered in This Repository:**
  - **10 Broad Solution Ideas + 2 Zoomed-In Operational Pillars (12 Tracks Total)** tailored to Guwahati's hill-valley-riverine hydrology
  - **60 Research Paper Notes** (5 verified direct PDFs per track)
  - **62 Case Study Notes** (5+ verified real-world deployments per track, including official ASDMA & NER-DRR Guwahati flood reports)
  - **10 Authority-Run Solutions** (ASDMA/GMDA/IITG LODESTAR, NESAC FLEWS, IFLOWS-Mumbai, CFLOWS-Chennai, Singapore PUB, Houston HCFWS, Tokyo, Bangkok, Copenhagen SURFF, Seoul)
  - **Combined Cost, Complexity, ROI, Pros & Cons**, a **Zoomed-In Sensor + Drainage Asset Twin Blueprint**, and a **3-Phase Guwahati Rollout Roadmap**

---

## Repository Navigation & Directory Index

```text
ghy_flash_flood_rescue/
├── Readme.md                                   # Home index, executive summary & breadcrumbs
├── 01-SUMMARY/
│   ├── README.md                               # Summary index
│   ├── problem_statement.md                    # Detailed Guwahati problem statement & 3D feasibility
│   ├── existing_solution.md                    # 10 authority-run urban/regional flood systems
│   ├── proposal-20261215-202050.md             # 10 ideas, cost/ROI/complexity matrix & roadmap
│   └── proposal-20261215-205429.md             # Zoomed-in 2-pillar sensor mesh + GMC asset twin proposal
├── 02-RESEARCH&STUDY/
│   ├── README.md                               # Research & Case Study hub
│   ├── research/
│   │   ├── README.md                           # Index of 60 research papers
│   │   ├── idea-01-*.md .. idea-12-*.md        # Per-idea research syntheses (12 files)
│   │   └── notes/                              # Individual paper notes (60 .md files)
│   └── case_study/
│       ├── README.md                           # Index of 62 case studies (incl. ASDMA reports)
│       ├── idea-01-*.md .. idea-12-*.md        # Per-idea case study syntheses (12 files)
│       └── notes/                              # Individual case study notes (62 .md files)
├── 03-PRESENTATION/
│   ├── README.md                               # Presentation hub, Canva import & Marp guide
│   ├── Smart_Drainage_Guwahati_AMTRON_Pilot.pptx # 14-slide Canva-importable presentation deck
│   ├── Smart_Drainage_Guwahati_AMTRON_Pilot.pdf  # Rendered 14-slide presentation PDF
│   ├── presentation_outline.md                 # 14-slide AMTRON Tech City Azara pitch (Marp-ready)
│   ├── pilot_bom_and_architecture.md           # Lean pilot BOM, 3D Lab specs & pump logic
│   └── assets/                                 # Maps, PoC photos & generated product/3D visuals
└── 04-PILOT/
    ├── README.md                               # 4-stage pilot roadmap, gates & stack matrix
    ├── phase-01-bare-sensors-esp.md            # Phase 1: Bare sensors + ESP32 serial check
    ├── phase-02-base-engine-lorawan.md         # Phase 2: Go engine + SX1278 LoRa + React HUD
    ├── phase-03-single-drain-e2e.md            # Phase 3: 1 real drain E2E + IN865 + Pump Relay
    ├── phase-04-techcity-full-rollout.md       # Phase 4: 20-node Tech City + 3D Holo Table + SMS/WA
    └── bom-and-cost-summary.md                 # Consolidated BOM ledger (no double counting)
```

---

## Quick Breadcrumb Links

### `01-SUMMARY`
- [Summary Hub](./01-SUMMARY/README.md)
- [Detailed Problem Statement & 3D Feasibility](./01-SUMMARY/problem_statement.md)
- [10 Existing Solutions Run by Authorities](./01-SUMMARY/existing_solution.md)
- [10-Idea Master Proposal, Budget, ROI & Roadmap](./01-SUMMARY/proposal-20261215-202050.md)
- [Zoomed-In Proposal: Drain Sensor Mesh + GMC Asset Digital Twin](./01-SUMMARY/proposal-20261215-205429.md)

### `02-RESEARCH&STUDY`
- [Research & Case Studies Hub](./02-RESEARCH&STUDY/README.md)
- [Research Index (60 Papers + Notes)](./02-RESEARCH&STUDY/research/README.md)
- [Case Studies Index (62 Deployments & ASDMA Reports)](./02-RESEARCH&STUDY/case_study/README.md)

### `03-PRESENTATION`
- [Presentation Hub & Canva/Marp Guide](./03-PRESENTATION/README.md)
- [14-Slide Presentation Deck (.pptx)](./03-PRESENTATION/Smart_Drainage_Guwahati_AMTRON_Pilot.pptx) | [PDF](./03-PRESENTATION/Smart_Drainage_Guwahati_AMTRON_Pilot.pdf)
- [AMTRON Tech City Pilot Deck Outline (Marp-Ready)](./03-PRESENTATION/presentation_outline.md)
- [Pilot BOM, 3D Lab Specs & Controlled Setup](./03-PRESENTATION/pilot_bom_and_architecture.md)

### `04-PILOT`
- [4-Stage Pilot Roadmap & Stack Matrix](./04-PILOT/README.md)
- [Phase 1: Bare Sensors & ESP32 Serial Check](./04-PILOT/phase-01-bare-sensors-esp.md)
- [Phase 2: Go Engine + SX1278 LoRa + React HUD](./04-PILOT/phase-02-base-engine-lorawan.md)
- [Phase 3: Single Real Drain E2E + IN865 + Pump Relay](./04-PILOT/phase-03-single-drain-e2e.md)
- [Phase 4: Tech City Rollout (`20` Nodes) + 3D Holographic Table + SMS/WA](./04-PILOT/phase-04-techcity-full-rollout.md)
- [Consolidated BOM & Cost Summary](./04-PILOT/bom-and-cost-summary.md)

---

## 10 Idea Tracks at a Glance

| # | Solution Idea | Complexity | Est. 3-Yr Budget | Expected ROI | Research | Case Studies |
|---|---|---|---|---|---|---|
| **01** | **3D Digital Twin + GPU Nowcasting** | High | ₹4.0–8.5 Cr | 3–5× | [5 Papers](./02-RESEARCH&STUDY/research/idea-01-3d-digital-twin.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-01-3d-digital-twin.md) |
| **02** | **PINN / GNN Surrogate Forecasting** | High | ₹1.5–3.0 Cr | 5–8× | [5 Papers](./02-RESEARCH&STUDY/research/idea-02-pinn-gnn-surrogate.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-02-pinn-gnn-surrogate.md) |
| **03** | **Edge-AI CCTV Depth & Choke Sensing** | Medium | ₹1.2–2.8 Cr | 4–6× | [5 Papers](./02-RESEARCH&STUDY/research/idea-03-cctv-computer-vision.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-03-cctv-computer-vision.md) |
| **04** | **Solar IoT Radar Mesh (LoRaWAN)** | Low–Medium | ₹1.5–3.5 Cr | 4–7× | [5 Papers](./02-RESEARCH&STUDY/research/idea-04-iot-lorawan-sensors.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-04-iot-lorawan-sensors.md) |
| **05** | **1D-2D SWMM & Pump/Sluice Control** | Very High | ₹3.5–7.0 Cr | 3–5× | [5 Papers](./02-RESEARCH&STUDY/research/idea-05-swmm-1d2d-drainage.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-05-swmm-1d2d-drainage.md) |
| **06** | **X-Band Radar & Satellite Nowcasting** | High | ₹6.0–12.0 Cr *(₹0.8–1.5 Cr SW-only)* | 4–6× | [5 Papers](./02-RESEARCH&STUDY/research/idea-06-xband-radar-nowcasting.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-06-xband-radar-nowcasting.md) |
| **07** | **Crowdsourced Citizen Bots & NLP** | Low | ₹0.4–1.0 Cr | 8–12× | [5 Papers](./02-RESEARCH&STUDY/research/idea-07-crowdsourced-vgi-nlp.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-07-crowdsourced-vgi-nlp.md) |
| **08** | **Sentinel-1 SAR & UAV Mapping** | Medium | ₹1.0–2.5 Cr | 4–6× | [5 Papers](./02-RESEARCH&STUDY/research/idea-08-sar-uav-mapping.md) | [6 Cases](./02-RESEARCH&STUDY/case_study/idea-08-sar-uav-mapping.md) |
| **09** | **Flood-Aware Routing & Dispatch** | Medium | ₹0.8–2.0 Cr | 6–10× | [5 Papers](./02-RESEARCH&STUDY/research/idea-09-flood-aware-routing.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-09-flood-aware-routing.md) |
| **10** | **Sponge-City & Smart RTC Retention** | Very High | ₹25–150+ Cr *(₹2–4 Cr RTC only)* | 5–10× | [5 Papers](./02-RESEARCH&STUDY/research/idea-10-sponge-city-rtc.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-10-sponge-city-rtc.md) |
| **11** | **Zoomed-In Pillar A: Drain Sensor Mesh (LoRaWAN/GSM)** | Medium | ₹1.70–3.05 Cr | 5–8× | [5 Papers](./02-RESEARCH&STUDY/research/idea-11-drain-sensor-fouling-telemetry.md) | [5 Cases](./02-RESEARCH&STUDY/case_study/idea-11-drain-sensor-fouling-telemetry.md) |
| **12** | **Zoomed-In Pillar B: GMC Drainage Asset Twin & Desilting CMMS** | Medium | ₹0.85–1.65 Cr | 5–8× | [5 Papers](./02-RESEARCH&STUDY/research/idea-12-drainage-asset-twin-desilting.md) | [6 Cases](./02-RESEARCH&STUDY/case_study/idea-12-drainage-asset-twin-desilting.md) |
