[Home](../Readme.md) > [04-PILOT](./README.md) > **Consolidated BOM & Cost Summary**

# Consolidated Bill of Materials (BOM) — Robu.in & Robocraze.com Verified Pricing

This workbook reconciles **every rupee across Phases 1–4** against verified Indian retail listings (inclusive of GST) on **[Robu.in](https://robu.in/)** and **[Robocraze.com](https://robocraze.com/)** with **zero double-counting** (hardware carried forward from earlier phases stays at `₹0` incremental spend).

---

## 1. Phase-by-Phase Cost Rollup

| Phase | Scope Summary | Net-New Spend (₹) | Cumulative Total (₹) | Share of Grand Total | Link |
|---|---|---:|---:|---:|---|
| **Phase 1** | Bare Sensors (`JSN-SR04T` ₹105 + `HX710B` Dip-Tube ₹200 + `DS18B20` ₹75) + `2 × ESP32` + Bench Kit | ₹1,885 | ₹1,885 | 1.0% | [Phase 1 Spec](./phase-01-bare-sensors-esp.md) |
| **Phase 2** | `SX1278 Ra-02` TX/RX Pair (`₹379×2`) + Antennas + Sim LEDs + `18650/TP4056` Test Kit | ₹1,638 | ₹3,523 | 0.9% | [Phase 2 Spec](./phase-02-base-engine-lorawan.md) |
| **Phase 3** | `SenseCAP M2` 8-Ch Gateway (`₹13,699`) + Node #1 + `CJX2` Pump Relay + `RPi 4 4GB` + 3D ASA Case | ₹35,874 | ₹39,397 | 19.5% | [Phase 3 Spec](./phase-03-single-drain-e2e.md) |
| **Phase 4** | `19` Net-New Field/Spare Nodes (`12` US + `5` Dual + `2` Spare) + `2nd` Gateway + `2nd` Pump + NVMe/Switch/UPS + 3D Bridge + Civil + SMS/WA | ₹1,44,438 | **₹1,83,835** | 78.6% | [Phase 4 Spec](./phase-04-techcity-full-rollout.md) |
| **TOTAL** | **Complete R&D Bench -> 20-Node Tech City Azara Rollout** | **₹1,83,835** | **₹1,83,835** | **100.0%** | — |

> **Cost Audit Note:** Grounding every SKU in live **Robu.in** and **Robocraze.com** retail prices cut total 4-phase budget from ₹2,79,100 down to **₹1,83,835 (~34% savings)**. Primary drivers: `JSN-SR04T` (`₹105` on Robu.in), `HX710B` air-column dip-tube pressure sensing (`₹169` on Robu.in vs ₹6,249 `GL-136` submersible probe), `SX1278 Ra-02` (`₹379` on Robocraze), `Ai-Thinker Ra-08H 868MHz` (`₹739` on Robu.in), and `Seeed SenseCAP M2 SX1302` (`₹13,699` on Robu.in vs `₹22,949` RAK7268V2). Running Phase 3's Go/ChirpStack stack on an existing AMTRON Linux PC drops Phase 3 further by `₹13,000` (to **₹22,874** net-new).

---

## 2. Category Breakdown Across Full Rollout (`₹1,83,835`)

| Procurement Category | Phase 1 (₹) | Phase 2 (₹) | Phase 3 (₹) | Phase 4 (₹) | Category Total (₹) | % of Budget |
|---|---:|---:|---:|---:|---:|---:|
| **Sensor Nodes, Solar & Bench Electronics** | 1,435 | 440 | 3,788 | 99,852 | **1,05,515** | 57.4% |
| **RF Comms (`SX1278` Bench + `2 × SenseCAP M2` Gateways)** | 0 | 1,098 | 13,699 | 16,199 | **30,996** | 16.9% |
| **3D Lab ASA Enclosures, Stilling Wells & Civil Mounts** | 450 | 0 | 3,200 | 12,000 | **15,650** | 8.5% |
| **Edge Server (`RPi 4`), NVMe/PoE/UPS & 3D Table LAN Bridge** | 0 | 0 | 13,000 | 9,200 | **22,200** | 12.1% |
| **Physical Pump Smart Relay Panels (`2` Sumps + Sim Kit)** | 0 | 100 | 2,187 | 2,187 | **4,474** | 2.4% |
| **Year-1 Messaging Credits (MSG91 SMS + WhatsApp Utility API)** | 0 | 0 | 0 | 5,000 | **5,000** | 2.7% |
| **Phase Net-New Totals** | **1,885** | **1,638** | **35,874** | **1,44,438** | **₹1,83,835** | **100.0%** |

> *Mapping check:* Phase 1 (`₹1,435` electronics = `840+105+200+75+215`; `₹450` drum fixture). Phase 3 (`₹3,788` node electronics+solar = `1,368+520+1,900`; `₹3,200` enclosure/well/cabling = `950+750+1,500`). Phase 4 (`₹99,852` = `61,776+27,440+10,636`; `₹9,200` compute/3D bridge = `7,000+2,200`).

---

## 3. Master Itemized Ledger (All Phases Combined)

| Phase | Item ID | Item Description & Retail Benchmark | Qty | Unit Cost (₹) | Line Total (₹) | Carried Into Next Stage? |
|---|---|---|---:|---:|---:|---|
| P1 | P1-01 | `ESP32-WROOM-32 DevKit v1` (*Robocraze ₹412–₹455 / Robu ₹459*) | 2 | 420 | 840 | Carried -> P2 TX/RX MCUs |
| P1 | P1-02 | `JSN-SR04T` Waterproof Ultrasonic (*Robu.in ₹105*) | 1 | 105 | 105 | Carried -> P2 TX Node |
| P1 | P1-03 | `HX710B` (`0–40 kPa`) Pressure Sensor + `2 m` Dip-Tube (*Robu.in ₹169 + hose*) | 1 | 200 | 200 | Carried -> P2 TX Node |
| P1 | P1-04 | `DS18B20` Waterproof Probe (`1 m`) + `4.7 kΩ` (*Robu.in ₹61–₹99*) | 1 | 75 | 75 | Carried -> P2 TX Node |
| P1 | P1-05 | `840-pt` Breadboard + Jumpers (*Robocraze ₹75 + ₹140*) | 1 | 215 | 215 | Retained in Lab Workbench |
| P1 | P1-06 | USB Cable + `60–100 L` Plastic Drum + Steel Ruler | 1 | 450 | 450 | Retained in Lab Workbench |
| P2 | P2-01 | `SX1278 Ra-02` `433 MHz` LoRa Modules (*Robocraze ₹379*) | 2 | 379 | 758 | Retained in Lab Workbench |
| P2 | P2-02 | `433 MHz` Whip Antennas + Pigtails + Headers (*Robu.in ₹70 + ₹100*) | 2 | 170 | 340 | Retained in Lab Workbench |
| P2 | P2-03 | Simulated Pump LEDs, Resistors, Buzzer & Button | 1 | 100 | 100 | Retained in Lab Workbench |
| P2 | P2-04 | `18650 2600 mAh` (*₹387* Robu) + `TP4056` (*₹22* Robocraze) + Holder | 1 | 440 | 440 | Retained in Lab Workbench |
| P3 | P3-01 | `Seeed SenseCAP M2 (SX1302)` 8-Ch LoRaWAN Gateway (*Robu.in ₹13,699*) | 1 | 13,699 | 13,699 | Carried -> P4 Campus GW #1 |
| P3 | P3-02 | Field Node #1 Core (`ESP32 ₹420` + `Ra-08H 868MHz ₹739` + `Ant ₹89` + PCB *Robu*) | 1 | 1,368 | 1,368 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-03 | Field Node #1 Sensors (`JSN-SR04T ₹105` + `HX710B ₹200` + `DS18B20 ₹75` + `INA219 ₹140` *Robu*) | 1 | 520 | 520 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-04 | `10 W` Solar (*₹1,047*) + `6 Ah LiFePO4` (*₹499*) + `CN3791` MPPT (*₹199*) + buck (*Robu*) | 1 | 1,900 | 1,900 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-05 | AMTRON 3D Lab ASA/PETG Filament + Gasket + `PG9/11` Glands | 1 | 950 | 950 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-06 | `1.5 m` Slotted Anti-Silt Stilling Well + SS Brackets | 1 | 750 | 750 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-07 | Physical Pump Smart Relay (`ESP32` + `2-Ch Opto ₹75` + `Float ₹242` + `CJX2 25A` *Robocraze/Robu*) | 1 | 2,187 | 2,187 | Carried -> P4 Sump #1 |
| P3 | P3-08 | `Raspberry Pi 4 Model B 4GB` (*₹11,519* Robu.in) + `64 GB` SD/PSU/Case | 1 | 13,000 | 13,000 | Carried -> P4 Edge Server |
| P3 | P3-09 | `30 m` Outdoor Cat6 PoE + Conduits + Commissioning Consumables | 1 | 1,500 | 1,500 | Consumed at Field Site #1 |
| P4 | P4-01 | Complete Ultrasonic Side-Drain Field Nodes (incl. Solar, ASA Case & Well) | 12 | 5,148 | 61,776 | Active Campus Fleet (`#2..#13`) |
| P4 | P4-02 | Complete Dual-Sensor Culvert/Sump Nodes (`+HX710B` + `INA219`) | 5 | 5,488 | 27,440 | Active Campus Fleet (`#14..#18`) |
| P4 | P4-03 | Hot-Spare Complete Node Kits (`1` Ultrasonic + `1` Dual avg) | 2 | 5,318 | 10,636 | Ready-Swap Inventory (`#19..#20`) |
| P4 | P4-04 | `2nd SenseCAP M2 (SX1302)` Gateway (*₹13,699* Robu) + Mast, Arrestor & PoE | 1 | 16,199 | 16,199 | Active Campus GW #2 (N+1) |
| P4 | P4-05 | `2nd` Physical Pump Smart Relay Panel (Sump #2, matches P3-07) | 1 | 2,187 | 2,187 | Active Campus Sump #2 |
| P4 | P4-06 | `256 GB NVMe SSD/Adapter` + 8-Pt PoE Switch + `600 VA` UPS | 1 | 7,000 | 7,000 | Hardens RPi 4 Edge Server |
| P4 | P4-07 | 3D Holographic Table Dedicated LAN Bridge & Calibration Markers | 1 | 2,200 | 2,200 | Feeds existing Unity/Unreal Table |
| P4 | P4-08 | 17-Site Campus Civil Mounting Hardware, Clamps & Conduits | 1 | 12,000 | 12,000 | Campus Installation |
| P4 | P4-09 | Year-1 MSG91 SMS + WhatsApp Business API Utility Credits | 1 | 5,000 | 5,000 | Phase 4 Escalation Ops |
| | | **GRAND CUMULATIVE TOTAL (Robu + Robocraze Verified)** | | | **₹1,83,835** | |

---

## 4. Reference Store Price Benchmarks Used (`2026-12-18`, Incl. GST)

- **Robu.in:** `JSN-SR04T` (`₹105`), `DS18B20 1m Probe` (`₹61–₹99`), `HX710B 0–40 kPa` (`₹149–₹179`), `ADS1115` (`₹125`), `Ai-Thinker Ra-08H 868MHz` (`₹739`), `HOPERF RFM95W-868S2R` (`₹1,089`), `865–868 MHz 1 dBi Antenna` (`₹89`), `10W 12V Solar Panel` (`₹1,047`), `3.2V 6000mAh LiFePO4 IFR32650` (`₹499`), `Elejoy CN3791 MPPT` (`₹199`), `LG 18650 2600mAh` (`₹387`), `Seeed SenseCAP M2 SX1302 Gateway` (`₹13,699`), `RAK7268V2 IN865` (`₹22,949`), `Raspberry Pi 4 Model B 4GB` (`₹11,519`), `Raspberry Pi 5 8GB` (`₹20,049`).
- **Robocraze.com:** `ESP32 DevKit` (`₹412–₹455`), `SX1278 Ra-02 433MHz` (`₹379`), `Breadboard` (`₹39–₹77`), `Jumper Kit` (`₹140`), `TP4056` (`₹18–₹26`), `2-Ch Opto Relay` (`₹70–₹83`), `Float Switch` (`₹187–₹242`), `7Semi INA219` (`₹235`), `DFRobot GL-136 0–5m IP68 SS316 Probe` (`₹6,249` optional heavy-duty sump upgrade).
