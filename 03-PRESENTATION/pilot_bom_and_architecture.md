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
   - Demonstrates live ultrasonic & pressure readings, simulated clog detection, instant alert triggers, automatic pump switching, and real-time 3D dashboard updates on demand during a live demo.
2. **Part B — 1–2 Live Campus Drain / Culvert Nodes (Real Monsoon Proof):**
   - Install **1 overhead ultrasonic node** at a Tech City campus drain/culvert mouth and **1 stilling-well pressure node** in a low-lying campus catch-pit/sump outdoors, feeding live campus telemetry into the same dashboard.

```mermaid
flowchart LR
  Sim["Controlled PVC Drain Loop + Sump<br/>(Simulate Rain Surge & Plastic Clog)"] --> Sens["Ultrasonic + Stilling-Well Pressure<br/>(3D-Printed PETG/ASA Enclosures)"]
  Campus["1-2 Live Tech City Campus Drains<br/>(Outdoor Weather Proofing Test)"] --> Sens
  Sens -->|LoRaWAN / GSM| Cloud["Cloud Broker + QA/QC<br/>(Rate-of-Rise + Silt Drift Check)"]
  Cloud --> Twin["Drainage Asset Digital Twin + 3D View<br/>(Asset ID, Desilt Log, Live Depth)"]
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
| **Miniature Guwahati / Tech City Demo Model** *(Optional)* | **PLA / Resin multi-part terrain tile** showing Bharalu/Tech City contour + mini drain channels + LED water-level indicators | Tangible physical centerpiece for AMTRON executive briefings, expos, and ASDMA/GMC stakeholder demos |

---

## 4. Lean Pilot Pricing (Itemized BOM)

### Tier 1 — Controlled Simulation PoC (3 Nodes + Demo Loop + Dashboard)
*Best for immediate 4–6 week validation inside Tech City / 3DPCOE.*

| Component | Qty | Unit Est. (₹) | Subtotal (₹) | Notes |
|---|---:|---:|---:|---|
| Waterproof Ultrasonic Sensors (JSN-SR04T / industrial grade) | 2 | ₹1,800 | ₹3,600 | Overhead non-contact drain sensing |
| Submersible Pressure Level Sensor (4–20 mA / 0–5 V + ADC) | 1 | ₹5,500 | ₹5,500 | Submerged culvert/sump validation |
| ESP32 + LoRa SX1278 / GSM SIM800L / 4G LTE-M Nodes + Power | 3 | ₹3,500 | ₹10,500 | Includes solar/LiFePO4 or Li-ion pack & buck converter |
| Smart Relay Module + Small Submersible Test Pump + Float Safety | 1 set | ₹4,500 | ₹4,500 | Controlled pumping & dry-run cutoff demo |
| Controlled PVC Drain / Tank Simulation Setup | 1 | ₹6,500 | ₹6,500 | Clear inspection section + artificial choke gate |
| 3D-Printed Enclosures, Brackets & Stilling Well (PETG/ASA) | 3 sets | ₹2,000 | ₹6,000 | Filament/resin & gaskets (co-fabricated with 3D Lab) |
| Cloud Hosting, Open-Source Stack & 3D Asset Twin Prototype | 3 mos | — | ₹8,000 | ThingsBoard/MQTT + PostGIS + CesiumJS prototype |
| Calibration, Cabling, Glands & Contingency (~15%) | — | — | ₹7,400 | Field fasteners, silicone seals, spare sensors |
| **Total Tier 1 (Controlled Simulation PoC)** | | | **₹52,000** | **Range: ₹45,000 – ₹65,000** |

### Tier 2 — Tech City Campus Pilot (6–8 Live Nodes + LoRaWAN Gateway + Pump Control)
*Best for multi-point monsoon validation across Tech City Azara drains + 1 campus sump.*

| Component | Qty | Unit Est. (₹) | Subtotal (₹) | Notes |
|---|---:|---:|---:|---|
| Hybrid Sensor Nodes (5 Ultrasonic + 3 Stilling-Well Pressure) | 8 | ₹8,500 | ₹68,000 | Ruggedized LoRaWAN/GSM nodes with solar/LiFePO4 |
| Outdoor LoRaWAN Gateway (865–867 MHz India band, PoE/4G) | 1 | ₹28,000 | ₹28,000 | Rooftop coverage across entire Tech City Azara campus |
| Campus Sump Pump Automation Controller (Industrial Contactor + Relay) | 1 | ₹14,000 | ₹14,000 | Auto/Manual selector, dry-run & overload interlock |
| 3D-Printed PETG/ASA Enclosures, Brackets & Stilling Wells | 8 sets | ₹2,500 | ₹20,000 | Custom-fitted via AMTRON 3D Lab |
| Optional Miniature 3D-Printed Guwahati/Tech City Demo Model | 1 | ₹12,000 | ₹12,000 | Executive showcase terrain + LED drain paths |
| Campus Drain Survey, Cloud Ops & 3D Asset Twin Integration | — | — | ₹28,000 | Mapping Tech City drains/culverts + desilting log UI |
| Spares, SIM Backhaul & Installation Contingency (~12%) | — | — | ₹20,000 | Maintenance & calibration kit |
| **Total Tier 2 (Tech City Campus Pilot)** | | | **₹1,90,000** | **Range: ₹1.50 Lakh – ₹2.20 Lakh** |

> **Scale Context:** Validating at **₹0.5–2.2 Lakh** inside Tech City de-risks hardware durability and drainage twin workflows before pitching a **₹2.5–4.7 Cr** city-wide 200-node rollout to GMC/ASDMA ([proposal-20261215-205429.md](../01-SUMMARY/proposal-20261215-205429.md)).

---
[Home](../Readme.md) > [03-PRESENTATION](./README.md) > **Pilot BOM & Architecture**
