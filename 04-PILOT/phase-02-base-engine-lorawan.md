[Home](../Readme.md) > [04-PILOT](./README.md) > **Phase 2: Base Engine + LoRa TX/RX + React/CesiumJS HUD**

# Phase 2 — Go Base Ingestion Engine + ESP32/SX1278 LoRa TX/RX + Delta Alerts

> **Objective:** Cut the USB cable between the sensor rig and workstation using a low-cost **ESP32 + SX1278 LoRa TX/RX pair (`~₹1,098` RF add-on)**, build the core **Go ingestion & sliding-window `Δh` / `dh/dt` alerting engine**, store telemetry in **Mosquitto + TimescaleDB**, and surface live readings & water-level change alerts in a **React/CesiumJS HUD**.  
> **Scope Boundary:** Uses **React/CesiumJS HUD alerts only** (no Unity/Unreal 3D Holographic Table, no Telegram, no SMS, no WhatsApp). Pump automation uses a simulated LED/HUD indicator. **Phase 3** swaps only the RF transport layer to an 8-ch IN865 LoRaWAN gateway without changing core Go alerting logic.

---

## 1. Itemized Bill of Materials (BOM) — Robu.in & Robocraze.com Verified

| Item # | Component | Specification & Vendor Benchmark | Qty | Unit Cost (₹) | Net-New Cost (₹) | Notes |
|---|---|---|---:|---:|---:|---|
| P2-CF | **Phase 1 Bench Kit (Carried Forward)** | `2 × ESP32`, `JSN-SR04T`, `HX710B` Dip-Tube, `DS18B20`, Breadboard, Drum | 1 | — | **0** | Already purchased (`₹1,885` value) |
| P2-01 | **SX1278 LoRa Transceivers (Ra-02)** | `433 MHz` SPI LoRa modules (1 TX + 1 RX) — *Robocraze ₹379 (Robu ₹749)* | 2 | 379 | 758 | TX/RX bench RF link |
| P2-02 | **LoRa Antennas & Breakout Pack** | Rubber/whip antennas (`₹70` Robu) + U.FL-to-SMA pigtails & headers (`₹100`) | 2 | 170 | 340 | Total LoRa TX/RX RF add-on = **₹1,098** |
| P2-03 | **Simulated Pump Output Kit** | LEDs, `220 Ω` resistors, active buzzer, tactile push-button — *Robu/Robocraze* | 1 | 100 | 100 | Simulates `>=75%` pump ON trigger |
| P2-04 | **Portable TX Battery Test Kit** | `18650 2600 mAh` (`₹387` Robu) + `TP4056` (`₹22` Robocraze) + holder (`₹31`) | 1 | 440 | 440 | Enables untethered 250 m range test |
| P2-05 | **Lab Host Workstation** | Existing Linux/Docker laptop running Go engine, Mosquitto, TimescaleDB, React | 1 | 0 | 0 | Existing dev machine |
| | **Phase 2 Net-New Total** | | | | **₹1,638** | *Cumulative spend (P1+P2): ₹3,523* |

> **RF Band Note:** The `SX1278 (Ra-02)` pair operates at `433 MHz` (`₹1,098` total pair) for low-cost indoor/corridor R&D verification with **identical SPI packet framing (`12-byte` binary struct)** to the `865–868 MHz` (`IN865`) LoRaWAN modules deployed in Phase 3 & Phase 4.

---

## 2. System Architecture

The Go backend sits behind a **Transport Adapter interface (`PacketSource`)** so Phase 2 (`ESP32-RX -> USB Serial / Local MQTT Bridge`) upgrades cleanly to Phase 3 (`ChirpStack MQTT -> IN865 Gateway`) with zero changes to the alerting state machine:

```text
+----------------------------------+          RF LoRa (SF9, BW125, CR4/5)
|  TX Node (Battery Powered)       |     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~>
|  Sensors -> ESP32 #1 -> SX1278   |     12-byte compact binary uplink payload
+----------------------------------+                         |
                                                             v
                                        +--------------------------------------+
                                        |  RX Bridge (Lab Bench USB/Wi-Fi)     |
                                        |  SX1278 -> ESP32 #2                  |
                                        |  Publishes hex + RSSI/SNR to MQTT    |
                                        +------------------+-------------------+
                                                           | MQTT (uplink/lora/raw)
                                                           v
+------------------------------------------------------------------------------+
|                Docker Compose Stack on Dev Workstation                       |
|                                                                              |
|  [Eclipse Mosquitto] ---> [Go Base Ingestion Engine]                         |
|                               |--> Binary Codec + CRC16 Verify               |
|                               |--> Sliding-Window dh/dt & Delta Engine       |
|                               |--> Alert State Machine (Cooldowm / Debounce) |
|                               |--> Simulated Pump Flag Evaluator             |
|                               +------+------------------------+--------------+
|                                      | SQL (pgxpool)          | WebSocket
|                                      v                        v
|                          [TimescaleDB / Postgres]    [React + CesiumJS HUD]
|                          - telemetry_raw             - Single bench pin
|                          - delta_alerts              - Live depth sparkline
|                          - node_registry             - HUD Banner/Toast Alert
+------------------------------------------------------------------------------+
```

---

## 3. Data & Alerting Flow Diagram

```mermaid
sequenceDiagram
    participant TX as TX Node (ESP32 + SX1278)
    participant RX as RX Bridge (ESP32 + SX1278)
    participant MQ as Mosquitto MQTT
    participant GO as Go Base Engine
    participant DB as TimescaleDB
    participant UI as React/CesiumJS HUD

    TX->>TX: Sample Sensors & Pack 12-Byte Frame + CRC16
    TX-->>RX: LoRa RF Broadcast (Seq #42)
    RX->>MQ: Publish JSON envelope {raw_hex, rssi, snr} to lora/bench/rx
    MQ->>GO: Deliver Message
    GO->>GO: Unpack Binary & Verify CRC16 + Deduplicate Seq
    GO->>DB: INSERT INTO telemetry_raw
    GO->>GO: Compute dh_5m = h(t) - h(t-5m) & fill_pct = h / depth_max
    alt dh_5m >= +50 mm OR dh_15m >= +120 mm OR fill_pct >= 75%
        GO->>DB: Check Cooldown (5 min) & Persist Active Alert
        GO->>UI: Push WebSocket Event (ALERT_TRIGGERED / SIM_PUMP_ON)
        UI-->>UI: Flash Cesium Pin + HUD Toast/Banner Alert
    else Normal Telemetry
        GO->>UI: Push WebSocket Event (TELEMETRY_TICK)
    end
```

---

## 4. Functional Requirements (`FR`)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| **P2-FR-01** | **Compact Binary Encoding** | `ESP32 TX` encodes telemetry into exact `12 bytes` (`node_id`, `seq`, `h_us`, `h_pr`, `temp_x10`, `vbat_mv`, `flags`, `crc16`). |
| **P2-FR-02** | **Pluggable RX Bridge** | `ESP32 RX` receives LoRa packet, attaches `RSSI` & `SNR`, and forwards cleanly to Mosquitto MQTT (`lora/bench/rx`) over Wi-Fi (or serial fallback). |
| **P2-FR-03** | **Deduplication & QA** | Go engine drops corrupted `CRC16` frames and duplicate `(node_id, seq)` packets while tracking packet loss `%`. |
| **P2-FR-04** | **Rate-of-Rise (`dh/dt`) Alerting** | Go engine maintains an in-memory + TimescaleDB ring buffer computing `Δh_5m` (`+50 mm/5m`), `Δh_15m` (`+120 mm/15m`), and static fill thresholds (`40% AMBER`, `75% RED`). |
| **P2-FR-05** | **Debounce & Cooldown** | Requires `2` consecutive breach samples (`2-of-2`) before raising an alert and enforces `5-minute` re-alert cooldown unless severity escalates (`AMBER -> RED`). |
| **P2-FR-06** | **React/CesiumJS HUD Alerts** | WebSocket server (`ws://localhost:8080/ws/hud`) pushes telemetry & active alert banners directly to the React/CesiumJS HUD (no external messaging bots in Phase 2). |
| **P2-FR-07** | **Simulated Pump Status** | At `fill_pct >= 75%`, Go sets `sim_pump_active = true` (`< 25%` clears it), shown on both the HUD badge and `ESP32 RX` onboard LED. |

---

## 5. Non-Functional Requirements (`NFR`)

| ID | Category | Target Metric |
|---|---|---|
| **P2-NFR-01** | **End-to-End Ingest Latency** | `<= 2.0 seconds` from TX LoRa transmission to Go DB persistence & React HUD toast render. |
| **P2-NFR-02** | **RF Bench Range** | `>= 250 m` through walls/corridors on AMTRON campus at `SF9 / +17 dBm` with `< 5%` packet loss. |
| **P2-NFR-03** | **Go Engine Throughput** | Benchmarked to sustain `>= 500 msg/s` burst replay (25× higher than Phase 4 requirement) on single laptop core. |
| **P2-NFR-04** | **Zero Silent Data Loss** | Unparseable payloads route to a `dead_letter_packets` table with raw hex preserved for debugging. |
| **P2-NFR-05** | **Recovery & Persistence** | `TimescaleDB` retains rolling ring-buffer state across Go container restarts; reconnects to Mosquitto automatically (`exponential backoff`). |

---

## 6. Features & Phase-Gate Exit Criteria

### Core Phase 2 Features
- **Zero-Dependency Local Stack** (`docker compose up -d`) bundling Mosquitto, TimescaleDB, Go API/Ingestor, and React/CesiumJS HUD.
- **Pluggable Codec & Adapter (`internal/ingest/adapter.go`)** separating LoRa framing from rate-of-rise business rules.
- **Replay Mode** CLI flag (`go run ./cmd/replay --file phase1_trace.ndjson`) allowing offline testing of flood spikes without pouring water.
- **Single-Node React + CesiumJS HUD** zoomed onto AMTRON Tech City lab coordinates displaying node status pin, water-level percentage, `dh/dt` trendline, alert banner queue, and `SIM PUMP: ON/OFF` chip.

### Go / No-Go Exit Gate to Unlock Phase 3
- [ ] **250 m Corridor/Outdoor LoRa Test:** TX node transmits every `15 s` for `2 hours` at `250 m+` separation with `>= 95%` packet delivery ratio.
- [ ] **Delta Trigger Verified:** Pouring `20 L` quickly into the calibration drum triggers an `AMBER/RED` alert in React/CesiumJS HUD within `<= 2 seconds` of uplink.
- [ ] **Cooldown & Hysteresis Verified:** Oscillating water `±5 mm` around threshold produces `1` alert (no alert storm), and `sim_pump_active` stays latched until level drops `< 25%`.
- [ ] **24-Hour Continuous Burn-In:** Docker stack ingests simulated + live packets for `24 hours` with `0` OOMs, panics, or dropped WebSocket sessions.

---

## 7. Tech Stack

| Component | Technology | Notes |
|---|---|---|
| **TX / RX Firmware** | PlatformIO (`sandeepmistry/arduino-LoRa` + Wi-Fi `PubSubClient` on RX) | Compact `12-byte` struct; deep-sleep ready |
| **Message Broker** | **Eclipse Mosquitto 2.x** (`MQTT v3.1.1/v5`) | QoS 1 guaranteed delivery from RX Bridge to Go |
| **Ingestion & Alert Engine** | **Go 1.23+** (`eclipse/paho.mqtt.golang`, `jackc/pgx/v5`, `gorilla/websocket`) | Single static binary (`~18 MB` Docker image) |
| **Time-Series Database** | **PostgreSQL 16 + TimescaleDB 2.x** | Hypertable partitioned by `time` (`1 day` chunks) |
| **Web HUD** | **React 18 + TypeScript + Vite + CesiumJS** | Live WebSocket stream + HUD alert toast/drawer |
| **Containerization** | **Docker & Docker Compose** | Reproducible dev & lab deployment |

---

## 8. Data & Database Schema

### 8.1 Over-the-Air `12-Byte` Compact Binary Payload (`Big-Endian`)

| Byte Offset | Field | Type | Scale / Meaning |
|---:|---|---|---|
| `0..1` | `node_id` | `uint16` | `0x0001..0xFFFF` compact node identifier |
| `2..3` | `seq` | `uint16` | Rolling sequence number (`0..65535`) |
| `4..5` | `h_us_mm` | `uint16` | Ultrasonic water depth (`0..65535 mm`) |
| `6..7` | `h_pr_mm` | `uint16` | Hydrostatic pressure depth (`0..65535 mm`) |
| `8` | `temp_q` | `int8` | Water/air temperature `int8(round(T_c * 2))` (`0.5 °C` step) |
| `9` | `vbat_step` | `uint8` | Battery voltage `(vbat_mv - 2500) / 10` (`2.50 V – 5.05 V`) |
| `10` | `flags` | `uint8` | Fault/diagnostic bitmask (same as Phase 1 + RF TX fault) |
| `11` | `crc8` | `uint8` | `CRC-8/MAXIM` checksum over bytes `0..10` |

### 8.2 Go Engine Core Struct (`internal/model/telemetry.go`)

```go
type TelemetrySample struct {
    Time      time.Time `json:"time"`
    NodeID    uint16    `json:"node_id"`
    Seq       uint16    `json:"seq"`
    DepthUSmm int       `json:"h_us_mm"`
    DepthPRmm int       `json:"h_pr_mm"`
    DepthMM   int       `json:"h_fused_mm"`
    FillPct   float64   `json:"fill_pct"`
    TempC     float64   `json:"temp_c"`
    VBatMV    int       `json:"vbat_mv"`
    RSSI      int       `json:"rssi"`
    SNR       float64   `json:"snr"`
    Flags     uint8     `json:"flags"`
}
```

### 8.3 TimescaleDB SQL Schema (`migrations/001_phase2_init.sql`)

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;

CREATE TABLE nodes (
    node_id         INTEGER PRIMARY KEY,
    code            TEXT UNIQUE NOT NULL,        -- e.g. 'BENCH-01'
    drain_depth_mm  INTEGER NOT NULL DEFAULT 800,
    lat             DOUBLE PRECISION NOT NULL,
    lon             DOUBLE PRECISION NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE telemetry_raw (
    time        TIMESTAMPTZ NOT NULL,
    node_id     INTEGER NOT NULL REFERENCES nodes(node_id),
    seq         INTEGER NOT NULL,
    h_us_mm     INTEGER,
    h_pr_mm     INTEGER,
    h_fused_mm  INTEGER NOT NULL,
    fill_pct    REAL NOT NULL,
    temp_c      REAL,
    vbat_mv     INTEGER,
    rssi        SMALLINT,
    snr         REAL,
    flags       SMALLINT NOT NULL DEFAULT 0,
    PRIMARY KEY (time, node_id)
);
SELECT create_hypertable('telemetry_raw', 'time', chunk_time_interval => INTERVAL '1 day');

CREATE TABLE alerts (
    alert_id      BIGSERIAL PRIMARY KEY,
    triggered_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at   TIMESTAMPTZ,
    node_id       INTEGER NOT NULL REFERENCES nodes(node_id),
    severity      TEXT NOT NULL CHECK (severity IN ('INFO', 'AMBER', 'RED')),
    rule_code     TEXT NOT NULL,                 -- 'DELTA_5M', 'FILL_75', 'SENSOR_MISMATCH'
    delta_mm_5m   INTEGER,
    fill_pct      REAL,
    sim_pump_on   BOOLEAN NOT NULL DEFAULT FALSE,
    acknowledged  BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE INDEX idx_alerts_active ON alerts (node_id, triggered_at DESC) WHERE resolved_at IS NULL;
```

### 8.4 React/CesiumJS WebSocket Push Payload (`ws://.../ws/hud`)

```json
{
  "type": "ALERT_TRIGGERED",
  "node_code": "BENCH-01",
  "severity": "RED",
  "rule_code": "DELTA_5M",
  "h_fused_mm": 620,
  "fill_pct": 77.5,
  "delta_mm_5m": 85,
  "sim_pump_on": true,
  "timestamp": "2026-12-18T11:20:05Z"
}
```

---

## 9. Deployment Strategy

1. **Flash TX & RX Firmware:** Split Phase 1 ESP32 pair: `ESP32 #1 + SX1278` runs TX firmware (`15 s` bench interval, `5 s` fast mode during pour tests); `ESP32 #2 + SX1278` connects to lab Wi-Fi and publishes raw hex frames to `mosquitto:1883`.
2. **Spin Up Backend Stack:** Run `docker compose up -d mosquitto timescaledb go-engine react-hud`. Migrations execute automatically on first boot via `golang-migrate`.
3. **Register Calibration Drum Node:** Seed `BENCH-01` (`drain_depth_mm = 800`, AMTRON Lab lat/lon) into `nodes`.
4. **Execute Step & Rate-of-Rise Tests:** First test with `cmd/replay` against Phase 1 golden trace; once alerts fire identically in the React/CesiumJS HUD, run live battery-powered TX tests across rooms and outdoors across AMTRON parking lot.
5. **Preserve Phase 2 Bridge:** Keep the SX1278 RX code tagged under `v0.2-bench` so the same hardware continues serving as a permanent lab unit while Phase 3 upgrades field RF to `IN865`.

---
*Previous:* [Phase 1: Bare Sensors & ESP](./phase-01-bare-sensors-esp.md) | *Next:* [Phase 3: Single Actual Drain E2E Pilot](./phase-03-single-drain-e2e.md)
