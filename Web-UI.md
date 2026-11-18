# Mobile Operator Terminal (Web UI)

> **Status: Work in Progress**  
> The ARSE Mk.I Web UI (`web/index.html`) is actively evolving alongside the firmware. Controls, layout, and diagnostic cards are subject to change as additional features (such as authentication, audio soundboard, GPS-free movement routines, and ToF obstacle radar) are integrated within the RP2040's RAM budget.

## Overview
Served directly from the Pimoroni Yukon (`RP2040`) over Wi-Fi (`512 B` chunked HTTP streaming to keep heap usage minimal), the Web UI is a mobile-first, 4-tab dark-mode operator terminal with persistent top-bar telemetry (`Battery %`, `Heading`, `GNSS`, `Drive State`) and an always-accessible **E-STOP** button.

---

## 1. Drive Tab
Provides the primary safety and manual-control interface:
* **Motor Arming Interlock:** Cone always boots disarmed; requires explicit operator arming.
* **Anti-Theft Sentry Mode:** Arms low-power `5 Hz` IMU tamper watch with `High`, `Medium`, and `Low (Windy)` sensitivity presets.
* **Single-Motor Bench & Current:** Individual channel testing (`A (S1.1 FL)`, `B (S1.2 FR)`, `C (S2.1 Rear)`, or `All`) with live e-Fuse current (`A`), pack voltage, power (`W`), and `DRV8424` driver temperature.
* **3-Wheel Holonomic Drive Pad:** Virtual 2D omni-directional joystick + `Spin Left` / `Spin Right` buttons, `Indoor 35%` / `Normal 65%` / `Turbo 100%` speed caps, and live wheel output bars.
* **Conical LED Array (Slot 4):** Mode selector (`Off`, `Beacon`, `Strobe`, `Solid`, `Pulse`, `Police`, `Rainbow`) and brightness slider.

![Drive Tab](images/Screenshot%202026-11-18%20193409.png)

---

## 2. Mission Tab
Autonomous GNSS waypoint planning and transfer:
* **GNSS Satellite & Radar Guidance:** Switch between high-zoom client-side **Satellite View** (Esri World Imagery) and **Offline Radar** canvas, with `Tap Map to Plot`, `+ Drop Cone GPS`, and `Set Home`.
* **Field Mission Controls:** `Start`, `Pause`, `Stop`, `Home (RTH)`, guidance style (`Glide` vs. `Turn & Drive`), and `Loop` toggle.
* **AI Mission Transfer (`arse-mission/v1`):** Upload `.json` mission files, paste/edit JSON directly, or export current waypoints.

![Mission Tab](images/Screenshot%202026-11-18%20193459.png)

---

## 3. Battery Tab
Real-time 3S LiPo Coulomb-counting battery management:
* Displays live SoC `%`, remaining/discharged `mAh`, per-cell voltage, pack voltage, live current, power draw, `0 A` e-Fuse tare floor, and estimated runtime.
* Includes a **New Full Battery Inserted (100%)** flash-persisted reset button, configurable pack capacity (`mAh`), and manual partial-charge `%` override.

![Battery Tab](images/Screenshot%202026-11-18%20193559.png)

---

## 4. Sensors Tab
AHRS, GNSS, Yukon system health, and account controls:
* **9DoF AHRS Compass (`ICM-20948 + AK09916`):** Fused heading, raw magnetometer angle, pitch/roll tilt, and interactive **Start 360° Spin Calibration**.
* **GNSS & Yukon Diagnostics (`PA1010D`):** 3D lock satellite count, HDOP, coordinates, altitude, ground speed, Yukon board temperature, and live free MicroPython heap (`KB`).
* **Security & Account (WIP):** Lock/logout, credential updates, and scoped `beacon_only` token controls (currently disabled in `main.py` on `v0.1.0` pending RP2040 heap/blocking fixes; see GitHub Issue `#2`).

![Sensors Tab](images/Screenshot%202026-11-18%20193632.png)
