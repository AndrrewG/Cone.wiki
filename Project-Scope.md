# Project Scope

## Overview
The **ARSE Mk.I** is an autonomous, phone-controlled traffic cone built as a custom 3D-printed robotic platform around the **Pimoroni Yukon (`RP2040`)**. It combines a 3-wheel equilateral holonomic omni-drive base with inertial/compass/GNSS navigation, a 60-pixel addressable warning light array, Class-D audio synthesis, and a mobile-friendly HTTP operator terminal.

## Core Capabilities & Scope
1. **Holonomic Mobility & Safety Interlocks:**
   * 3-wheel omni-drive kinematics (`60°`, `300°`, `180°`) with explicit arming gate (always boots disarmed), `650 ms` deadman watchdog, trapezoidal slew limiting, and `> 40°` tip-over/pickup cutoff.
   * Indoor (`35%`), Normal (`65%`), and Turbo (`100%`) speed caps.
2. **Navigation & Movement:**
   * **Outdoor GNSS Waypoint Navigation (`PA1010D`):** Closed-loop waypoint follower supporting `"glide"` (heading-locked) and `"turn"` styles, loop mode, Return-to-Home (`RTH`), and `arse-mission/v1` JSON mission uploads.
   * **GPS-Free Movement Routines (`IDEA-005`):** `50 Hz` IMU dead-reckoning routines with virtual circular leash containment and centripetal tip-over clamping (`compass_box` and `circle` implemented; `polygon`, `sentry`, `pirouette`, `figure8`, `spiral`, `chaos`, `timid` queued).
3. **Situational Awareness & Deterrence:**
   * **60-LED Addressable Strip:** Non-blocking `20 Hz` warning effects (`off`, `beacon`, `strobe`, `solid`, `pulse`, `police`, `rainbow`) with automatic `5 V` rail gating.
   * **Anti-Theft IMU Sentry Mode:** Low-power `5 Hz` tamper watch with `MAIN_EN` power isolation and automatic police strobe deterrence.
   * **Time-of-Flight Obstacle Avoidance (`IDEA-002` — Upcoming):** Dual `VL53L5CX` 8×8 ToF sensors for 16-bin VFH avoidance and `80×80` occupancy mapping.
4. **Operator Interface & Protocols:**
   * **Mobile Web Terminal (`web/index.html`):** Virtual 2D holonomic joystick, live telemetry, Tactical GNSS Radar, Leaflet/Esri satellite map, and battery Coulomb-counting SoC.
   * **Core Protocol Specs:** `arse-mission/v1` (waypoints), `arse-lang/v1` (Conish acoustic lexicon), and `arse-swarm/v1` (future multi-cone mesh).

## Mechanical Design
* **Onshape CAD Folder:** [https://cad.onshape.com/documents?nodeId=b67385730f3b2b4d360ea5e0&resourceType=folder](https://cad.onshape.com/documents?nodeId=b67385730f3b2b4d360ea5e0&resourceType=folder)

## Current Milestone (`v0.1.0`)
The `v0.1.0` driving baseline has **3-wheel omni-drive, 60-LEDs, 9DoF IMU, GNSS, Sentry Mode, and Live Satellite Map** verified on hardware (`~18.0 KB` free MicroPython heap). Authentication and Audio are temporarily disabled in `main.py` while RP2040 SRAM constraints are resolved (see GitHub Issues `#1`–`#3` and [[Roadmap]]).
