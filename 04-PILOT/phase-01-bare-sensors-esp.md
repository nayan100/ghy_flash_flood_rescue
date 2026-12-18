[Home](../Readme.md) > [04-PILOT](./README.md) > **Phase 1: Bare Sensors & ESP32 Bench Verification**

# Phase 1 — Bare Sensors & ESP32 Serial Console Verification

> **Objective:** Prove sensor physics, ADC scaling, temperature compensation, median outlier filtering, and bucket-level calibration on a bare bench rig (`Sensors + ESP32 -> USB Serial Console`) **before** writing backend services or buying enclosures/gateways.  
> **Scope Boundary:** No RF/LoRa, no Go backend, no database, no React/CesiumJS HUD, and no 3D Holographic Table in this phase.

---

## 1. Itemized Bill of Materials (BOM) — Robu.in & Robocraze.com Verified

All prices below reflect verified Indian retail listings (incl. GST) on **Robu.in** and **Robocraze.com**. All Phase 1 items reuse 100% into Phase 2 and stay permanently on the lab calibration bench.

| Item # | Component | Specification & Vendor Benchmark | Qty | Unit Cost (₹) | Net-New Cost (₹) | Reuse Path |
|---|---|---|---:|---:|---:|---|
| P1-01 | **ESP32-WROOM-32 DevKit v1** | 38-pin CP2102 (1 active + 1 spare) — *Robocraze ₹412–₹455 / Robu ₹459* | 2 | 420 | 840 | Reused as TX & RX MCUs in Phase 2 |
| P1-02 | **Waterproof Ultrasonic Sensor** | `JSN-SR04T` (`25 cm – 4.5 m`, IP66 probe) — *Robu.in ₹105 (Robocraze ₹249)* | 1 | 105 | 105 | Reused in Phase 2 LoRa TX rig |
| P1-03 | **Hydrostatic Air-Column Pressure Sensor** | `HX710B` (`0–40 kPa` / `0–4 m H₂O`) + `2 m` silicone dip-tube — *Robu.in ₹149–₹179 + hose ₹31* | 1 | 200 | 200 | Replaces ₹6,249 submersible probe for lean bench/drain sensing |
| P1-04 | **Waterproof Temp Probe** | `DS18B20` Stainless (`1 m`, ±0.5 °C) + `4.7 kΩ` — *Robu.in ₹61–₹99* | 1 | 75 | 75 | Reused for speed-of-sound comp |
| P1-05 | **Bench Prototyping Kit** | `840-pt` breadboard (*₹75*) + jumper wire kit (*₹140*) — *Robocraze* | 1 | 215 | 215 | Permanent lab bench tool |
| P1-06 | **Calibration Test Fixture** | Micro-USB data cable + local `60–100 L` plastic drum + steel ruler | 1 | 450 | 450 | Permanent calibration drum |
| | **Phase 1 Net-New Total** | | | | **₹1,885** | *Carried forward from prior: ₹0* |

> **Optional Industrial Probe Note:** For deep/turbulent sewage testing later, **DFRobot Gravity GL-136 (`0–5 m`, `4–20 mA` SS316)** is available on Robocraze (`₹6,249`) + **ADS1115 16-bit ADC** (`₹125` on Robu.in). Using `HX710B` + an air-bell dip tube keeps all electronics dry and cuts Phase 1–4 pressure sensing cost by **>95%**.

---

## 2. System Architecture

Phase 1 isolates **physical sensing accuracy** from communications or UI bugs using a three-stage embedded pipeline inside the ESP32:

```text
+-------------------------------------------------------------------+
|                 100 L Bench Calibration Tank                      |
|                                                                   |
|  [JSN-SR04T Probe]  --> Downward air-gap distance D_air (mm)     |
|  [HX710B Pressure]  --> Air-column dip-tube pressure P_raw (24-bit)|
|  [DS18B20 Probe  ]  --> Water/air temperature T_c (deg C)        |
+---------+--------------------+---------------------+--------------+
          | Trigger/Echo       | 2-wire SCK/OUT      | 1-Wire (4.7k pull-up)
          v                    v                     v
      GPIO 5/18         GPIO 21/22 (HX710B ADC)   GPIO 4
+-------------------------------------------------------------------+
|                     ESP32-WROOM-32 Firmware                       |
|  1. Oversample burst (N=7 ultrasonic, N=10 ADC, N=1 temp)         |
|  2. Speed-of-sound temp comp: c = 331.3 + 0.606 * T_c (m/s)       |
|  3. Median-of-7 rejection + dead-zone clamp (<250 mm blind zone)  |
|  4. Depth conversion: h_us = H_mount - D_air ; h_pr = m*V + c     |
|  5. Cross-check diff |h_us - h_pr| & emit flag bits               |
+---------------------------------+---------------------------------+
                                  | UART0 (115200 bps, USB-C/Micro-USB)
                                  v
+-------------------------------------------------------------------+
|           Host Workstation (PlatformIO / Arduino Serial)          |
|  - Live NDJSON line stream @ 2 Hz (bench) -> 0.2 Hz (soak test)   |
|  - CSV logger script capturing actual ruler depth vs h_us / h_pr  |
+-------------------------------------------------------------------+
```

### Hardware Pin Mapping (`ESP32-WROOM-32`)

| Signal | ESP32 GPIO | Interface | Electrical Notes |
|---|---|---|---|
| `US_TRIG / ECHO` | `GPIO 5 / 18` | Digital + `1kΩ/2kΩ` divider | Steps 5 V `ECHO` safely down to `3.33 V` |
| `PR_SCK / PR_OUT` | `GPIO 21 / 22` | `HX710B` 24-bit clocked | Reads `0–40 kPa` dip-tube column cleanly |
| `TEMP_ONEWIRE` | `GPIO 4` | `1-Wire` | External `4.7 kΩ` resistor to `3.3 V` |
| `UART0_TX/RX` | `GPIO 1 / GPIO 3` | USB-UART (`115200 baud`) | Streams NDJSON calibration frames |

*(If substituting the optional `4–20 mA` industrial `GL-136` probe, connect `150 Ω` shunt to `ADS1115` I2C on `GPIO 21 / 22` at `0x48`.)*

---

## 3. Data & Execution Flow Diagram

```mermaid
flowchart TD
    A[Power On ESP32 @ 115200 baud] --> B[Init HX710B 24-bit, 1-Wire DS18B20, GPIO5/18]
    B --> C[Load Mount Height H_mount & Pressure Calib m,c from NVS Flash]
    C --> D[Read DS18B20 Temp T_c]
    D --> E[Take 7 Ultrasonic Echo Samples @ 60ms spacing]
    E --> F{Valid Echo >0 & <4500mm?}
    F -- No --> G[Set FLAG_US_TIMEOUT & Fall Back to Pressure]
    F -- Yes --> H[Temp-Compensate Distance & Take Median D_air_mm]
    H --> I[Compute h_us_mm = H_mount_mm - D_air_mm]
    G --> J[Read 10 HX710B Samples -> Mean kPa -> h_pr_mm]
    I --> J
    J --> K{Cross-Check abs_diff <= 30mm?}
    K -- Yes --> L[Status = OK, Fused Depth = weighted average]
    K -- No --> M[Set FLAG_SENSOR_MISMATCH, Log Both Raw Channels]
    L --> N[Print 1-Line NDJSON Frame to USB Serial Console]
    M --> N
    N --> O[Wait Sampling Interval 500ms or 5000ms -> Loop]
```

---

## 4. Functional Requirements (`FR`)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| **P1-FR-01** | **Dual-Channel Acquisition** | Firmware reads both `JSN-SR04T` ultrasonic echo duration and `HX710B` air-column pressure + `DS18B20` temperature in one cycle. |
| **P1-FR-02** | **Temperature Compensation** | Ultrasonic distance adjusts dynamically using measured ambient temperature (`v = 331.3 + 0.606 * T_c`). |
| **P1-FR-03** | **Median Noise Filtering** | Each telemetry cycle discards single-sample ultrasonic spikes/dropouts using an odd-window median filter (`N = 7`). |
| **P1-FR-04** | **2-Point Bench Calibration** | Serial CLI accepts interactive commands (`SET_MOUNT <mm>`, `CAL_ZERO`, `CAL_SPAN <mm>`) saved in ESP32 NVS EEPROM. |
| **P1-FR-05** | **Deterministic Console Output** | Serial monitor outputs valid single-line JSON (`NDJSON`) every cycle with raw counts, converted millimeters, temperature, and diagnostic flags. |
| **P1-FR-06** | **Sensor Fault Detection** | Unplugged probe, `JSN-SR04T` timeout, `<4 mA` broken loop, or `>30 mm` divergence between ultrasonic and pressure sets explicit bitmask error flags. |

---

## 5. Non-Functional Requirements (`NFR`)

| ID | Category | Target Metric |
|---|---|---|
| **P1-NFR-01** | **Static Measurement Accuracy** | `±10 mm` (`±1 cm`) vs. physical steel ruler across `50 mm – 650 mm` water column after 2-point calibration. |
| **P1-NFR-02** | **Sampling Cadence** | Configurable `2 Hz` (`500 ms`) during step-response tests; `0.2 Hz` (`5 s`) during 4-hour drift/soak test. |
| **P1-NFR-03** | **Filter Outlier Rejection** | `100%` immunity to `≤2` injected hand-wave/ripple spikes per 7-sample burst (`0` false depth jumps in serial log). |
| **P1-NFR-04** | **Thermal Stability** | Drift `≤5 mm` across a `15 °C` (`20 °C -> 35 °C`) water/air swing with compensation enabled. |
| **P1-NFR-05** | **Continuous Burn-In Stability** | `>= 4 hours` continuous USB serial capture with `0` ESP32 brownouts, watchdog resets, or `I2C` bus lockups. |

---

## 6. Features & Phase-Gate Exit Criteria

### Core Phase 1 Features
- Live **NDJSON Serial Stream** readable directly in VS Code PlatformIO / Arduino Serial Monitor or piped into a Python/Go CSV logger.
- **Blind-Zone Guardrail** automatically flagging when water rises closer than `250 mm` to the ultrasonic horn and switching primary authority to the pressure probe.
- **Zero-dependency Bench CLI** (`HELP`, `STATUS`, `SET_MOUNT`, `CAL_ZERO`, `CAL_SPAN`) requiring no laptop server software.

### Go / No-Go Exit Gate to Unlock Phase 2
- [ ] **Accuracy Verified:** Recorded CSV across `0, 100, 200, 300, 400, 500 mm` ruler steps shows max error `<= 10 mm` on both sensors.
- [ ] **Step-Response Verified:** Rapidly pouring `10 L` into the drum triggers expected positive step curve with `<= 1` sample lag.
- [ ] **Fault Injection Passed:** Unplugging `DS18B20` / ultrasonic probe / pressure shunt emits clean `sensor_flags != 0` without crashing the MCU.
- [ ] **Soak Test Passed:** 4-hour continuous bench log completes with `0` reboots and `<= 5 mm` baseline drift.

---

## 7. Tech Stack

| Layer | Selection | Purpose |
|---|---|---|
| **MCU Hardware** | `ESP32-WROOM-32` (`240 MHz`, dual-core, 12-bit internal + external 16-bit I2C ADC) | Carries forward directly into Phase 2 LoRa TX node |
| **Firmware Framework** | Arduino / C++ on **PlatformIO Core** (`espressif32`) | Deterministic hardware driver libraries (`OneWire`, `DallasTemperature`, `Adafruit_ADS1X15`) |
| **Serial Protocol** | UART0 `115200 8N1` (`NDJSON` lines + ASCII CLI commands) | Instant human inspection + machine CSV capture |
| **Bench Logging Tool** | `pio device monitor` + lightweight Python/Go serial CSV recorder | Graphs `h_us_mm` vs `h_pr_mm` vs ruler ground truth |

---

## 8. Data & Console Schema

Every cycle prints one single-line **NDJSON** object to USB UART0:

```json
{
  "ts_ms": 184500,
  "node_id": "BENCH-01",
  "seq": 369,
  "temp_c": 27.4,
  "us_raw_mm": 512,
  "h_us_mm": 288,
  "adc_mv": 1068.4,
  "h_pr_mm": 285,
  "h_fused_mm": 287,
  "delta_diff_mm": 3,
  "flags": 0
}
```

### Bitmask `flags` Definition

| Bit | Mask | Constant | Meaning |
|---:|---|---|---|
| 0 | `0x01` | `FLAG_US_TIMEOUT` | Ultrasonic echo = `0` or out of range (`>4500 mm`) |
| 1 | `0x02` | `FLAG_US_BLINDZONE` | `us_raw_mm < 250 mm`; ultrasonic unreliable, trust pressure |
| 2 | `0x04` | `FLAG_PR_OPEN_LOOP` | Pressure shunt voltage `< 450 mV` (`< 3 mA`, broken wire) |
| 3 | `0x08` | `FLAG_TEMP_FAULT` | `DS18B20` disconnected (`-127 °C`), using `25.0 °C` fallback |
| 4 | `0x10` | `FLAG_SENSOR_MISMATCH` | `|h_us_mm - h_pr_mm| > 30 mm` (possible silt fouling or echo obstruction) |

---

## 9. Deployment Strategy (Bench Bring-Up SOP)

1. **Dry Wiring Check (Unpowered):** Mount `ESP32`, `ADS1115`, voltage divider (`1kΩ/2kΩ` on `US_ECHO`), and `4.7 kΩ` 1-Wire pull-up on the breadboard. Verify continuity and zero `5V -> 3.3V` shorts with a multimeter before plugging USB.
2. **Firmware Flash:** Build and flash via `pio run -t upload` (`115200 baud`).
3. **Sensor Mount Offset Calibration:** Suspend `JSN-SR04T` probe `800 mm` above the empty drum floor (`H_mount_mm`), type `SET_MOUNT 800` in serial monitor. Submerge the pressure transducer to rest `10 mm` above the drum base (`zero offset`) and type `CAL_ZERO`.
4. **6-Point Staircase Test:** Fill the drum in `100 mm` increments measured on the steel ruler (`0` -> `500 mm`). At `500 mm`, run `CAL_SPAN 500` if slope variance exceeds `±5 mm`. Log 5 minutes per step and drain back down to verify hysteresis `<= 5 mm`.
5. **Rapid Fill / Flash-Flood Emulation:** Pour `20 L` smoothly within `15 seconds` to simulate a sudden drain surge and archive the NDJSON capture as the baseline golden test trace for Phase 2 unit tests.

---
*Next:* [Phase 2: Base Go Ingestion Engine + ESP32/SX1278 LoRa + React/CesiumJS HUD](./phase-02-base-engine-lorawan.md) | [BOM Summary](./bom-and-cost-summary.md)
