[Home](../Readme.md) > [04-PILOT](./README.md) > **Phase 4: Full Tech City Azara Rollout & 3D Holographic Table**

# Phase 4 — Final Tech City Azara Rollout (`15–20` Nodes + Web HUD + 3D Holographic Table + SMS/WhatsApp)

> **Objective:** Scale the proven Phase 3 drain node across the entire **AMTRON Tech City, Azara** campus (**18 active field nodes + 2 hot spares = 20-node fleet**, **2 N+1 LoRaWAN gateways**, **2 automated pump sumps**), launch the full **PostGIS Drainage Asset Digital Twin + Upstream/Downstream Choke Detection**, connect the live **Unity / Unreal Engine 3D Holographic Table**, and enable **SMS + WhatsApp critical alert escalation** alongside the **React/CesiumJS HUD**.  
> **Scope Boundary:** Full production pilot covering React/CesiumJS HUD alerts, **Unity/Unreal 3D Holographic Table real-time telemetry & visual alerts**, and **SMS + WhatsApp** operator/citizen escalation (no Telegram). *Hardware BOM assumes AMTRON's existing 3D Holographic Table is already on-site and covers only the LAN/API bridge hardware.*

---

## 1. Itemized Bill of Materials (BOM) — Robu.in & Robocraze.com Verified

Phase 4 carries forward **Field Node #1**, **Gateway #1**, **Pump Controller #1**, and **RPi 4 Edge Server** from Phase 3 (`₹0` repeat spend) and expands to a **20-node campus fleet** (`18` active + `2` field-ready hot spares):

| Item # | Component | Specification & Vendor Benchmark | Qty | Unit Cost (₹) | Net-New Cost (₹) | Notes |
|---|---|---|---:|---:|---:|---|
| P4-CF | **Phase 3 Active Assets (Carried Forward)** | Node #1 (`Dual`), Gateway #1, Pump #1, RPi 4 4GB Edge Server | 1 set | — | **0** | Already deployed on campus |
| P4-01 | **Ultrasonic Side-Drain Nodes** | `ESP32` (₹420) + `Ra-08H`+Ant (₹948) + `JSN-SR04T` (₹105) + `DS18B20` (₹75) + `10W Solar/LiFePO4/CN3791` (₹1,900) + `3D ASA Case` (₹950) + `Stilling Well` (₹750) | 12 | 5,148 | 61,776 | Shallow campus roadside drains |
| P4-02 | **Dual-Sensor Culvert/Sump Nodes** | Base node (`₹5,148`) + `HX710B` air dip-tube (`₹200` Robu) + `INA219` (`₹140` Robu) | 5 | 5,488 | 27,440 | Plus 1 carried = **6 active** critical culverts/sumps |
| P4-03 | **Hot-Spare Complete Node Kits** | Pre-flashed spares (`1` Ultrasonic `₹5,148` + `1` Dual `₹5,488`, avg `₹5,318`) | 2 | 5,318 | 10,636 | Total campus inventory = **20** (`18 active + 2 spare`) |
| P4-04 | **2nd 8-Ch LoRaWAN Gateway Kit** | `SenseCAP M2 SX1302` (*₹13,699* Robu) + rooftop mast, arrestor & PoE (*₹2,500*) | 1 | 16,199 | 16,199 | N+1 campus overlap (East + West roofs) |
| P4-05 | **2nd Pump Smart Relay Panel** | `ESP32` + Opto-Relay + Float + `CJX2 25A` Contactor + MCB/Switch (matches P3-07) | 1 | 2,187 | 2,187 | Automates Sump #2 (total **2 active pumps**) |
| P4-06 | **Server Storage, PoE Switch & UPS** | `256 GB NVMe SSD` + USB3 enclosure (*₹2,400*) + 8-pt Gigabit PoE Switch (*₹2,200*) + `600 VA` UPS (*₹2,400*) | 1 | 7,000 | 7,000 | Hardens P3 RPi 4 4GB (`<10% CPU` @ 1.3 msg/s) |
| P4-07 | **3D Holographic Table LAN Bridge Kit** | Dedicated low-latency Gigabit switch/router link + calibration markers for Unity/Unreal PC | 1 | 2,200 | 2,200 | Bridges existing AMTRON 3D table to Go API |
| P4-08 | **Campus Civil Mounting & Conduits** | Heavy SS clamps, anchor bolts, junction boxes, UV conduits across 17 new sites | 1 | 12,000 | 12,000 | Field civil & electrical installation |
| P4-09 | **Year-1 SMS & WhatsApp Alert Credits** | MSG91 (`5,000` SMS ~₹1,500) + WhatsApp Business API utility messages (~₹3,500/yr) | 1 | 5,000 | 5,000 | Enables Phase 4 SMS + WhatsApp escalation |
| | **Phase 4 Net-New Total** | | | | **₹1,44,438** | *Grand Total (Phases 1–4): ₹1,83,835* |

> **Optional Heavy-Duty Sump Upgrade:** Replacing `HX710B` air-column dip tubes (`₹200`) with **DFRobot Gravity GL-136 SS316 submersible probes (`₹6,249` on Robocraze)** + **ADS1115 (`₹125` on Robu)** adds `₹6,174` per deep sump if direct sewage immersion is preferred over dip-tube isolation.

---

## 2. System Architecture

Phase 4 elevates single-point monitoring into a **Topology-Aware Campus Digital Twin**: every sensor node sits along directed PostGIS drain segments (`upstream_node -> downstream_node`), enabling **choke localization**, simultaneous **React/CesiumJS 3D web HUD** + **Unity/Unreal 3D Holographic Table** streaming, and tiered **SMS + WhatsApp** alerting:

```text
+-------------------------------------------------------------------+
|  Tech City Azara Field Layer (18 Active Nodes + 2 Pump Relays)    |
|  - 12x Ultrasonic Side-Drains | 6x Dual Culvert/Sump Nodes        |
+----------------+---------------------------------+----------------+
                 | IN865 LoRaWAN Uplink/Downlink   | Class-C / Wi-Fi
                 v                                 v
+-----------------------------------+    +--------------------------+
|  2x 8-Ch LoRaWAN Gateways (N+1)   |    | 2x Sump Pump Contactor   |
|  (East & West Wing Rooftops)      |    | Panels (Sump #1 & #2)    |
+----------------+------------------+    +-------------^------------+
                 | PoE Ethernet                        |
                 v                                     |
+-------------------------------------------------------------------+
|  AMTRON Edge Server Cluster (Docker Compose + PostGIS)            |
|                                                                   |
|  [ChirpStack v4] --> [Mosquitto MQTT] <--> [Go Twin Engine]       |
|                                             - Telemetry & QA      |
|                                             - Topology Choke Engine|
|                                             - Pump FSM (2 Sumps)  |
|                                             - Desilting CMMS API  |
|                                             - Alert Router        |
|        +--------------------+--------------------+--------+       |
|        |                    |                    |        |       |
|        v                    v                    v        v       |
| [TimescaleDB +       [React/CesiumJS     [Unity/Unreal   [Notify  |
|  PostGIS Twin]        Web HUD + Alerts]   3D Holo Table]  Worker] |
|  - drain_segments     - 2.5D/3D Campus    - ws://.../holo - SMS   |
|  - maintenance_logs   - Desilting CMMS    - REST Snapshot - Whats |
+-------------------------------------------------------------------+
```

---

## 3. Flow Diagram (Topology Choke Detection, 3D Holo Stream & Multi-Channel Alerts)

```mermaid
flowchart TD
    A[20-Node Fleet Uplinks -> 2 Gateways -> ChirpStack] --> B[Mosquitto MQTT -> Go Twin Engine]
    B --> C[Deduplicate Multi-Gateway Rx Pick Best RSSI/SNR]
    C --> D[Persist Telemetry & Evaluate Single-Node Δh / Fill %]
    D --> E[Run Upstream-Downstream Topology Correlation]
    E --> F{Upstream >=70% Rising AND Downstream <25% Flat?}
    F -- Yes --> G[Synthesize BLOCKAGE_CHOKE_ALERT on Segment ID]
    F -- No --> H[Broadcast State Frame to Two Live Viewers]
    G --> H
    H --> I1[React/CesiumJS HUD: Pin Color + Segment Glow + Alert Toast]
    H --> I2[Unity/Unreal 3D Holographic Table: WebSocket Water Mesh Height + 3D Pop-up Alerts]
    G --> J{Severity == RED or CHOKE or PUMP_FAULT?}
    D --> J
    J -- Yes --> K[Notify Worker Cooldown Filter -> MSG91 SMS + WhatsApp Business API]
    J -- No --> L[Log Only in DB + HUD Event Ticker]
```

---

## 4. Functional Requirements (`FR`)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| **P4-FR-01** | **Multi-Gateway Deduplication** | When both East & West gateways receive the same uplink, ChirpStack/Go deduplicates cleanly and logs the strongest gateway `RSSI/SNR`. |
| **P4-FR-02** | **PostGIS Drainage Asset Twin** | Campus GIS models all monitored `drain_segments`, `culverts`, and `sumps` as connected directed lines/nodes with depth, width, invert elevation, and last desilted date. |
| **P4-FR-03** | **Upstream-Downstream Choke Rule** | Go detects likely physical blockage (`BLOCKAGE_CHOKE_ALERT`) when upstream node exceeds `70%` fill while immediate downstream node remains `<25%` (`Δ < 15 mm`) over `10 min`. |
| **P4-FR-04** | **Unity/Unreal 3D Holographic Stream** | Go pushes delta frames (`1 Hz` max batch or event-driven) over `ws://.../ws/holo` and serves full campus geojson/telemetry over `GET /api/v1/holo/snapshot` for Unity/Unreal table rendering + 3D alert overlays. |
| **P4-FR-05** | **Dual Output Dashboard Parity** | Every node status change (`GREEN/AMBER/RED/OFFLINE`), active blockage alert, and pump ON/OFF badge matches identically between React/CesiumJS HUD and Unity/Unreal 3D Holographic Table. |
| **P4-FR-06** | **SMS + WhatsApp Escalation** | Critical events (`RED >=75%`, `BLOCKAGE_CHOKE_ALERT`, `PUMP_DRY_RUN_TRIP`, `NODE_OFFLINE >15m`) trigger Go notification worker dispatching template messages via **WhatsApp Business API** and **SMS (MSG91)**. |
| **P4-FR-07** | **Desilting & Maintenance CMMS** | Operators open/close cleaning work orders on choke-flagged drain segments directly from the React HUD; clearing a ticket records `desilted_at` and resets blockage bias. |

---

## 5. Non-Functional Requirements (`NFR`)

| ID | Category | Target Metric |
|---|---|---|
| **P4-NFR-01** | **3D Holographic Stream FPS & Latency** | `<= 300 ms` WebSocket delta push from Go ingest to Unity/Unreal 3D Table scene update; non-blocking ring buffer ensures Unity slowness never stalls DB ingest. |
| **P4-NFR-02** | **Fleet Capacity & Uptime** | Sustains `20+` nodes (`15 s` flood cadence = `1.33 msg/s` peak) at `>= 99.5%` service availability on local Edge Server + UPS. |
| **P4-NFR-03** | **Alert Anti-Storm Rate Limit** | WhatsApp/SMS dispatcher enforces per-node `15-minute` cooldown and `3-recipient` role routing (`Duty Engineer`, `Pump Operator`, `AMTRON Facility Lead`) to avoid billing spikes. |
| **P4-NFR-04** | **Gateway N+1 Coverage** | Every active campus node must remain reachable by `>= 1` gateway if either rooftop gateway goes offline for maintenance. |
| **P4-NFR-05** | **Data Retention** | Raw `telemetry_raw` retained `90 days`, `15-minute` continuous aggregates retained `>= 2 years` with automated TimescaleDB compression. |

---

## 6. Features & Campus Acceptance Checklist

### Core Phase 4 Features
- **Synchronized Dual Visualization:**
  - **Browser Command Center (`React + CesiumJS`):** Detailed time-series inspection, alert acknowledgment, sensor health/battery table, desilting CMMS work orders, and remote pump controls.
  - **AMTRON Showcase (`Unity / Unreal 3D Holographic Table`):** Volumetric 3D water-level columns/ribbons across Tech City blocks, pulsing red/amber holographic warning pylons, animated directional drainage flow arrows, and animated pump-active indicators.
- **Role-Based SMS + WhatsApp Dispatch:** Structured alert cards including node name, block/landmark, water depth (`cm` & `%`), `Δh/5m`, and direct React HUD deep-link.

### Campus Rollout Sign-Off Gate
- [ ] **RF Survey Passed:** All `18` installation points verify `RSSI >= -112 dBm` during single-gateway failover simulation (power off East gateway -> West covers campus, and vice versa).
- [ ] **Unity/Unreal 3D Table Live Sync:** Injecting a simulated multi-node surge updates both React/CesiumJS HUD and Unity/Unreal 3D Holographic Table scene within `<= 1 second`.
- [ ] **SMS + WhatsApp E2E Verified:** Triggering `RED` (`>=75%`) and `BLOCKAGE_CHOKE_ALERT` delivers real WhatsApp template + SMS alert to designated operator phones within `<= 10 seconds`.
- [ ] **Choke & CMMS Drill Passed:** Creating an artificial upstream weir triggers `BLOCKAGE_CHOKE_ALERT` -> operator resolves CMMS cleaning ticket -> normal gradient resumes.

---

## 7. Tech Stack

| Layer | Selection | Role in Phase 4 |
|---|---|---|
| **RF / Field Hardware** | `18` Active IN865 Nodes + `2` Spares + `2` 8-ch Gateways + `2` Pump Relays | Campus-wide LoRaWAN N+1 sensing & actuation |
| **Backend & Topology Engine** | **Go 1.23+** (`ChirpStack Adapter`, `Choke Engine`, `WebSocket Hub`, `Notify Worker`) | Unified telemetry, topology, 3D stream & alert routing |
| **Spatial + Time-Series DB** | **PostgreSQL 16 + TimescaleDB 2.x + PostGIS 3.4** | Asset graph (`drain_segments`), CMMS tickets, compressed telemetry |
| **Web Operations HUD** | **React 18 + TypeScript + CesiumJS + Charting (`uPlot`/`Recharts`)** | Campus GIS command HUD, CMMS & pump control |
| **3D Holographic Table Client** | **Unity / Unreal Engine Desktop App** | Consumes Go `ws://.../ws/holo` + `GET /api/v1/holo/snapshot` (or Mosquitto `holo/campus/state`) |
| **External Alerts (Phase 4 Only)** | **WhatsApp Business API** (Gupshup/Meta) + **MSG91 SMS API** | Outbound field alerts on `RED` / `CHOKE` / `FAULT` |

---

## 8. Data & Integration Schema

### 8.1 PostGIS Campus Twin & CMMS Schema (`migrations/003_phase4_campus_twin.sql`)

```sql
CREATE TABLE drain_segments (
    segment_id       TEXT PRIMARY KEY,               -- e.g. 'SEG-TC-NORTH-04'
    name             TEXT NOT NULL,
    geom             GEOMETRY(LineString, 4326) NOT NULL,
    upstream_node    INTEGER REFERENCES nodes(node_id),
    downstream_node  INTEGER REFERENCES nodes(node_id),
    width_mm         INTEGER NOT NULL,
    depth_mm         INTEGER NOT NULL,
    slope_pct        REAL,
    last_desilted_at TIMESTAMPTZ
);

CREATE TABLE maintenance_tickets (
    ticket_id    BIGSERIAL PRIMARY KEY,
    segment_id   TEXT REFERENCES drain_segments(segment_id),
    node_id      INTEGER REFERENCES nodes(node_id),
    issue_type   TEXT NOT NULL,                     -- 'CHOKE_SUSPECTED' | 'SENSOR_FOULING' | 'SILTING'
    status       TEXT NOT NULL DEFAULT 'OPEN',      -- 'OPEN' | 'IN_PROGRESS' | 'RESOLVED'
    opened_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at  TIMESTAMPTZ,
    notes        TEXT
);

CREATE TABLE notification_roster (
    recipient_id SERIAL PRIMARY KEY,
    full_name    TEXT NOT NULL,
    role         TEXT NOT NULL,                     -- 'ENGINEER' | 'PUMP_OP' | 'FACILITY_LEAD'
    phone_e164   TEXT NOT NULL,                     -- '+9198...'
    enable_sms   BOOLEAN NOT NULL DEFAULT TRUE,
    enable_wa    BOOLEAN NOT NULL DEFAULT TRUE
);
```

### 8.2 Unity / Unreal 3D Holographic Table WebSocket Contract (`ws://.../ws/holo`)

Initial load pulls `GET /api/v1/holo/snapshot` (node local coordinates `[lat, lon, elev_m]`, drain polylines, max depths). Live deltas stream as compact JSON frames:

```json
{
  "msg_type": "HOLO_CAMPUS_FRAME",
  "seq": 9821,
  "timestamp": "2026-12-18T16:50:12+05:30",
  "nodes": [
    {
      "code": "TC-CULV-04",
      "depth_mm": 940,
      "fill_pct": 78.3,
      "delta_5m_mm": 110,
      "severity": "RED",
      "stale": false
    }
  ],
  "segments": [
    { "segment_id": "SEG-TC-NORTH-04", "flow_state": "CHOKED", "risk_score": 0.91 }
  ],
  "pumps": [
    { "pump_id": "PUMP-SUMP-01", "state": "ON", "mode": "AUTO" }
  ],
  "active_alerts": [
    {
      "alert_id": 412,
      "target": "SEG-TC-NORTH-04",
      "severity": "RED",
      "headline": "Upstream Culvert Choke Suspected (+110 mm / 5m)"
    }
  ]
}
```

### 8.3 Phase 4 Outbound WhatsApp / SMS Payload (`notify-worker`)

```json
{
  "alert_id": 412,
  "channels": ["WHATSAPP", "SMS"],
  "template": "tc_flood_critical_v1",
  "vars": {
    "zone": "Tech City North Culvert (TC-CULV-04)",
    "level": "94 cm (78%)",
    "rate": "+11 cm in 5 min",
    "action": "Sump Pump #1 AUTO-ON; inspect SEG-TC-NORTH-04 grate"
  }
}
```

---

## 9. Deployment Strategy (Campus Wave Rollout & O&M)

1. **Wave 1 — RF Survey & Gateway #2 Install (Days 1–3):** Survey all `17` new drain/culvert locations with a walking OTAA test node (`P3 spare`). Mount Gateway #2 on the opposite campus wing (`lightning arrestor + grounded mast`) until every node hits `RSSI >= -112 dBm` on at least one gateway.
2. **Wave 2 — Batch Bench Provisioning & Fabrication (Days 4–8):** AMTRON 3D Lab batch-prints `19` enclosures (`17` deploy + `2` spares); team flashes firmware, burns unique `DevEUI/AppKey` into NVS, and performs rapid bucket calibration & `10-minute` spray verification inside the lab before carrying to field.
3. **Wave 3 — Physical Drain & Sump Wave Installation (Days 9–14):** Install `6` critical dual-sensor culvert/sump nodes + Sump Pump #2 first (highest flood value), followed by `12` ultrasonic side-drain nodes along campus storm lines. Populate PostGIS `drain_segments` coordinates as each bracket locks in.
4. **Wave 4 — React HUD, 3D Holographic Table & SMS/WhatsApp Cutover (Days 15–18):** Configure Unity/Unreal 3D Holographic Table PC on the low-latency campus VLAN pointing at `ws://<edge-ip>:8080/ws/holo`, whitelist `MSG91` DLT + Meta WhatsApp templates, and run a campus mock-flood & pump-failover drill with AMTRON facility engineers.
5. **Preventive O&M Routine (Monsoon SOP):**
   - Weekly: Flush bottom removable silt cap on stilling wells; wipe ultrasonic transducers with damp cloth.
   - Monthly: Check `INA219` solar charge curves in React HUD & verify pump contactor mechanical trip test (`MANUAL -> AUTO`).
   - Swap-and-Repair: Keep the `2` hot spares permanently charged so any damaged field node swaps in `< 15 minutes` while faulty hardware returns to the Phase 1–2 lab bench.

---
*Previous:* [Phase 3: Single Drain E2E](./phase-03-single-drain-e2e.md) | *Summary:* [BOM & Cost Summary](./bom-and-cost-summary.md)
