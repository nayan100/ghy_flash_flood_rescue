[Home](../Readme.md) > [01-SUMMARY](./README.md) > **Problem Statement**

# Detailed Problem Statement: City-Wide Near-Real-Time Flash Flood Intelligence & 3D Visualization for Guwahati, Assam

## 1. Core Problem Statement

> *"Build a city-wide solution (for cities like Guwahati, Assam) to monitor, forecast, and tackle urban flash floods, grounded in existing research papers, real-world case studies, and authority-operated platforms, and determine whether city-wide hydrological and flood-inundation data can be displayed in near real-time in 3D."*

---

## 2. Why Guwahati Is Uniquely Vulnerable to Urban Flash Floods

Guwahati's recurring monsoon paralysis is not a simple drainage capacity issue; it is a **compound hill-valley-riverine hydrological problem**:

1. **Saucer Topography & Foothill Cloudburst Runoff:**
   - Guwahati sits inside a bowl-like valley bounded by the **Brahmaputra River** on the north and steep, erodible hills of the **Meghalaya plateau** to the south and east.
   - Short-duration, high-intensity convective cloudbursts over the southern hills send high-velocity runoff down the **Bahini**, **Bharalu**, **Mora Bharalu**, and **Basistha** channels straight into dense commercial and residential pockets (**Anil Nagar, Nabin Nagar, Tarun Nagar, Zoo Road, RG Baruah Road, GS Road, Chandmari, Jalukbari**).
2. **Brahmaputra Backwater Lockage:**
   - When the Brahmaputra swells above danger levels during monsoon peaks, municipal sluice gates (e.g., at the Bharalu–Brahmaputra outfall) must be closed or throttled to prevent river backflow into the city—trapping internal rainwater inside saucer-shaped wards until high-capacity pumps dewater them.
3. **Siltation, Encroachment & Shrinking Natural Sinks:**
   - Hill-cutting sends heavy sediment loads into drains, reducing conveyance capacity.
   - Natural stormwater retention wetlands (**Deepor Beel**, **Silsako Beel**, **Borsola Beel**) have experienced severe encroachment and narrowing, eliminating critical buffer storage.
4. **Data & Visibility Blind Spots:**
   - Existing regional flood warnings (24–36 hour riverine alerts) lack street-level, 15-minute to 3-hour **pluvial flash-flood** granularity, leaving citizens, traffic police, and SDRF/NDRF responders without live road-passability or localized water-depth intelligence.

---

## 3. Core Technical Question: Can We Display City-Wide Data in Near Real-Time in 3D?

**Answer: Yes.** With modern WebGL2/WebGPU 3D engines, GPU-accelerated flood solvers or neural surrogate models, and high-resolution terrain, rendering city-wide near-real-time 3D flood data (1–5 minute refresh cadence at 60 FPS in a browser) is completely practical for Guwahati (~216–328 km² core urban footprint).

### Engineering Requirements to Make 3D Near-Real-Time Work in Guwahati

| Layer | What Fails | What Works (Production Architecture) |
|---|---|---|
| **Terrain & City Geometry** | NRSC CartoDEM (10 m / 30 m) smooths out curbs, narrow drains, and raised highways. | **1 m – 2 m bare-earth DTM** (UAV photogrammetry / airborne LiDAR + DGPS drain cross-sections) + **CityGML / OSM 3D buildings** converted to **OGC 3D Tiles**. |
| **Hydrodynamic Compute** | Traditional CPU 2D Shallow-Water solvers (HEC-RAS/MIKE) take hours on 50M+ urban grid cells. | **GPU-accelerated 2D SWE solvers** (`LISFLOOD-FP 8.0`, Cellular Automata) OR **GNN / FNO Neural Surrogate models** trained offline on synthetic Guwahati storms (**<1 s inference**). |
| **Data Streaming** | Pushing millions of GeoJSON water polygons per minute freezes browser DOM/JS memory. | Stream **quantized floating-point RGBA heightmap textures / binary TypedArrays / Time-Dynamic 3D Tiles / CZML** over WebSockets or HTTP/2. |
| **3D Browser Rendering** | Updating thousands of individual JS entity polygons every frame. | **CesiumJS** (city context, WGS84 terrain, 3D Tiles) or hybrid **CesiumJS + Deck.gl (`Tile3DLayer`)** using **custom GPU vertex/fragment shaders** to displace water surfaces and clip against building meshes. |

---

## 4. Target System Capabilities & Stakeholders

- **Primary Users:** ASDMA, Guwahati Metropolitan Development Authority (GMDA), Guwahati Municipal Corporation (GMC), Water Resources Department (WRD), Guwahati Traffic Police, SDRF/NDRF rescue teams, and citizens.
- **Core Functional Goals:**
  1. **Sensing:** Combine rainfall nowcasts, low-cost IoT drain/road radar sensors, edge-AI CCTV depth analytics, and citizen WhatsApp/Telegram reports.
  2. **Forecasting (0–3 hr lead time):** Predict street-level inundation depth, flow velocity, and drain surcharge before roads become impassable.
  3. **3D Decision Visualization:** Render terrain, buildings, underground drains, sensor streams, and time-scrubbable inundation in 3D.
  4. **Actionable Response:** Automated road-closure feeds, flood-aware ambulance/rescue routing, and smart sluice-gate/pump scheduling.

---

## 5. Navigation
- Next: [Existing Solutions](./existing_solution.md) | [10-Idea Proposal](./proposal-20261215-202050.md) | [Research & Case Studies](../02-RESEARCH&STUDY/README.md)
