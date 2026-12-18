---
marp: true
theme: default
paginate: true
---

<!-- Breadcrumb: Home (../Readme.md) > 03-PRESENTATION (./README.md) > Presentation Outline -->

# Smart Drainage Monitoring & Asset Digital Twin
## A Low-Cost Pilot Proposal for Tech City, Azara (Guwahati)

**Prepared for:** AMTRON & Digital Design / 3D Printing Center of Excellence (3DPCOE)  
**Focus:** Low-Cost Drain Sensor Mesh + Drainage Asset Digital Twin + Controlled IT Park Pilot  
**Supporting Docs:** [Pilot BOM & Architecture](./pilot_bom_and_architecture.md) | [Two-Pillar Proposal](../01-SUMMARY/proposal-20261215-205429.md)

<!--
Speaker Notes:
- Open with the core promise: we are pitching a lean, practical ₹48k–₹1.70L pilot inside Tech City, Azara, co-built with AMTRON's 3D Lab and visualized live on your **3D Holographic Table**, to prove how Guwahati can stop flying blind during monsoon flash floods.
-->

---

## Agenda

1. **01 — The Problem:** Urban flooding in Guwahati & why conventional monitoring falls short
2. **02 — The Proposed Solution:** Smart sensors + automated pumping + drainage asset twin
3. **03 — How It Works:** Simple technical walkthrough & lean pilot pricing
4. **04 — IT Park Pilot Project:** Controlled drainage simulation at Tech City, Azara
5. **05 — Role of the 3D Lab:** Enclosures, mounts, stilling wells & 3D models for the Holographic Table
6. **06 — Expected Outcomes:** Early warnings, performance data & Guwahati scalability

---

## 01 — The Problem: Recurring Waterlogging in Guwahati

- **Saucer-Shaped City:** Surrounded by Meghalaya hillocks (south/east) and the Brahmaputra (north); core terrain sits at **49.5–55.5 m MSL** *(ASDMA Guwahati Metro Plan)*.
- **Sudden Flash Surges:** Intense monsoon rain (**1,065 mm** Jun–Sep) rushes through **Bharalu, Bahini & Basistha** into Anil Nagar, Nabin Nagar, Zoo Road, and GS Road.
- **Azara & Airport Corridor Hit Too:** In **May 2025**, NESAC/NER-DRR satellite mapping recorded **720.06 ha** inundated across Greater Guwahati — including **184+ ha in Azara Circle** alone.
- **The Root Cause:** **Clogged drains, plastic waste, and hill silt** silently choke culverts *before* rain even peaks.

<!--
Speaker Notes:
- Highlight the local relevance to Azara: Tech City sits right beside Azara Circle, which saw 161.57 + 22.49 ha inundated in the May 19, 2025 NER-DRR/NESAC Sentinel-1 SAR report.
- Emphasize ASDMA's own finding: obstruction in drainage systems and riverbed siltation are primary drivers of Guwahati flash floods.
-->

---

## 01 — Why Conventional Drainage Monitoring Is Not Sufficient

| What Happens Today | Why It Fails During Flash Floods |
|---|---|
| **River-level gauges only** *(Brahmaputra CWC / FLEWS)* | Great for 24–36 hr river floods, **blind to street & culvert waterlogging** |
| **Manual visual inspections** | Staff cannot check dozens of drains during heavy night downpours |
| **Paper / static desilting logs** | Registers go stale; crews clean on fixed calendars instead of where silt actually builds |
| **Reactive pumping** | Pumps switch on *after* streets are already submerged and traffic is paralyzed |

> **Key Gap:** Officials lack **live ground truth** inside drains *and* a **live maintenance map** showing which culvert is actually choked.

<!--
Speaker Notes:
- Keep this non-technical: compare it to driving without a fuel gauge or check-engine light—you only find out something is blocked when the engine stalls in the middle of GS Road.
-->

---

## 02 — The Proposed Solution: Two Coupled Pillars

Mirrors **Singapore PUB's** proven urban flood model—**at a fraction of the cost**:

1. **Pillar A — Smart Drain & Stream Sensor Mesh**
   - Low-cost **water-level sensors** inside drains, culverts, and streams.
   - Sends live readings over **LoRaWAN / GSM** to trigger **automated alerts** and **controlled dewatering pumps**.
2. **Pillar B — City-Wide Drainage Asset Digital Twin**
   - Maps every **drain, culvert, and pump** (from GMC/campus records + surveys) into a **3D digital model**.
   - Streams directly onto the **3D Holographic Table**, tracking **desilting logs, blockage reports, and maintenance schedules** against live sensor data.

<!--
Speaker Notes:
- Stress why BOTH pillars are needed together: sensors alone get choked by silt if nobody cleans the drain; a map alone goes stale without live sensors flagging rising water. Together, they turn a warning dashboard into an everyday maintenance tool.
-->

---

## 02 — Why Both Pillars Together Beat Sensors Alone

```text
  [Live Drain Sensor]  ──► Water rising rapidly upstream, flat downstream
         +
  [Asset Digital Twin] ──► Culvert #42 desilting is 45 days overdue
         =
  ACTIONABLE DIAGNOSIS ──► "Likely Plastic/Silt Blockage at Culvert #42 — Dispatch Crew & Start Pump"
```

- **Not just a monsoon siren:** Gives engineers and campus managers an **everyday desilting & pump-readiness tool**.
- **Built for Guwahati's harsh drains:** Engineered specifically to survive **silt, plastic waste, and humidity** through smart mounting and calibration checks.

<!--
Speaker Notes:
- Directly address the cons transparently: silt and plastic waste *can* damage sensors and registers *can* go stale. Explain how coupling the two solves this: when a sensor flatlines or drifts, the asset twin automatically schedules a quick cleaning/calibration check.
-->

---

## 03 — How It Works (In Simple Language)

1. **Sense (Eyes in the Drain):**
   - **Ultrasonic Sensor** sits *above* open drains (like a bat using sound waves) — never touches dirty water or floating plastic.
   - **Pressure Sensor** sits inside a **slotted protective pipe (stilling well)** in closed culverts to measure water weight even when full.
2. **Communicate (Reliable Messaging):**
   - **LoRaWAN** sends tiny, long-range radio pings (several km, low battery, no SIM fee per node) to 1 campus gateway; **GSM** acts as backup where needed.
3. **Visualize & Alert (Dashboard + 3D Holographic Table):**
   - Streams live water levels and drainage asset health onto the **3D Holographic Table** (Guwahati city-wide & Tech City 3D model: Green = clear, Amber = rising, Red = blocked/overflowing) and sends SMS/Telegram alerts.
4. **Act (Controlled Pumping):**
   - Smart relay automatically turns dewatering pumps **ON** at critical height and **OFF** safely when water drops (preventing dry-run burnout).

<!--
Speaker Notes:
- Use everyday analogies: ultrasonic = car parking reverse sensor pointing down at water; LoRaWAN = walkie-talkie text message that travels kilometers on a small battery without needing mobile data at every manhole.
-->

---

## 03 — System Flow Architecture

```mermaid
flowchart LR
  S["Drain Sensors<br/>(Ultrasonic + Pressure)"] -->|"LoRaWAN / GSM"| C["Cloud Server &<br/>Drift Check"]
  A["Drainage Asset Twin<br/>(Drains, Culverts, Pumps)"] --> C
  C --> D["3D Holographic Table & Web Dashboard<br/>(Guwahati / Tech Park 3D Twin)"]
  C -->|"Threshold Reached"| P["Smart Relay<br/>Auto Pump ON/OFF"]
```

- **Built-in Reliability:** Cloud software flags **sudden flatlines** (silt burial) or weak echoes (crust/debris) so maintenance staff know *when* a sensor needs a quick wipe or zero-recalibration.

<!--
Speaker Notes:
- Walk left-to-right in 30 seconds. Emphasize that all software components (MQTT, PostGIS, glTF/3D Tiles stream to the 3D Holographic Table) run on open-source stacks—zero expensive proprietary vendor lock-in.
-->

---

## 03 — Lean Pilot Pricing (No Heavy Civil Cost)

| Pilot Tier | What Is Included | Est. Cost (INR) |
|---|---|---|
| **Tier 1: Controlled Simulation PoC** *(4–6 weeks)* | • 3 sensor nodes (2 ultrasonic + 1 pressure)<br>• LoRa/GSM modules + solar/battery power<br>• Small PVC drain simulation loop + sump pump relay<br>• 3D-printed enclosures/mounts (with 3D Lab)<br>• Cloud broker + **3D Holographic Table** twin feed | **₹42,000 – ₹60,000**<br>*(Target: ~₹48,000)* |
| **Tier 2: Tech City Campus Pilot** *(8–12 weeks)* | • 8 live ruggedized nodes across campus drains/culverts<br>• 1 rooftop LoRaWAN gateway + GSM backup<br>• Automated pump controller on 1 campus sump<br>• Full Tech City 3D model & asset twin on **3D Holographic Table** | **₹1.40 – ₹2.00 Lakh**<br>*(Target: ~₹1.70 Lakh)* |

> **Why so affordable?** **₹0 display hardware cost** (uses the existing **3D Holographic Table**) + open-source software + local 3D-printed enclosures — **~10% of commercial proprietary costs.**

<!--
Speaker Notes:
- Point directly to the itemized BOM handout (`pilot_bom_and_architecture.md`) for exact unit prices.
- Contrast clearly: ₹48k proves the entire sensor + pump + 3D Holographic Table loop in a controlled setting; ~₹1.70L proves it outdoors across Tech City during real rain before pitching ₹2.5–4.7 Cr city-wide rollout to GMC/ASDMA.
-->

---

## 04 — IT Park Pilot Project (Tech City, Azara, Guwahati)

**Why demonstrate here first before public city drains?**

- **Safe, Controlled Simulation:** Test rising water, simulated **plastic/silt blockages**, sensor calibration, and auto-pump cutoffs in a **small PVC drain/tank loop** while watching the response live on the **3D Holographic Table**.
- **1–2 Live Campus Drain Nodes:** Validate real Azara monsoon heat, humidity, and heavy rain performance right outside the lab, mapped onto the **Tech Park 3D digital twin**.
- **Built-In Innovation Ecosystem:** Tech City (AMTRON) already hosts the **3D Holographic Table**, **3D Printing CoE**, and **IoT/5G labs** — turning the campus itself into a living showcase.

<!--
Speaker Notes:
- Highlight the strategic advantage for AMTRON: Tech City becomes Assam's first live Smart Drainage & 3D Asset Twin showcase campus, right inside flood-prone Azara Circle.
-->

---

## 05 — Role of the AMTRON 3D Lab (3DPCOE)

How the **Digital Design & 3D Printing Center of Excellence** powers hardware resilience:

1. **3D-Printed Weatherproof Enclosures (PETG / ASA):**
   - UV-stable, rain-tight housings with O-ring grooves & cable glands tailored to our exact PCB/battery footprint.
2. **Custom Culvert Mounting Brackets:**
   - Rapidly iterated clamps and angled rain-hoods for concrete drain walls, bridges, and manhole rims.
3. **Slotted Anti-Silt Stilling Wells:**
   - Custom perforated shrouds engineered to block plastic bags and heavy bed-load silt from burying pressure sensors.
4. **3D Digital Models for the Holographic Table *(Decided)*:**
   - Co-build & optimize **3D city / Tech Park drainage models** (glTF / OBJ / 3D Tiles) so live water levels, blocked culverts, and pump states display directly on the **3D Holographic Table**.
5. **Technical Collaboration:**
   - Joint CAD iteration, environmental durability testing, and co-branded Assam-built hardware + 3D twin IP.

<!--
Speaker Notes:
- Make the ask to AMTRON 3DPCOE concrete and exciting: we aren't just asking for a desk; we're co-creating field-ready, locally manufactured Assam flood hardware using AMTRON's PM-DevINE 3D printing infrastructure.
-->

---

## 06 — Expected Outcomes & Scaling Roadmap

- **Minute-Level Early Warnings:** 1–5 min water-level updates & automated SMS/dashboard alerts when rates of rise spike.
- **Location-Specific Blockage Pinpointing:** Separate *heavy rain* from *clogged culverts* using the coupled Asset Digital Twin.
- **Preliminary Performance Data:** Benchmark ultrasonic vs. pressure accuracy, LoRaWAN signal penetration, battery life, and silt-cleaning intervals across 1 monsoon season.
- **Clear Path to City-Wide Scale:**
  - **Now:** Tech City Controlled Simulation (~₹48k) → **Monsoon:** Tech City Campus Pilot (~₹1.70L) → **Next:** Bharalu/Bahini 40-node corridor & 60-ward GMC integration viewed on the **Guwahati 3D Holographic Table** alongside **ASDMA / LODESTAR**.

<!--
Speaker Notes:
- Close by summarizing the win-win: minimal upfront risk (~₹48k PoC), zero extra display hardware cost by using the existing 3D Holographic Table, concrete local hardware R&D with AMTRON's 3D Lab, and verified data ready for ASDMA/GMDA/GMC adoption.
-->

---

## Backup Slide — Risk Mitigation & Q&A

| Likely Question | Grounded Answer |
|---|---|
| **What happens when silt or plastic blocks a sensor?** | Ultrasonic stays overhead out of the water; pressure sits inside a raised slotted stilling well; cloud QA flags flatlines/SNR drops for cleaning. |
| **Won't the drainage asset map become outdated?** | Every desilting work order requires a mobile before/after photo & silt check to close the ticket—keeping the registry live automatically. |
| **What if power or mobile internet fails in a storm?** | Nodes run on battery/solar and talk over local LoRaWAN gateways; GSM acts only as secondary backhaul. |
| **How does this fit with ASDMA's LODESTAR or FLEWS?** | FLEWS gives 24–36h river warnings; LODESTAR forecasts city-wide grids. Our nodes + asset twin supply the missing **street/culvert ground truth** they need. |

<!--
Speaker Notes:
- Keep these four answers ready for AMTRON engineers and visiting GMC/ASDMA officials.
-->
