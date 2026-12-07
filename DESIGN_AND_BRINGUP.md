# AOT-F411 FC v1.0 — Design Reference, Manufacturing & Bring-Up Guide

**Designer:** Gourab Dutta  
**Build Club ID:** `BCL-AOT-0081`  
**Firmware Target:** INAV 9.0.1 — `STM32F411CE`  
**Form Factor:** 36 × 36 mm (30.5 × 30.5 mm M3 mounting pattern, 4-layer FR-4, 1.6 mm)

---

## 1. KiCad Project Files & Deliverables

- **Root Schematic (ERC: 0 error violations):** [`aot-f411-fc.kicad_sch`](aot-f411-fc.kicad_sch)
  - Hierarchical Sheets: [`mcu_usb.kicad_sch`](mcu_usb.kicad_sch), [`power.kicad_sch`](power.kicad_sch), [`sensors_osd.kicad_sch`](sensors_osd.kicad_sch), [`io_connectors.kicad_sch`](io_connectors.kicad_sch)
- **4-Layer PCB Layout:** [`aot-f411-fc.kicad_pcb`](aot-f411-fc.kicad_pcb)
- **Project & Design Rules:** [`aot-f411-fc.kicad_pro`](aot-f411-fc.kicad_pro)
- **Manufacturing Package (`fab/`):**
  - **Gerber + Excellon Drill + Drill Map:** [`fab/gerbers/`](fab/gerbers/) (all 4 copper, 2 mask, 2 paste, 2 silkscreen, Edge.Cuts, PTH/NPTH `.drl` verified complete)
  - **BOM (JLCPCB MPN + LCSC Part #):** [`fab/aot-f411-fc-bom.csv`](fab/aot-f411-fc-bom.csv) (47 unique lines / 94 assembled SMD components)
  - **Pick-and-Place (CPL, mm, top+bottom):** [`fab/aot-f411-fc-cpl.csv`](fab/aot-f411-fc-cpl.csv)
  - **3D STEP Model:** [`fab/aot-f411-fc.step`](fab/aot-f411-fc.step) *(note: `J1`, `U1`, `U5` 3D step sub-models were skipped by `kicad-cli` in sandbox as those `.step` paths weren't present under `${KICAD10_3DMODEL_DIR}`)*
- **Verification Reports (`analysis/` & `drc_report.json`):**
  - Schematic & PCB JSON analysis: [`analysis/schematic.json`](analysis/schematic.json), [`analysis/pcb.json`](analysis/pcb.json), [`analysis/cross.json`](analysis/cross.json), [`analysis/emc.json`](analysis/emc.json), [`analysis/gerbers.json`](analysis/gerbers.json)
  - DRC Report: [`drc_report.json`](drc_report.json)

---

## 2. Stackup, Layout & Design Rules Summary

- **Stackup (4-Layer FR-4, 1.6 mm, 1 oz):**
  - `F.Cu` (Top): Core ICs (`U1`, `U5`, `U6`, `U7`, `U3`, `U2`, `J1`, `Y1`, `Y2`), decoupling, edge solder pads (`J2`, `J8–J11`), `↑ FRONT` + designer/club silkscreen branding.
  - `In1.Cu` (Inner 1): Solid GND plane.
  - `In2.Cu` (Inner 2): Internal signal & power routing layer.
  - `B.Cu` (Bottom): JST-SH 1.0 mm connectors (`J3–J7`), `5V` buck inductor/diode/caps (`L1`, `D2`, `C13`), `3.3V` LDO (`U4`), Schottky OR-ing (`D3`), `MMBT3904` SBUS inverter (`Q1`, `JP2`), `2N7002` buzzer driver (`Q2`, `D4`), `JP1` external 5V jumper, SWD test pads (`TP1–TP5`), and full silkscreen branding (`Gourab Dutta`, `BCL-AOT-0081`, `AOT-F411 FC v1.0`).
- **Configured Constraints (`aot-f411-fc.kicad_pro`):**
  - Min clearance: `0.10 mm` | Min track width: `0.12 mm` | Signal trace width: `0.12 mm` (`0.20 mm` power / `0.12 mm` narrow escape segments flagged `TW-001` to widen in KiCad before final fab) | Vias: `0.50 mm` pad / `0.30 mm` drill.
- **Verified DRC / Analyzer Status (Important Pre-Fab Notes):**
  - **0** `shorting_items`, **0** `courtyards_overlap`, **0** `hole_clearance`, **0** `starved_thermal`, **0** `GND` unconnected pads (`GND unconn = 0` in router).
  - **5 remaining DRC errors** & **47 unconnected rat's-nest items** (`25` unrouted nets out of `89` total nets from the automated grid router — e.g. `SPI2_MISO`, `M2`, `M5`, `M6`, `S2`, `UART1_TX/RX`, `UART2_TX/RX`, `SS1_TX/RX`, `CURR_ADC`, `SWCLK`, `LED0_PC13`, plus `4` minor `0.0825–0.0966 mm` clearances on `USB_CC1`/`+5V`/`U7.6` and `1` `0.01 mm` `JP2` courtyard overlap with `J1` NPTH):
    > **Action required in KiCad PCB Editor before sending Gerbers to fab:** Open `aot-f411-fc.kicad_pcb` in KiCad, finish/nudge the remaining rat's-nest traces (`B` to refill zones), widen the `VBAT` & `+5V_BUCK` segments flagged by `TW-001`, resolve the 5 DRC errors, and re-export `fab/gerbers/`.

---

## 3. INAV 9.0.1 STM32F411CE Pinout Verification

| Subsystem | Function | STM32F411 Pin | Notes |
|---|---|---|---|
| **Clock** | 25 MHz HSE | `PH0` / `PH1` | `15 pF` (`C1`, `C2`) NP0 load caps |
| **USB** | USB FS + ESD | `PA11` (`DM`), `PA12` (`DP`) | `USBLC6-2SC6` + dual `5.1 kΩ` `CC1`/`CC2` (`R3`, `R4`) |
| **Status LED** | INAV `LED0` | `PC13` (Active-Low) | Blue SMD LED (`LED1`) + `1 kΩ` (`R5`) |
| **SPI2 Bus** | Shared Sensor/OSD | `PB13` SCK / `PB14` MISO / `PB15` MOSI | High-speed sensor & OSD bus |
| **IMU** | MPU-9250 / MPU6500 | `PB12` (`IMU_CS`) | Local `100 nF` decoupling |
| **Barometer** | BMP280 | `PC15` (`BARO_CS`) | Local `100 nF` decoupling |
| **Analog OSD** | AT7456E | `PC14` (`OSD_CS`) | 27 MHz crystal (`Y2`), `BLM21` AVDD filter, `VIN`/`VOUT` AC caps |
| **I2C1** | Compass / Aux | `PB8` SCL / `PB9` SDA | `4.7 kΩ` pull-ups (`R14`, `R15`) + `J5` JST-SH 4P |
| **UART1 (GPS)** | Telemetry / GPS | `PA15` TX1 / `PB3` RX1 | `J4` JST-SH 4P (`5V`, `GND`, `TX1`, `RX1`) |
| **UART2 (RX)** | CRSF/ELRS/SBUS | `PA2` TX2 / `PA3` RX2 | `Q1` (`MMBT3904`) inverter + `JP2` solder jumper + `J6` |
| **SoftSerial1** | VTX SmartAudio | `PA0` TX / `PA1` RX | Edge pads on `J10` (`SS1_TX`, `SS1_RX`) |
| **Motors** | DShot / PWM | `PB4` (`M1`), `PB5` (`M2`), `PB0` (`M3`), `PB1` (`M4`), `PB6` (`M5`), `PB7` (`M6`) | `J3` 4-in-1 ESC 8P JST-SH + `J8` edge pads |
| **Servos** | PWM Outputs | `PA8` (`S1`), `PA9` (`S2`), `PA10` (`S3`) | Edge pads on `J9` |
| **ADCs** | Analog Telemetry | `PA4` (`VBAT`), `PA5` (`CURR`), `PA6` (`RSSI`), `PA7` (`AIRSPD`) | RC filters + `100k/10k` VBAT divider (`26V` max) |
| **Beeper / LED** | Peripherals | `PB2` (`BEEPER`), `PB10` (`WS2811_DATA`) | `Q2` (`2N7002`) low-side switch; `330 Ω` series (`R26`) |

---

## 4. Bring-Up & INAV Flashing Checklist

### Step 1: Visual & Continuity Inspection (Unpowered)
1. Inspect `STM32F411CEU6` (`U1`), `MPU-9250` (`U5`), `BMP280` (`U6`), `AT7456E` (`U7`), and `USB-C` (`J1`) under magnification for solder bridges or tombstones.
2. Using a multimeter in resistance/continuity mode, verify **no short circuits** (`> 100 Ω`) between:
   - `VBAT+` (`J2`) and `GND`
   - `+5V` (`J4/J6` pin 1) and `GND`
   - `3V3` (`TP3`) and `GND`

### Step 2: USB-Only Power & Rail Check (No Battery)
1. Plug a USB-C cable into `J1` (**through a current-limited USB hub or smoke-stopper first**).
2. Confirm **`RED_5V` (`LED3`)** and **`GREEN_3V3` (`LED2`)** illuminate cleanly.
3. Probe test pads:
   - `TP3` (`3V3`) = `3.27 V – 3.33 V`
   - `+5V` pad = `~4.6 V – 4.8 V` (after `SS34` USB Schottky OR-ing diode `D3`)
   - `VBAT+` (`J2`) = `0 V` (verify zero backfeed from USB onto battery pads).

### Step 3: Enter DFU Mode & Flash `inav_9.0.1_STM32F411CE.hex`
1. Unplug USB-C.
2. **Hold down `BOOT0` (`SW1`)**, plug USB-C into your PC, and hold `BOOT0` for 1–2 seconds before releasing.
3. Verify the STM32 enumerates as **`STM32 BOOTLOADER`** (use **ImpulseRC Driver Fixer** on Windows if WinUSB driver is not bound).
4. Open **INAV Configurator** → **Firmware Flasher**:
   - Click **Load Firmware [Local]** and select **`inav_9.0.1_STM32F411CE.hex`**.
   - Click **Flash Firmware** and wait for `Programming: SUCCESSFUL`.
5. Disconnect/reconnect USB normally (without holding `BOOT0`) and connect in INAV Configurator:
   - Confirm **`BLUE_PC13` (`LED1`)** heartbeat blinks.
   - Verify **Gyro/Accel**, **Barometer (`BMP280`)**, and **OSD** sensors initialize in the top bar.

### Step 4: VBAT Buck & ESC Smoke-Stopper Test (2S–6S LiPo)
1. **Remove all propellers.**
2. Connect a **2S–6S LiPo** (`7V–26V`) through a **current-limited smoke stopper** to `VBAT+` / `GND-` (`J2`).
3. Confirm `+5V` rail rises cleanly to `4.95 V – 5.05 V` (`TPS54302DDCR`) with `USB_VBUS` isolated (`D3` prevents backfeed into PC).
4. In INAV **Configuration / Power & Battery**, verify `VBAT` ADC calibration (`100 kΩ / 10 kΩ` = 11:1 divider, scale `1100` in INAV CLI if needed).
5. Test receiver (`UART2`, bridge `JP2` pad 2–3 for CRSF/ELRS non-inverted or 1–2 for SBUS inverted), GPS (`UART1`), and motor outputs (`M1–M4`) in INAV Outputs tab.
