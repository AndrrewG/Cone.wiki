# Roadmap

## Completed Baseline (`v0.1.0`)
* Hardware bring-up across all 5 populated Yukon slots (`DualMotor` ×2, `LEDStrip`, `RM2Wireless`, `AudioAmp`) and `I2C(0)` sensors (`ICM-20948`, `AK09916`, `PA1010D`).
* Coulomb-counting 3S LiPo BMS (`battery_state.json`), Wi-Fi STA + `TrafficCone` AP failover, and mobile Web UI (`web/index.html`) with Tactical GNSS Radar and Leaflet/Esri satellite map.
* Closed-loop GNSS waypoint navigation (`arse-mission/v1`), Anti-Theft IMU Sentry Mode, and `50 Hz` GPS-free `PatternRunner` (`compass_box` & `circle` routines).
* Bench-verified single `VL53L5CX` 8×8 ToF ranging (`breakout_vl53l5cx` + `vl53l5cx_firmware.bin`).

---

## Active Backlog (MicroPython `main` Branch)
Tracked in [`TASKS.md`](https://github.com/AndrrewG/Cone/blob/main/TASKS.md) and [GitHub Issues](https://github.com/AndrrewG/Cone/issues):

1. **Stabilise RP2040 Heap & Re-Enable Disabled Subsystems (Issues `#1`–`#4`):**
   * Profile and trim boot RAM so `ConeAudio` (`TAS2780` + `ISSUE-001` pop fix) and `AuthManager` can run reliably alongside `TelemetryServer` without exhausting the `~180 KB` MicroPython GC heap.
2. **Priority 2 (`IDEA-005` — Issue `#5`):** Remaining GPS-free routines (`polygon`, `sentry`, `pirouette`, `figure8`, `spiral`, `chaos`, `timid`) + `web/routines.js`.
3. **Priority 3 (`IDEA-003` — Issue `#6`):** Conish Acoustic Language Engine (`arse-lang/v1` `VoiceEngine`, `/conish_lexicon.json`, `web/lexicon.js`).
4. **Priority 4 (`IDEA-002` — Issue `#7`):** Dual `VL53L5CX` (`I2C(0)` + `I2C(1)`) 16-bin VFH collision avoidance & `80×80` occupancy mapping.
5. **Priority 5 (`IDEA-001` — Issue `#8`):** Off-board AI mission dispatch (`> 25`-waypoint sliding-window `MissionQueue`, offline macros, browser Gemini planner).
6. **Priority 6 (`IDEA-004` — Issue `#9`):** Locked-phone Follow-Me (`FollowController`, `BreadcrumbLogger`, `/ws/follow`).
7. **Priority 7 (`IDEA-006` — Issue `#10`):** Multi-cone ESP-NOW mesh swarming (`arse-swarm/v1`) via dedicated `ESP32-C3`/`S3` UART bridge.

---

## Future Architecture: Porting Away from MicroPython (Separate Branch)
* **Motivation:**
  * On the `RP2040` (`264 KB` total SRAM), the MicroPython VM + `CYW43` Wi-Fi + `lwIP` + `.mpy` bytecode leaves a tight GC heap (`~18 KB` in `v0.1.0`, dropping to `~7–8 KB` with Audio + Auth enabled).
  * MicroPython runs single-core (`Core 0`) cooperative `uasyncio` with periodic `gc.collect()` pauses, and `breakout_vl53l5cx` requires `~86 KB` contiguous heap at boot.
* **Plan:**
  * Keep `main` on MicroPython to finish rapid hardware/enclosure bring-up and field testing.
  * Create a **separate branch** (e.g. `rust-embassy` or `cpp-pico-sdk`) to evaluate porting the firmware to **Rust (`embassy-rp` / `rp2040-hal`)** or **C++ (`pico-sdk`)**:
    * Eliminates MicroPython VM/GC heap overhead (`> 100 KB` SRAM reclaimed) and GC pause jitter.
    * Enables deterministic `50 Hz` kinematics + `15 Hz` dual-ToF + `44.1 kHz` I²S audio + Wi-Fi HTTP/WebSocket across both Cortex-M0+ cores (`Core 0` + `Core 1`).
