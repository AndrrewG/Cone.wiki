# Hardware and Electronics

Canonical hardware truth is maintained in [`HARDWARE.md`](https://github.com/AndrrewG/Cone/blob/main/HARDWARE.md). Firmware must **never** initialise peripherals marked `[PLANNED]` until physically fitted and promoted to `[INSTALLED]`.

![Assembly Screenshot](images/assembly%20screenshot.png)

---

## 1. Host Controller & Core Buses (`[INSTALLED]`)
* **Controller:** **Pimoroni Yukon** (`PIMORONI_YUKON_W` wireless MicroPython firmware `v1.0.3`)
* **MCU:** Raspberry Pi **`RP2040`** (dual-core ARM Cortex-M0+, `264 KB` SRAM, `16 MB` QSPI flash)
* **Onboard I/O Expanders:** Dual `TCA9555` (`0x20`, `0x26`) providing `EXT_GPIO0`..`EXT_GPIO31`, `MAIN_EN` (`EXT_GPIO6`), switches/LEDs, and ADC mux (`SHARED_ADC = GPIO29`).
* **Primary I²C Bus (`I2C(0)` — Qw/ST & I²C Header):** `SDA = GPIO24`, `SCL = GPIO25`, `INT = GPIO28` (`400 kHz`). Hosts `ICM-20948` (`0x68`), `AK09916` (`0x0C`), `PA1010D` (`0x10`), and both Qw/ST sockets.
* **Expansion Header I²C Bus (`I2C(1)`):** `EX_I2C_SDA = GPIO26`, `EX_I2C_SCL = GPIO27` — completely separate hardware I²C bus (reserved for 2nd `VL53L5CX` ToF sensor).

---

## 2. Yukon 6-Slot Allocation

| Yukon Slot | Installed Module | Fast Pins (`FAST1..4`) | Slow Pins (`SLOW1..3`) | Role & Status |
| :--- | :--- | :--- | :--- | :--- |
| **Slot 1** | `DualMotorModule` #1 (`DRV8424P`) | `GPIO0..3` | `EXT_GPIO3..5` | `[INSTALLED]` — Wheel A (`M1`, `+60°`) & Wheel B (`M2`, `300°`) |
| **Slot 2** | `DualMotorModule` #2 (`DRV8424P`) | `GPIO4..7` | `EXT_GPIO0..2` | `[INSTALLED]` — Wheel C (`M1`, `180°`); `M2` spare |
| **Slot 3** | *Empty* | `GPIO8..11` | `EXT_GPIO8..10` | Unpopulated — reserved for future expansion / `UART1` |
| **Slot 4** | `LEDStripModule` (`WS2812` + `5 V` Buck) | `GPIO12..15` | `EXT_GPIO21..23` | `[INSTALLED]` — `60`-LED strip (`GPIO15` data, `GPIO13` `POWER_EN`, `GPIO12` `PGOOD`) |
| **Slot 5** | `RM2WirelessModule` (`CYW43439`) | `GPIO16..19` | `EXT_GPIO29..31` | `[INSTALLED]` — 2.4 GHz Wi-Fi (`STA` + `TrafficCone` `AP` failover) |
| **Slot 6** | `AudioAmpModule` (`TAS2780` `25 W`) | `GPIO20..23` | `EXT_GPIO26..28` | `[INSTALLED]` — `I2S(0)` + `3"` `4 Ω` `5 W` speaker *(disabled in `v0.1.0`)* |

---

## 3. 3-Wheel Holonomic Omni-Drive Configuration (`[INSTALLED]`)

![Bottom View Motor Definition](images/Bottom%20view%20Motor%20Definition.jpg)

* **Body Frame (`+X` Forward, `+Y` Left, `+Z` Up / `+CCW` Yaw):** Anchored at the geometric centre of the equilateral triangle base.
* **Motors & Drivers:** 3× **`JGA25-370DG`** (`12 V`, `427 RPM` no-load) driven by 2× `DRV8424P` Dual Motor Modules (`25 kHz` PWM, `MOTOR_CURRENT_LIMIT_AMPS = 1.0 A` $\rightarrow$ `0.786 A` step).
* **Wheel Geometry (`config.py`):**
  * `WHEEL_DIAMETER_MM = 58.0` (`WHEEL_RADIUS_M = 0.029`)
  * `ROBOT_BASE_RADIUS_M = 0.12088` (mid-plane of `108.378 mm` inner / `133.375 mm` outer wheel faces)
  * `MAX_LINEAR_SPEED_MPS = 1.297 m/s` theoretical unloaded rim speed
  * `WHEEL_ANGLES_DEG = (60.0, 300.0, 180.0)`:
    * **Wheel A (Slot 1, M1):** Front-Left (`60.0°`)
    * **Wheel B (Slot 1, M2):** Front-Right (`300.0°` / `-60.0°`)
    * **Wheel C (Slot 2, M1):** Rear vertex (`180.0°`)
  * `MOTOR_POLARITY = (1, 1, 1)` (`+1` drives wheel rim in `+CCW` yaw sense).
  * **Inverse Kinematics:** `v_i = -sin(alpha_i) * vx + cos(alpha_i) * vy + chassis_radius_m * omega`.

---

## 4. Sensors, Lighting, Audio & Power

### 9DoF IMU (`ICM-20948` + `AK09916`) & GNSS (`PA1010D`)
![IMU Location](images/IMU%20Location.jpg)
* **`ICM-20948` (`0x68`) + `AK09916` (`0x0C`) on `I2C(0)`:** Mounted flat with `IMU_MOUNT_YAW_DEG = 90.0°` (`x_body = -y_die`, `y_body = +x_die`, `z_body = +z_die`), offset `(0.000, -0.025) m`. Provides `50 Hz` gyro-Z integration, `10 Hz` tilt-compensated AHRS heading, and `400 ms` debounced `> 40°` tip-over cutoff.
* **`PA1010D` GNSS (`0x10`) on `I2C(0)`:** Polls NMEA over I²C (not UART) into exact `1e-7` degree integers (`0.01113 m` resolution) to avoid RP2040 32-bit float quantisation error.

### 60-LED Addressable Array (`Slot 4`)
* **Hardware:** The Pi Hut SKU `104554` (`60`-pixel `WS2812` RGB strip, `5 V` rail gated by `GPIO13`, data on `GPIO15`, `PGOOD` on `GPIO12`).
* **Modes (`20 Hz`):** `off`, `beacon`, `strobe`, `solid`, `pulse`, `police`, `rainbow` (`NUM_LEDS = 60`, default brightness `0.40`).

### Power & Coulomb-Counting BMS
* **Battery:** 3S `2200 mAh` LiPo via `XT30` (`12.60 V` full, `11.10 V` nominal, `10.50 V` low warning, `9.90 V` critical cutoff with `1000 ms` debounce).
* **e-Fuse (`MAIN_EN = EXT_GPIO6`):** `0A` floor (`~0.349 A`) tared at boot before enabling `MAIN_EN`; `10 Hz` Coulomb integration persisted to `battery_state.json`.

---

## 5. `[PLANNED]` Expansion Hardware
* **Dual Pololu `VL53L5CX` 8×8 ToF Array (`IDEA-002`):**
  * Single unit already bench-verified on `I2C(0)` (`0x29`) using Yukon's built-in `breakout_vl53l5cx` C++ module + `vl53l5cx_firmware.bin` (`86,016 B` on flash, `4,400 B` permanent RAM when initialised at the top of `main.py`).
  * Planned split: ToF #1 on Qw/ST `I2C(0)` (`0x29`), ToF #2 on Expansion `I2C(1)` (`GPIO26/27`, `0x29`).
* **Dedicated `ESP32-C3` / `ESP32-S3` Mesh Co-Processor (`IDEA-006`):** `921600 baud` COBS + CRC-16 UART (`Slot 3` `GPIO8/9`) for multi-cone ESP-NOW swarming.
