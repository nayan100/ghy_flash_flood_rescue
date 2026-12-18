[Home](../Readme.md) > [03-PRESENTATION](./README.md) > **Pilot BOM & Architecture**

# Tech City (Azara, Guwahati) Pilot — Architecture, 3D Lab Specs & Lean BOM

**Target Venue:** AMTRON Tech City, Azara / Bongora, Guwahati  
**Partner Lab:** Digital Design & 3D Printing Center of Excellence (3DPCOE)  
**Parent Proposal:** [01-SUMMARY/proposal-20261215-205429.md](../01-SUMMARY/proposal-20261215-205429.md)

---

## 1. Controlled Pilot Setup at Tech City, Azara

The pilot uses a **two-part validation setup** so AMTRON leadership and technical teams can verify hardware, pump automation, and the 3D Asset Digital Twin safely before touching public municipal drains:

1. **Part A — Controlled Drainage Simulation (Indoor / Courtyard Demo Loop):**
   - A compact closed-loop **PVC/acrylic drain & sump tank** (no expensive civil flume required) with a small submersible pump and removable flow restriction (simulating silt/plastic blockage).
   - Demonstrates live ultrasonic & pressure readings, simulated clog detection, instant alert triggers, automatic pump switching, and **live 3D updates directly on the 3D Holographic Table** during an executive demo.
2. **Part B — 1–2 Live Campus Drain / Culvert Nodes (Real Monsoon Proof):**
   - Install **1 overhead ultrasonic node** at a Tech City campus drain/culvert mouth and **1 stilling-well pressure node** in a low-lying campus catch-pit/sump outdoors, streaming live campus telemetry onto the **3D Holographic Table** alongside the Guwahati city-wide twin.

```mermaid
flowchart LR
  Sim["Controlled PVC Drain Loop + Sump<br/>(Simulate Rain Surge & Plastic Clog)"] --> Sens["Ultrasonic + Stilling-Well Pressure<br/>(3D-Printed PETG/ASA Enclosures)"]
  Campus["1-2 Live Tech City Campus Drains<br/>(Outdoor Weather Proofing Test)"] --> Sens
  Sens -->|LoRaWAN / GSM| Cloud["Cloud Broker + QA/QC<br/>(Rate-of-Rise + Silt Drift Check)"]
  Cloud --> Twin["Drainage Asset Digital Twin<br/>(Asset ID, Desilt Log, Live Depth)"]
  Twin -->|Live WebSocket / glTF Stream| Holo["3D Holographic Table<br/>(Tech City & Guwahati 3D Model)"]
  Cloud -->|Auto Threshold + Dry-Run Lock| Relay["Smart Relay Box -> Submersible Pump"]
```

---

## 2. Simple Pump Automation & Choke Detection Logic

| Water State | Trigger Condition | Dashboard / 3D Color | Automated Action |
|---|---|---|---|
| **Normal** | Level < 40% of drain depth | Green | Periodic 15-min heartbeat; pump `OFF` |
| **Rising / Pre-Alert** | Level 40–70% **or** rapid rise ($dh/dt$) | Amber | Switches to 1-min telemetry; notifies campus/facility staff |
| **Critical / Pump ON** | Level ≥ 75% (or upstream high while downstream low) | Red (Pulsing) | Triggers **Auto Pump Relay ON** + flags **Suspected Blockage** if asset desilting is overdue; turns pump `OFF` below 25% hysteresis (dry-run protection) |
| **Sensor Fouled** | Flatlined high reading in dry period or ultrasonic SNR drop | Grey / Wrench | Auto-generates maintenance calibration ticket in the Asset Twin |

---

## 3. Role of the AMTRON 3D Lab (3DPCOE) — Fabrication Specs

| Deliverable | Material & Print Spec | Functional Purpose |
|---|---|---|
| **Weatherproof Sensor Enclosures** | **ASA or PETG** (UV & Assam monsoon heat resistant), 3–4 mm walls, 40%+ infill, O-ring gasket groove, cable gland ports | Protects ESP32/LoRa/GSM PCB & battery from driving rain, humidity, and insects (IP65/IP67 target) |
| **Culvert & Bridge Mounting Brackets** | **ASA / Carbon-reinforced PETG**, slotted bolt holes, angled rain-hood baffle | Allows fast, non-destructive clamp or anchor mounting on concrete culvert roofs, handrails, and campus drain walls |
| **Slotted Anti-Silt Stilling Wells** | **PETG / PVC-compatible perforated shroud** raised 10–15 cm above drain floor | Protects submersible pressure sensors from floating plastic bags and heavy bed-load silt while letting water enter freely |
| **3D Digital Models for Holographic Table** *(Decided)* | **glTF / OBJ / FBX / 3D Tiles** models of Tech City campus terrain, drain networks, culverts, pumps & Guwahati city overlays | Powers interactive 3D walkthroughs on the **existing 3D Holographic Table**, binding live sensor depths and desilting status without physical model fabrication |

---

## 4. Lean Pilot Pricing (Rechecked Itemized BOM — Leveraging Existing 3D Holographic Table)

> **Cost Advantage:** Because the **3D Holographic Table** hardware is already available, **display hardware capex is ₹0** and no physical miniature terrain table needs to be built. Pilot budget focuses purely on field sensors, gateways, pump relay safety, 3D-printed enclosures, and the 3D digital model data connector.

### Tier 1 — Controlled Simulation PoC (3 Nodes + Demo Loop + Holographic Table Feed)
*Best for immediate 4–6 week validation inside Tech City / 3DPCOE.*

| Component | Qty | Unit Est. (₹) | Subtotal (₹) | Notes |
|---|---:|---:|---:|---|
| Waterproof Ultrasonic Sensors (industrial UART/RS485 grade) | 2 | ₹1,800 | ₹3,600 | Overhead non-contact drain sensing |
| Submersible Pressure Level Sensor (4–20 mA / 0–5 V + ADC) | 1 | ₹5,500 | ₹5,500 | Submerged culvert/sump validation |
| ESP32 + LoRa SX1278 / GSM SIM800L / 4G LTE-M Nodes + Power | 3 | ₹3,500 | ₹10,500 | Includes solar/LiFePO4 or Li-ion pack & buck converter |
| Smart Relay Module + Small Submersible Test Pump + Float Safety | 1 set | ₹4,500 | ₹4,500 | Controlled pumping & dry-run cutoff demo |
| Controlled PVC Drain / Tank Simulation Setup | 1 | ₹6,500 | ₹6,500 | Clear inspection section + artificial choke gate |
| 3D-Printed Enclosures, Brackets & Stilling Well (PETG/ASA) | 3 sets | ₹1,500 | ₹4,500 | Filament, O-rings & cable glands (with 3D Lab) |
| 3D Model Prep, Holographic Table Connector & Cloud Broker | 3 mos | — | ₹6,000 | MQTT/WebSocket + PostGIS + glTF/3D Tiles stream to Holographic Table |
| Calibration, Cabling, Glands & Contingency (~15%) | — | — | ₹6,900 | Field fasteners, silicone seals, spare probes |
| **Total Tier 1 (Controlled Simulation PoC)** | | | **₹48,000** | **Range: ₹42,000 – ₹60,000** |

### Tier 2 — Tech City Campus Pilot (8 Live Nodes + LoRaWAN Gateway + Pump Control + Holographic Twin)
*Best for multi-point monsoon validation across Tech City Azara drains + 1 campus sump.*

| Component | Qty | Unit Est. (₹) | Subtotal (₹) | Notes |
|---|---:|---:|---:|---|
| Hybrid Sensor Nodes (5 Ultrasonic + 3 Stilling-Well Pressure) | 8 | ₹8,500 | ₹68,000 | Ruggedized LoRaWAN/GSM nodes with solar/LiFePO4 |
| Outdoor LoRaWAN Gateway (865–867 MHz India band, PoE/4G) | 1 | ₹28,000 | ₹28,000 | Rooftop coverage across entire Tech City Azara campus |
| Campus Sump Pump Automation Controller (Industrial Contactor + Relay) | 1 | ₹14,000 | ₹14,000 | Auto/Manual selector, dry-run & overload interlock |
| 3D-Printed PETG/ASA Enclosures, Brackets & Stilling Wells | 8 sets | ₹2,000 | ₹16,000 | Filament, brass inserts & IP glands via AMTRON 3D Lab |
| Campus Drain GIS Survey, 3D Digital Model & Holographic Table Integration | — | — | ₹26,000 | Mapping Tech City drains/culverts + glTF/3D Tiles + live asset-twin feed |
| Spares, SIM Backhaul & Installation Contingency (~12%) | — | — | ₹18,000 | Maintenance, calibration kit & spare ultrasonic head |
| **Total Tier 2 (Tech City Campus Pilot)** | | | **₹1,70,000** | **Range: ₹1.40 Lakh – ₹2.00 Lakh** |

> **Scale Context:** Leveraging the existing **3D Holographic Table** and 3D Lab lowers the campus pilot to **₹1.40–2.00 Lakh** (target **₹1.70 Lakh**), de-risking field hardware and digital twin workflows before pitching a **₹2.5–4.7 Cr** city-wide 200-node rollout to GMC/ASDMA ([proposal-20261215-205429.md](../01-SUMMARY/proposal-20261215-205429.md)).

---
[Home](../Readme.md) > [03-PRESENTATION](./README.md) > **Pilot BOM & Architecture**
