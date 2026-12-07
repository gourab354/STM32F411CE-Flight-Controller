# STM32-F411 FC — Custom 4-Layer Flight Controller PCB (INAV 9.0.1)

A custom, production-ready 4-layer Flight Controller PCB designed from scratch around the **STM32F411CEU6** microcontroller, fully compatible with **INAV 9.0.1** (`STM32F411CE`).

## 3D Renders

### Front (Top)
![Front View](images/render_front.png)

### Back (Bottom)
![Back View](images/render_back.png)

### Isometric
![Isometric View](images/render_iso.png)

## Key Features
- **Core MCU & USB-C DFU:** `STM32F411CEU6` (UFQFPN-48, 100 MHz) with 25 MHz HSE crystal, `USBLC6-2SC6` ESD-protected USB Type-C port, dedicated `BOOT0` & `NRST` tactile buttons, and exposed `SWD` debug pads.
- **2S–6S LiPo Power Architecture:** `SMBJ28A` TVS surge protection, `100 µF / 35V` bulk low-ESR filtering, onboard `5V` buck regulator, low-noise `3.3V` LDO, and Schottky power OR-ing for USB/battery backfeed isolation.
- **Full Sensor & OSD Suite (SPI2):** Onboard `MPU6500` IMU (`PB12`), `BMP280` barometer (`PC15`), and `MAX7456` analog OSD (`PC14`) with `27 MHz` crystal & `LC`-filtered analog supply.
- **Complete Drone Connectivity:** Dedicated outward-facing JST-SH 1.0 mm connectors + solder pads for 4-in-1 ESC (`M1–M4`, `VBAT`, `CURR`), GPS (`UART1`), Receiver (`UART2` with onboard NPN `SBUS` inverter), `I2C1`, `SoftSerial1`, `M5–M6`, `S1–S3`, `WS2811` LED, and active Beeper.
- **4-Layer Stackup & Manufacturing Ready:** Standard `36 × 36 mm` (`30.5 × 30.5 mm` M3 mounting) 4-layer FR-4 (`Signal / GND / Power / Signal`) with complete Gerbers, NC Drill, BOM, CPL, and 3D STEP files in `fab/`.
