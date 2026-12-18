[Home](../Readme.md) > [04-PILOT](./README.md) > **Consolidated BOM & Cost Summary**

# Consolidated Bill of Materials (BOM) & Cost Accounting Summary

This workbook reconciles **every rupee across Phases 1–4** with **zero double-counting**: hardware carried forward from earlier phases is explicitly tracked at `₹0` incremental spend, while net-new procurement unlocks each subsequent stage.

---

## 1. Phase-by-Phase Cost Rollup

| Phase | Scope Summary | Net-New Spend (₹) | Cumulative Total (₹) | Share of Grand Total | Link |
|---|---|---:|---:|---:|---|
| **Phase 1** | Bare Sensors (`JSN-SR04T` + `Pressure` + `DS18B20`) + `2 × ESP32` + Test Drum | ₹4,400 | ₹4,400 | 1.6% | [Phase 1 Spec](./phase-01-bare-sensors-esp.md) |
| **Phase 2** | `SX1278` LoRa TX/RX Pair + Antennas + Sim LED Kit + Battery Test | ₹2,700 | ₹7,100 | 1.0% | [Phase 2 Spec](./phase-02-base-engine-lorawan.md) |
| **Phase 3** | `1 × IN865` 8-Ch Gateway + `1` Hardened Field Node + Pump Relay + Edge Server + 3D Lab Housing | ₹46,000 | ₹53,100 | 16.5% | [Phase 3 Spec](./phase-03-single-drain-e2e.md) |
| **Phase 4** | `19` Net-New Field/Spare Nodes (`12` US + `5` Dual + `2` Spare) + `2nd` Gateway + `2nd` Pump + Server Upgrade + 3D Table LAN Kit + Civil + SMS/WA Credits | ₹2,26,000 | **₹2,79,100** | 81.0% | [Phase 4 Spec](./phase-04-techcity-full-rollout.md) |
| **TOTAL** | **Complete R&D Bench -> 20-Node Tech City Azara Rollout** | **₹2,79,100** | **₹2,79,100** | **100.0%** | — |

> **Reconciliation vs. Pitch Deck (`03-PRESENTATION`):** Notice that Phase 3's net-new field PoC hardware (`₹46,000`) aligns directly with the Lean Tier-1 single-drain pilot budget (`₹48,000` including spares) presented in [pilot_bom_and_architecture.md](../03-PRESENTATION/pilot_bom_and_architecture.md), while Phases 1–2 (`₹7,100`) represent the upfront lab validation rig retained permanently on the workbench.

---

## 2. Category Breakdown Across Full Rollout (`₹2,79,100`)

| Procurement Category | Phase 1 (₹) | Phase 2 (₹) | Phase 3 (₹) | Phase 4 (₹) | Category Total (₹) | % of Budget |
|---|---:|---:|---:|---:|---:|---:|
| **Sensor Nodes & Bench Electronics** | 3,750 | 500 | 7,100 | 1,40,500 | **1,51,850** | 54.4% |
| **RF Comms (`SX1278` Bench + `2 × IN865` Gateways)** | 0 | 2,000 | 18,500 | 21,000 | **41,500** | 14.9% |
| **3D Lab ASA Enclosures, Stilling Wells & Civil Mounts** | 650 | 0 | 5,100 | 18,200 | **23,950** | 8.6% |
| **Edge Compute, UPS & 3D Holographic LAN Bridge** | 0 | 0 | 11,500 | 30,500 | **42,000** | 15.0% |
| **Physical Pump Smart Relay Panels (`2` Sumps + Sim Kit)** | 0 | 200 | 3,800 | 3,800 | **7,800** | 2.8% |
| **Year-1 Messaging Credits (SMS + WhatsApp API + DNS)** | 0 | 0 | 0 | 12,000 | **12,000** | 4.3% |
| **Phase Net-New Totals** | **4,400** | **2,700** | **46,000** | **2,26,000** | **₹2,79,100** | **100.0%** |

> *Mapping notes:* Phase 1 (`₹3,750` electronics = ESP32 + JSN-SR04T + Pressure + DS18B20 + ADS1115 + jumpers; `₹650` test drum fixture). Phase 3 (`₹7,100` node electronics+solar = `1,450 + 2,850 + 2,800`; `₹5,100` enclosure/well/cabling = `1,600 + 1,200 + 2,300`). Phase 4 (`₹1,40,500` = `78,000 + 47,500 + 15,000`; `₹30,500` compute/3D bridge = `24,000 + 6,500`).

---

## 3. Master Itemized Ledger (All Phases Combined)

| Phase | Item ID | Item Description | Qty | Unit Cost (₹) | Line Total (₹) | Carried Into Next Stage? |
|---|---|---|---:|---:|---:|---|
| P1 | P1-01 | `ESP32-WROOM-32 DevKit v1` | 2 | 450 | 900 | Carried -> P2 TX/RX MCUs |
| P1 | P1-02 | `JSN-SR04T v3.0` Waterproof Ultrasonic | 1 | 350 | 350 | Carried -> P2 TX Node |
| P1 | P1-03 | Submersible `0–5 m` Hydrostatic Pressure Probe | 1 | 1,800 | 1,800 | Carried -> P2 TX Node |
| P1 | P1-04 | `DS18B20` Stainless Temp Probe + `4.7 kΩ` | 1 | 150 | 150 | Carried -> P2 TX Node |
| P1 | P1-05 | `ADS1115` 16-Bit ADC + `150 Ω` Precision Shunt | 1 | 250 | 250 | Carried -> P2 TX Node |
| P1 | P1-06 | Breadboard + Dupont Jumper Kit | 1 | 300 | 300 | Retained in Lab Workbench |
| P1 | P1-07 | USB Data Cable + `100 L` Drum + Steel Ruler | 1 | 650 | 650 | Retained in Lab Workbench |
| P2 | P2-01 | `SX1278 Ra-02` LoRa Modules (TX + RX pair) | 2 | 550 | 1,100 | Retained in Lab Workbench |
| P2 | P2-02 | Ra-02 Breakout Headers + Pigtails + Whip Antennas | 2 | 450 | 900 | Retained in Lab Workbench |
| P2 | P2-03 | Simulated Pump Indicator LEDs, Buzzer & Button | 1 | 200 | 200 | Retained in Lab Workbench |
| P2 | P2-04 | `18650` Cell + Holder + `TP4056` + `AMS1117-3.3V` | 1 | 500 | 500 | Retained in Lab Workbench |
| P3 | P3-01 | `8-Ch IN865 (865–867 MHz)` LoRaWAN Gateway + `5.8 dBi` Ant | 1 | 18,500 | 18,500 | Carried -> P4 Campus GW #1 |
| P3 | P3-02 | Field Node #1 Core (`ESP32 + SX1276 + Ant + PCB`) | 1 | 1,450 | 1,450 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-03 | Field Node #1 Sensors (`IP68 US + Pressure + DS18B20 + ADS + INA219`) | 1 | 2,850 | 2,850 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-04 | `10 W` Solar + `6 Ah LiFePO4` + MPPT Charger + Buck | 1 | 2,800 | 2,800 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-05 | AMTRON 3D Lab ASA/PETG IP65 Enclosure + Glands | 1 | 1,600 | 1,600 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-06 | `1.5 m` Slotted Anti-Silt Stilling Well + SS Brackets | 1 | 1,200 | 1,200 | Carried -> P4 Culvert/Sump #1 |
| P3 | P3-07 | Physical Pump Smart Relay Node (`ESP32 + 25A Contactor + Float + Switch`) | 1 | 3,800 | 3,800 | Carried -> P4 Sump #1 |
| P3 | P3-08 | On-Premise Edge Server (`Mini PC / RPi 5 8GB + NVMe + Mini UPS`) | 1 | 11,500 | 11,500 | Carried -> P4 (Backup/Gw Bridge) |
| P3 | P3-09 | `30 m` Outdoor Cat6 PoE + Conduits + Commissioning Pack | 1 | 2,300 | 2,300 | Consumed at Field Site #1 |
| P4 | P4-01 | Complete Ultrasonic Side-Drain Field Nodes (incl. Solar & Well) | 12 | 6,500 | 78,000 | Active Campus Fleet (`#2..#13`) |
| P4 | P4-02 | Complete Dual-Sensor Culvert/Sump Nodes (incl. Solar & Well) | 5 | 9,500 | 47,500 | Active Campus Fleet (`#14..#18`) |
| P4 | P4-03 | Hot-Spare Complete Field Node Kits (`1` US + `1` Dual) | 2 | 7,500 | 15,000 | Ready-Swap Inventory (`#19..#20`) |
| P4 | P4-04 | `2nd` IN865 8-Ch LoRaWAN Gateway + Mast + Lightning Arrestor | 1 | 21,000 | 21,000 | Active Campus GW #2 (N+1) |
| P4 | P4-05 | `2nd` Physical Pump Smart Relay Panel (Sump #2) | 1 | 3,800 | 3,800 | Active Campus Sump #2 |
| P4 | P4-06 | Server Upgrade (`16 GB/512 GB NVMe`) + PoE Switch + `600 VA` UPS | 1 | 24,000 | 24,000 | Campus Twin + DB Core |
| P4 | P4-07 | 3D Holographic Table Low-Latency LAN Bridge & Marker Kit | 1 | 6,500 | 6,500 | Feeds existing Unity/Unreal Table |
| P4 | P4-08 | 17-Site Civil Mounting Hardware, Clamps, Conduits & Commissioning | 1 | 18,200 | 18,200 | Campus Installation |
| P4 | P4-09 | Year-1 MSG91 SMS + WhatsApp Business API Credits & DNS Mirror | 1 | 12,000 | 12,000 | Phase 4 Escalation Ops |
| | | **GRAND CUMULATIVE TOTAL** | | | **₹2,79,100** | |

---

## 4. Budget Risk & Assumptions Notes

1. **AMTRON Existing Assets Assumed Zero-Capex:** The existing **3D Printers (PETG/ASA)**, **Unity/Unreal 3D Holographic Table hardware**, and **team dev laptops** are provided by AMTRON (`₹0` new capex; only ASA filament/inserts and the ₹6,500 LAN bridge kit are budgeted).
2. **AC Submersible/Dewatering Pumps Excluded:** Both Phase 3 and Phase 4 assume existing campus/portable dewatering pumps (`<= 2 HP` single-phase) are available at Tech City sumps; we budget the **automated contactor/smart-relay control panels (`₹3,800` each)** to control them safely.
3. **Spare Ratio:** Keeping `2` complete hot-spare units (`10%` of fleet) avoids monsoon downtime if a culvert probe takes debris impact.
