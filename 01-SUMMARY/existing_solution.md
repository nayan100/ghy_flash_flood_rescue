[Home](../Readme.md) > [01-SUMMARY](./README.md) > **Existing Authority Solutions**

# Existing Solutions Run by Authorities (10 Reference Systems)

This document catalogs **10 operational urban and regional flood monitoring, forecasting, and warning systems** operated by municipal, state, or national authorities across Assam, India, and globally.

---

## 1. LODESTAR — Guwahati Multi-Hazard Early Warning System
- **Operating Authority:** Assam State Disaster Management Authority (ASDMA), GMDA, Water Resources Department, with IIT Guwahati (lead technical partner), IIT Tirupati, IISc Bengaluru, and Dutch academic/municipal partners (India–Netherlands bilateral initiative).
- **Geography:** Guwahati, Assam.
- **Technology & Capabilities:** Unifies AI/ML, process-based hydrological modeling, IoT sensors, computer vision on government CCTV feeds, and citizen participation to identify flooded zones in real time and provide **1-hour, 3-hour, and 6-hour** urban waterlogging forecasts.
- **Official Portal:** [https://lode-star.in/](https://lode-star.in/)

## 2. FLEWS — Flood Early Warning System (Assam)
- **Operating Authority:** North Eastern Space Applications Centre (NESAC / ISRO) & ASDMA.
- **Geography:** Flood-prone districts of Assam (revenue-circle level across Brahmaputra and Barak basins).
- **Technology & Capabilities:** Operational GIS-based hydro-meteorological warning system ingesting satellite inputs, WRF numerical rainfall forecasts, and HEC-HMS hydrological modeling over high-resolution DEMs to deliver **24–36 hour** flood alerts.
- **Official Portal:** [https://nerdrr.gov.in/FLEWS3/index.php](https://nerdrr.gov.in/FLEWS3/index.php)

## 3. IFLOWS-Mumbai — Integrated Flood Warning System
- **Operating Authority:** Ministry of Earth Sciences (MoES), National Centre for Coastal Research (NCCR), IMD, and Brihanmumbai Municipal Corporation (MCGM / BMC).
- **Geography:** Mumbai, India (24 municipal wards).
- **Technology & Capabilities:** GIS-based ward-level decision-support platform integrating IMD rainfall forecasts, land topography, land use, tidal/storm-surge levels, river bathymetry, and internal drainage routing to forecast urban flooding **6–72 hours** ahead.
- **Technical Brochure:** [https://www.nccr.gov.in/sites/default/files/iflmumbai_2.pdf](https://www.nccr.gov.in/sites/default/files/iflmumbai_2.pdf)

## 4. CFLOWS-Chennai — Coastal & Urban Flood Warning System
- **Operating Authority:** MoES, NCCR, IMD, Tamil Nadu SDMA, and Greater Chennai Corporation.
- **Geography:** Chennai Metropolitan Area, India.
- **Technology & Capabilities:** Integrated coastal and urban pluvial flood warning system combining cyclone/storm-surge modeling, high-resolution topography, rainfall forecasts, and basin runoff to support ward-level emergency preparedness.
- **Technical Brochure:** [https://www.nccr.gov.in/sites/default/files/C-FLOWS%20Brochure.pdf](https://www.nccr.gov.in/sites/default/files/C-FLOWS%20Brochure.pdf)

## 5. PUB CWOS & Flood Monitoring Ecosystem
- **Operating Authority:** PUB, Singapore's National Water Agency (with NEA for `myENV` alerts).
- **Geography:** Singapore (city-state, ~8,000 km of drains/canals).
- **Technology & Capabilities:** 24/7 Joint Operations Centre running *Catchment and Waterways Operations System (CWOS)* powered by *AQUADVANCED Urban Drainage*, integrating 1,000+ drain water-level sensors, Road Flood Sensors (1-minute surface flood alerts), 500+ CCTVs with video analytics, X-band weather radars, `myENV` app, Telegram alerts, and navigation-app APIs.
- **Official Page:** [https://www.pub.gov.sg/Public/KeyInitiatives/Flood-Resilience/Flood-Forecasting-and-Monitoring](https://www.pub.gov.sg/Public/KeyInitiatives/Flood-Resilience/Flood-Forecasting-and-Monitoring)

## 6. Harris County Flood Warning System (HCFWS)
- **Operating Authority:** Harris County Flood Control District (HCFCD), in coordination with the US National Weather Service & USGS.
- **Geography:** Greater Houston / Harris County, Texas, USA.
- **Technology & Capabilities:** Dense telemetry network of automated rainfall and bayou/stream-level gauges publishing real-time stage graphs, automated threshold alarms, and public flood inundation advisories.
- **Official Portal:** [https://www.harriscountyfws.org/](https://www.harriscountyfws.org/)

## 7. Tokyo Flood Control Integrated Information System
- **Operating Authority:** Tokyo Metropolitan Government Bureau of Construction (working alongside MLIT's XRAIN radar network).
- **Geography:** Tokyo Metropolis, Japan.
- **Technology & Capabilities:** Real-time public and operational portal integrating high-resolution rainfall, river water levels, drainage pump station telemetry, and underground flood-control tunnel operations.
- **Official Portal:** [https://www.kasen-suibo.metro.tokyo.lg.jp/im/uryosuii/tsim0102g_en.html](https://www.kasen-suibo.metro.tokyo.lg.jp/im/uryosuii/tsim0102g_en.html)

## 8. Bangkok BMA Flood Risk Data Platform
- **Operating Authority:** Bangkok Metropolitan Administration (BMA) — Department of Drainage and Sewerage (DDS).
- **Geography:** Bangkok, Thailand.
- **Technology & Capabilities:** Open-source urban analytics platform aggregating canal (*khlong*) water levels, rainfall gauges, weather radar, pumping schedules, and crowdsourced civic reports (integrated with *Traffy Fondue*) into a unified decision-support portal.
- **Project Documentation:** [https://civicdatalab.in/work/climateaction/bma-flood-risk-data-platform/](https://civicdatalab.in/work/climateaction/bma-flood-risk-data-platform/)

## 9. Copenhagen SURFF (Surface Flood Forecast)
- **Operating Authority:** City of Copenhagen (*Københavns Kommune*), utility company HOFOR, and Danish Meteorological Institute (DMI).
- **Geography:** Copenhagen, Denmark.
- **Technology & Capabilities:** Operational real-time pluvial forecast tool coupling weather radar nowcasts and NWP forecasts with 1D–2D pipe-and-terrain hydraulic models to warn emergency services and wastewater operators **6–12 hours** before surface flooding.
- **Official Solution Profile:** [https://www.balticwaterhub.net/solutions/surff-operational-flood-warning-system-copenhagen](https://www.balticwaterhub.net/solutions/surff-operational-flood-warning-system-copenhagen)

## 10. Seoul AI-Based Urban Flood Forecasting System
- **Operating Authority:** Seoul Metropolitan Government (SMG), Ministry of the Interior and Safety (MOIS), and Ministry of Environment.
- **Geography:** Seoul, South Korea (e.g., Dorimcheon & Gangnam basins).
- **Technology & Capabilities:** Processes 10-minute telemetry from rainfall gauges, stream sensors, and manhole-installed CCTVs through AI models to predict flash floods and sewer backflow, pushing automated alerts to emergency texts, Voice Message Systems, and driver navigation apps.
- **Official Policy Brief:** [https://www.korea.net/NewsFocus/policies/view?articleId=288707](https://www.korea.net/NewsFocus/policies/view?articleId=288707)

---

## Key Gaps & Lessons for a New Guwahati Solution
1. **Regional vs. Street-Level Gap:** Assam's FLEWS covers riverine basins well at 24–36h, while Guwahati's flash floods need **15-min to 3-hr street-level pluvial precision**.
2. **LODESTAR Synergy:** Any new system should complement or plug into ASDMA/GMDA/IIT Guwahati's **LODESTAR** roadmap rather than duplicating institutional silos—especially adding **3D visualization**, **low-cost LoRaWAN blind-spot sensing**, **flood-aware emergency routing**, and **1 m bare-earth DTM** calibration.

---
[Home](../Readme.md) > [01-SUMMARY](./README.md) > **Existing Authority Solutions**
