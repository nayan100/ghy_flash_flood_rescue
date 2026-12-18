[Home](../Readme.md) > [04-PILOT](./README.md) > **Phase 3: Single Actual Drain E2E Pilot**

# Phase 3 — Single Actual Drain E2E Pilot (Tech City Azara)

> **Objective:** Move out of the lab onto **1 real storm drain / culvert at AMTRON Tech City, Azara** and run a full 14–30 day end-to-end (`E2E`) field pilot: harden hardware inside an AMTRON 3D Lab PETG/ASA enclosure + slotted anti-silt stilling well, upgrade RF to an **8-channel IN865 (865–867 MHz) LoRaWAN gateway + ChirpStack**, wire a **physical AC pump smart relay**, and monitor live drain & pump state on the **React/CesiumJS HUD**.  
> **Scope Boundary:** **React/CesiumJS HUD alerts + physical pump relay only** (no Unity/Unreal 3D Holographic Table, no Telegram, no SMS, no WhatsApp — those activate in Phase 4). The Phase 1–2 `SX1278` bench rig stays intact in the lab as the regression/calibration bench.

---

## 1. Itemized Bill of Materials (BOM) — Robu.in & Robocraze.com Verified

| Item # | Component | Specification & Vendor Benchmark | Qty | Unit Cost (₹) | Net-New Cost (₹) | Notes |
|---|---|---|---:|---:|---:|---|
| P3-CF | **Phases 1–2 Lab Bench Kit (Retained)** | Bench calibration drum, SX1278 TX/RX pair, spare DevKit | 1 | — | **0** | Kept intact in lab (`₹3,523` prior spend) |
| P3-01 | **8-Ch LoRaWAN Gateway (`865–868 MHz`)** | `Seeed SenseCAP M2 (SX1302)` multi-platform gateway — *Robu.in ₹13,699* | 1 | 13,699 | 13,699 | Carries into Phase 4 as Gateway #1 (`IN865` channel plan) |
| P3-02 | **Field Node #1 Core Electronics** | `ESP32` (*₹420*) + `Ai-Thinker Ra-08H 868 MHz` (*₹739* Robu) + `868 MHz` whip (*₹89* Robu) + PCB (*₹120*) | 1 | 1,368 | 1,368 | India ISM OTAA node (*optional RFM95W ₹1,089 adds ₹350*) |
| P3-03 | **Field Node #1 Sensor Suite** | `JSN-SR04T` (*₹105* Robu) + `HX710B` dip-tube (*₹200* Robu) + `DS18B20` (*₹75* Robu) + `INA219` (*₹140* Robu) | 1 | 520 | 520 | *Optional GL-136 SS316 submersible probe ₹6,249 on Robocraze* |
| P3-04 | **Solar & LiFePO4 Power Subsystem** | `10 W` 12 V panel (*₹1,047*) + `3.2 V 6 Ah LiFePO4` (*₹499*) + `CN3791` MPPT (*₹199*) + buck/fuse (*₹155*) — *Robu.in* | 1 | 1,900 | 1,900 | 5+ days autonomy in monsoon cloud cover |
| P3-05 | **3D Lab Enclosure (PETG/ASA)** | ASA filament (`~300 g`) + silicone O-ring + `PG9/PG11` glands + SS fasteners | 1 | 950 | 950 | Printed on existing AMTRON 3D Lab printers |
| P3-06 | **Slotted Anti-Silt Stilling Well** | `1.5 m` perforated uPVC/HDPE stilling tube, silt cap, SS L-brackets & anchor bolts | 1 | 750 | 750 | Rejects floating plastic & dampens turbulence |
| P3-07 | **Physical Pump Smart Relay Node** | `ESP32` (*₹420*) + `2-ch Opto Relay` (*₹75* Robocraze) + `Float Switch` (*₹242* Robocraze) + `CJX2 25A` Contactor/MCB/Switch (*₹1,450*) | 1 | 2,187 | 2,187 | Controls 1 real pilot sump pump (`<= 2 HP`) |
| P3-08 | **On-Premise Edge Server** | `Raspberry Pi 4 Model B 4GB` (*₹11,519* Robu.in) + `64 GB` high-endurance SD/PSU/case (*₹1,481*) | 1 | 13,000 | 13,000 | *₹0 if hosted on an existing AMTRON Linux PC* |
| P3-09 | **Field Cabling & Site Consumables** | `30 m` Cat6 outdoor PoE cable, HDPE flex conduits, glands, desiccant, zip ties | 1 | 1,500 | 1,500 | Field civil & electrical installation |
| | **Phase 3 Net-New Total** | | | | **₹35,874** | *Cumulative (P1–P3): ₹39,397 (or ₹26,397 w/ existing PC)* |

---

## 2. System Architecture

Phase 3 swaps the Phase 2 `PacketSource` adapter from bench `SX1278` to **ChirpStack LoRaWAN IN865** over Mosquitto MQTT, adds `INA219` power telemetry, enforces field silt-fouling QA rules, and closes the hardware loop onto a real AC sump pump contactor:

```text
+-----------------------------------------------+
|  Field Drain / Culvert #1 (Tech City Azara)   |
|  - Slotted Anti-Silt Stilling Well            |
|  - 3D-Lab PETG/ASA IP65 Enclosure + Solar     |
|  - Ultrasonic + Pressure + Temp + INA219      |
|  - ESP32 + SX1276 (865-867 MHz OTAA)          |
+-----------------------+-----------------------+
                        | LoRaWAN IN865 (SF7-SF10 ADR)
                        v
+-----------------------------------------------+
|  AMTRON Rooftop: 8-Ch LoRaWAN Gateway         |
+-----------------------+-----------------------+
                        | Semtech UDP / Basics Station (PoE Cat6)
                        v
+-----------------------------------------------------------------------+
|  On-Premise Edge Server (Docker Compose)                              |
|                                                                       |
|  [ChirpStack v4] ---> [Mosquitto MQTT] <---> [Go E2E Engine]          |
|    (OTAA Keys,          (application/+/      - ChirpStack Adapter     |
|     ADR, Downlink)       event/up)           - Silt/Drift QA Rules    |
|                                              - Δh & 75%/25% Hysteresis|
|                                              - Pump Command Publisher |
|                                                  |            |       |
|                     +----------------------------+            |       |
|                     v                                         v       |
|          [TimescaleDB + PostGIS]                   [React/CesiumJS]   |
|          - telemetry_raw                           - Live 1-node HUD  |
|          - drain_assets (1st node)                 - Alerts & Charts  |
|          - pump_events                             - Manual Override  |
+---------------------------------+-------------------------------------+
                                  | Wi-Fi LAN / LoRaWAN Class-C Downlink
                                  v
+-----------------------------------------------------------------------+
|  Pilot Sump Pump Panel (IP55 DIN Box)                                 |
|  [ESP32 Relay Controller] -> [Opto Relay] -> [25A AC Contactor]       |
|  Inputs: Hardware Dry-Run Float Switch + Manual AUTO/OFF/FORCE Switch |
+-----------------------------------------------------------------------+
```

---

## 3. Data & Pump Control Flow Diagram

```mermaid
flowchart TD
    A[Drain Node #1 Wakes Every 60s or 15s Flood Mode] --> B[Measure H_us, H_pr, Temp, V_bat, I_solar]
    B --> C[Send 12B OTAA Uplink @ IN865 to 8-Ch Gateway]
    C --> D[ChirpStack Decrypts -> Publishes Base64 JSON to Mosquitto]
    D --> E[Go Engine Unpacks Payload & Runs Field QA]
    E --> F{Drift abs_diff > 40mm for >30m OR Stale?}
    F -- Yes --> G[Raise SENSOR_FOULING / MAINT Alert on React HUD]
    F -- No --> H[Store Telemetry & Compute fill_pct + Δh_5m]
    H --> I{fill_pct >= 75% AND pump_state == OFF?}
    I -- Yes --> J[Publish CMD_PUMP_ON to Pump Relay Controller]
    J --> K{Float Switch Wet AND Switch == AUTO?}
    K -- Yes --> L[Latch 25A Contactor ON + Report Ack to Go & HUD]
    K -- No --> M[Reject Auto-Start -> Log PUMP_INTERLOCK_BLOCKED on HUD]
    I -- No --> N{fill_pct < 25% AND pump_state == ON?}
    N -- Yes --> O[Publish CMD_PUMP_OFF Hysteresis Clear -> Release Contactor]
    N -- No --> P[Update React/CesiumJS HUD Telemetry & Alert Stream]
    L --> P
    M --> P
    O --> P
```

---

## 4. Functional Requirements (`FR`)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| **P3-FR-01** | **IN865 LoRaWAN OTAA Join** | Field Node #1 securely joins ChirpStack v4 using `IN865` channels (`865.0625, 865.4025, 865.985 MHz`) and rejoins automatically after power cycle. |
| **P3-FR-02** | **Adaptive Reporting Cadence** | Node samples every `60 s` in dry weather (`GREEN`) and switches via LoRaWAN downlink/local rule to `15 s` high-frequency mode when `fill_pct >= 40%`. |
| **P3-FR-03** | **Silt & Fouling QA Engine** | Go engine flags `SENSOR_FOULING` when `|h_us - h_pr| > 40 mm` continuously for `30 min` or ultrasonic returns locked flat echo while pressure changes. |
| **P3-FR-04** | **Physical Pump Automation** | At `fill_pct >= 75%` (`2` consecutive ticks), Go dispatches `CMD_PUMP_ON`; pump turns OFF only when `fill_pct < 25%` (`50%` hysteresis band). |
| **P3-FR-05** | **Hardware Safety Interlocks** | Relay controller refuses remote `ON` if sump **dry-run float switch** is open or panel selector is set to hardware `OFF`/`MANUAL`, reporting exact interlock reason to Go. |
| **P3-FR-06** | **React/CesiumJS E2E HUD** | Single live drain marker on Tech City CesiumJS map shows real depth (`cm`), `%` fill gauge, `V_bat`, RF `RSSI/SNR`, alert drawer, and manual Pump Override button. |

---

## 5. Non-Functional Requirements (`NFR`)

| ID | Category | Target Metric |
|---|---|---|
| **P3-NFR-01** | **Ingress & Weatherproofing** | 3D-printed ASA/PETG housing + PG cable glands withstand monsoon rain (`IP65` splash + `45 °C` afternoon sun without warping). |
| **P3-NFR-02** | **Solar Energy Autonomy** | Node consumes `<= 25 mWh` per `60 s` cycle (deep sleep `< 150 µA`); `6 Ah LiFePO4` runs `>= 5 days` with zero direct sunlight. |
| **P3-NFR-03** | **RF Link Margin** | Gateway-to-drain link across Tech City campus maintains `RSSI >= -112 dBm`, `SNR >= -5 dB`, and `< 2%` frame loss over 14 days. |
| **P3-NFR-04** | **Actuator Safety Fail-Safe** | Hardware watchdog timer on Pump ESP32 turns contactor `OFF` if `CMD_HEARTBEAT` / water safety poll drops or float opens (`<= 2 s` cutoff). |
| **P3-NFR-05** | **Zero Data Loss on LAN Drop** | Edge server stores all data locally on NVMe; sensor buffers up to `20` missed ticks in RTC RAM if gateway reboots. |

---

## 6. Features & Phase-Gate Exit Criteria

### Core Phase 3 Features
- **Field-Ready 3D-Printed Hardware Package:** Modular internal DIN/brass-insert carrier tray + downward sonic wave-guide port + side-mounted pressure cable gland + anti-silt slotted tube.
- **Battery & Solar Health Monitoring:** Real-time `V_bat` and solar charge state trends logged per packet (`vbat_mv` + `solar_mv`) so dead batteries never cause silent blind spots.
- **Authorized Web Override:** Password-protected control on React/CesiumJS HUD allowing operators to send manual `PUMP START / STOP` commands during inspection.

### Go / No-Go Exit Gate to Unlock Phase 4
- [ ] **14-Day Live Monsoon / Hose Stress Soak:** `>= 98%` packet reception rate and `0` water ingress droplets inside the 3D-printed PETG/ASA chamber after heavy rain / hose spray test.
- [ ] **Controlled Drain Fill & Auto-Pump Test:** Filling the pilot culvert/sump triggers `AMBER` (`>=40%`), then `RED` (`>=75%`) + physical pump start within `<= 5 s`, pumping down cleanly to `<25%` before auto-shutoff.
- [ ] **Dry-Run Interlock Verified:** Manually lifting/tripping the float switch stops pump immediately and emits `PUMP_DRY_RUN_TRIP` on the React/CesiumJS HUD.
- [ ] **Silt Maintenance Workflow Checked:** Intentional mud/plastic obstruction inside the ultrasonic beam triggers `SENSOR_FOULING` while hydrostatic pressure keeps reporting accurate depth.

---

## 7. Tech Stack

| Layer | Selection | Purpose |
|---|---|---|
| **Field Node Firmware** | PlatformIO (`MCCI LoRaWAN LMIC` library, ESP32 `esp_deep_sleep`) | Class-A IN865 OTAA telemetry + battery conservation |
| **LoRaWAN Network Server** | **ChirpStack v4** (`Gateway Bridge + Server + Postgres`) | Manages IN865 channels, DevEUI/AppKey security, ADR, and MQTT integration |
| **Ingestion & Control Engine** | **Go 1.23+** (`internal/ingest/chirpstack.go`, `internal/pump/fsm.go`) | Reuses Phase 2 Δh logic; adds ChirpStack decoder, QA & pump state machine |
| **Broker & Database** | **Mosquitto 2.x** + **TimescaleDB / PostGIS** | Adds spatial geometry (`POINT`) for drain asset mapping |
| **Web HUD** | **React 18 + CesiumJS** (`WebSocket + REST Control`) | Live drain pin, pump contactor state badge, and HUD alerts |

---

## 8. Data & Schema Evolution

### 8.1 ChirpStack MQTT Uplink Envelope (`application/{app_id}/device/{dev_eui}/event/up`)

```json
{
  "deduplicationId": "7f3a1c2e-8b90-4a1d-9c22-112233445566",
  "time": "2026-12-18T11:45:00+05:30",
  "deviceInfo": { "devEui": "70b3d57ed005a001", "deviceName": "TC-DRAIN-01" },
  "fPort": 10,
  "fCnt": 1042,
  "data": "AAEERAJAAgB2G8QACA==",
  "rxInfo": [{ "gatewayId": "ac1f09fffe012233", "rssi": -88, "snr": 8.5 }]
}
```
*(Go base64-decodes `data` -> runs the exact Phase 2 `12-byte` binary parser + adds `gatewayId` & `fCnt` tracking!)*

### 8.2 Phase 3 SQL Extensions (`migrations/002_phase3_field_pump.sql`)

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

ALTER TABLE nodes
    ADD COLUMN dev_eui TEXT UNIQUE,
    ADD COLUMN node_type TEXT NOT NULL DEFAULT 'DRAIN', -- DRAIN | CULVERT | SUMP
    ADD COLUMN geom GEOMETRY(Point, 4326),
    ADD COLUMN mount_height_mm INTEGER NOT NULL DEFAULT 1500,
    ADD COLUMN last_seen_at TIMESTAMPTZ;

CREATE TABLE pump_controllers (
    pump_id         TEXT PRIMARY KEY,              -- e.g. 'PUMP-SUMP-01'
    linked_node_id  INTEGER NOT NULL REFERENCES nodes(node_id),
    mode            TEXT NOT NULL DEFAULT 'AUTO',  -- AUTO | MANUAL_ON | MANUAL_OFF
    actual_state    TEXT NOT NULL DEFAULT 'OFF',   -- ON | OFF | FAULT_DRY_RUN
    last_command_at TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE pump_events (
    event_id    BIGSERIAL PRIMARY KEY,
    time        TIMESTAMPTZ NOT NULL DEFAULT now(),
    pump_id     TEXT NOT NULL REFERENCES pump_controllers(pump_id),
    action      TEXT NOT NULL,                     -- CMD_ON | CMD_OFF | DRY_RUN_TRIP | OVERRIDE
    trigger_pct REAL,
    actor       TEXT NOT NULL                      -- 'AUTO_FSM' or operator username
);
```

---

## 9. Deployment Strategy (Field Commissioning SOP)

1. **Enclosure & Bracket Fabrication (AMTRON 3D Lab):** Print housing in UV-stabilized **ASA** (or dark grey PETG with conformal coat on PCB), fit `3 mm` silicone perimeter gasket, install `PG9/PG11` glands pointing **downward** to prevent rain tracking, and pre-bench test IP65 spray seal for `10 min`.
2. **Stilling Well Installation:** Anchor `1.5 m` slotted uPVC/HDPE stilling tube vertically against the concrete drain wing wall using SS expansion bolts (`10 cm` clearance above silt bed, bottom removable flush cap for servicing).
3. **Solar & Orientation Check:** Mount `10 W` solar panel facing **True South @ ~26° tilt** (Guwahati latitude `26.14° N`), unshaded between 09:00–15:00 IST.
4. **Gateway Placement:** Mount 8-ch IN865 gateway on AMTRON main building terrace/high mast with clear line-of-sight toward the pilot drain; run single Cat6 PoE cable indoors to Edge Server + UPS.
5. **Provision & Verify E2E:** Provision `DevEUI/AppKey` in ChirpStack, flip battery switch on Field Node #1, confirm OTAA join frame -> `telemetry_raw` insert -> React/CesiumJS HUD green pin -> run hose/bucket wet-trigger check on physical sump contactor in `AUTO` mode.

---
*Previous:* [Phase 2: Base Go Engine & LoRa](./phase-02-base-engine-lorawan.md) | *Next:* [Phase 4: Tech City Campus Rollout & 3D Holographic Table](./phase-04-techcity-full-rollout.md)
