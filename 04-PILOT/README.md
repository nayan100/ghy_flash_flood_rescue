[Home](../Readme.md) > **04-PILOT**

# `04-PILOT` — 4-Stage Progressive Pilot & Tech City Azara Rollout Blueprint

A phased engineering execution plan taking the Guwahati / AMTRON smart drainage solution from a **₹1,885 bare sensor bench check** to a **20-node campus-wide Tech City Azara rollout** (`₹1,83,835` cumulative across all 4 stages, benchmarked against **Robu.in** and **Robocraze.com** Indian retail pricing) driving both a **React/CesiumJS HUD** and AMTRON's **Unity/Unreal 3D Holographic Table**.

> [!NOTE]
> Every stage below isolates **one major engineering risk** at a time (Sensor Physics → RF & Delta Engine → Real Drain Hardware & Pump Actuation → Campus Topology, 3D Holographic Table & SMS/WhatsApp Escalation) with explicit **Go/No-Go exit gates**.

---

## Stage Progression & Phase-Gate Roadmap

```mermaid
flowchart LR
    P1["Phase 1: Bare Bench<br/>Sensors + ESP32 Serial<br/>₹1,885 net new"] -->|"Gate 1: ±10mm accuracy<br/>4h burn-in passed"| P2["Phase 2: Base Engine<br/>SX1278 LoRa + Go + Δh<br/>React/CesiumJS HUD<br/>₹1,638 net new"]
    P2 -->|"Gate 2: ≥250m LoRa link<br/>Δh alert <2s in HUD"| P3["Phase 3: 1 Real Drain E2E<br/>IN865 8-ch Gw + ChirpStack<br/>3D Lab Case + Pump Relay<br/>₹35,874 net new"]
    P3 -->|"Gate 3: 14-day soak<br/>Auto pump 75%/25% + QA"| P4["Phase 4: Tech City Rollout<br/>18 Active + 2 Spares + 2 Gw<br/>Unity/Unreal 3D Table + SMS/WA<br/>₹1,44,438 net new"]
```

---

## Master Index of Pilot Specifications

Each document contains a complete **Itemized BOM, Architecture Diagram, Mermaid Flow Diagram, Functional Requirements (`FR`), Non-Functional Requirements (`NFR`), Features & Exit Gate, Tech Stack, Schemas, and Deployment Strategy**:

| File | Stage | Core Deliverable | Net-New Cost (₹) | Cumulative (₹) |
|---|---|---|---:|---:|
| [phase-01-bare-sensors-esp.md](./phase-01-bare-sensors-esp.md) | **Phase 1** | Bare sensors (`JSN-SR04T` + `HX710B` Dip-Tube + `DS18B20`) + `ESP32` USB serial console verification | ₹1,885 | ₹1,885 |
| [phase-02-base-engine-lorawan.md](./phase-02-base-engine-lorawan.md) | **Phase 2** | `ESP32 + SX1278` LoRa TX/RX pair + **Go** `Δh` ingestion engine + Mosquitto + TimescaleDB + **React/CesiumJS HUD alerts** | ₹1,638 | ₹3,523 |
| [phase-03-single-drain-e2e.md](./phase-03-single-drain-e2e.md) | **Phase 3** | **1 real drain E2E** at Tech City Azara: **8-ch IN865 LoRaWAN Gateway + ChirpStack**, 3D Lab ASA/PETG enclosure + slotted stilling well, solar/LiFePO4, **physical AC pump relay**, React/CesiumJS HUD | ₹35,874 | ₹39,397 |
| [phase-04-techcity-full-rollout.md](./phase-04-techcity-full-rollout.md) | **Phase 4** | **Full Tech City Azara rollout (`18 active + 2 spare = 20` nodes)**, 2 N+1 gateways, 2 automated sumps, PostGIS twin + choke detection, **React/CesiumJS HUD + Unity/Unreal 3D Holographic Table + SMS & WhatsApp alerts** | ₹1,44,438 | **₹1,83,835** |
| [bom-and-cost-summary.md](./bom-and-cost-summary.md) | **BOM** | Consolidated phase-by-phase BOM ledger benchmarked on Robu.in & Robocraze.com (zero double counting) | — | **₹1,83,835** |

---

## Cross-Phase Architecture & Capability Matrix

| Dimension | Phase 1 (Bench) | Phase 2 (LoRa + Engine) | Phase 3 (1 Actual Drain E2E) | Phase 4 (Tech City Rollout) |
|---|---|---|---|---|
| **Field Node Count** | `1` bench test rig (`2` ESP32s) | `1` TX + `1` RX bench pair | `1` hardened field node (+ bench intact) | **`18` active + `2` spares = `20` nodes** |
| **RF / Telemetry Link** | USB UART (`115200 baud`) | `SX1278` LoRa (`433 MHz` P2P, `12B` bin) | **`IN865` (`865–867 MHz`) 8-ch Gateway + ChirpStack** | **2× `IN865` Gateways (N+1) + ChirpStack** |
| **Power & Housing** | USB power + open breadboard | `18650` test cell + open bench | **`10 W` Solar + `6 Ah` LiFePO4 + 3D Lab ASA IP65 + Stilling Well** | Same standardized field kit across `18` drains |
| **Backend & Storage** | Host CSV logger only | **Go Engine + Mosquitto + TimescaleDB** | **Go + Mosquitto + TimescaleDB/PostGIS + ChirpStack** | Full **Go Topology Choke Engine + PostGIS Twin + CMMS** |
| **Dashboard & 3D View** | PlatformIO Serial Monitor | **React/CesiumJS HUD (1 pin)** | **React/CesiumJS HUD (1 live drain + pump control)** | **React/CesiumJS HUD + Unity/Unreal 3D Holographic Table** |
| **Alert Channels** | Console JSON flags | **React/CesiumJS HUD banners/toasts only** | **React/CesiumJS HUD alerts + fouling QA only** | **React/CesiumJS HUD + 3D Holographic Alerts + SMS + WhatsApp** |
| **Pump Actuation** | None | Simulated (`HUD` badge + RX LED) | **Physical `25 A` AC Contactor + Dry-Run Float (`1` sump)** | **Physical AC Contactors (`2` sumps) + SCADA Override** |

---

## Related Repository Context

- [Pitch Deck & Costing Baseline (`03-PRESENTATION`)](../03-PRESENTATION/pilot_bom_and_architecture.md)
- [Zoomed-In Architecture Blueprint (`01-SUMMARY`)](../01-SUMMARY/proposal-20261215-205429.md)
- [Fouling Telemetry Research (`02-RESEARCH&STUDY`)](../02-RESEARCH&STUDY/research/idea-11-drain-sensor-fouling-telemetry.md)
