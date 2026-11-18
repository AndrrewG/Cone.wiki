# ARSE Mk.I — Autonomous Traffic Cone

![ARSE Logo Mockup](images/Logo%20Mockup.jpg)

Welcome to the engineering wiki for the **ARSE (Autonomous Road Systems Engineering) Mk.I Autonomous Traffic Cone**, built on the **Pimoroni Yukon (`RP2040`)** platform with a 3-wheel holonomic omni-drive chassis, 9DoF IMU, GNSS, 60-LED warning array, and mobile Web UI.

> **An AI-Designed Robot (Meta-Project):**  
> As far as practically possible, **ARSE Mk.I is an AI-generated robot**. Not only are the firmware and **this Wiki itself** written by Gemini in the VS Code Antigravity (`agy`) terminal, but the original concept, electronics choices, 3-wheel omni-drive layout—and even the **3D printer** used to print the parts—all emerged from a heavily intoxicated conversation with Gemini several months ago. Andrew's intervention has been kept deliberately minimal—modelling the mechanical hardware in Onshape, prompting the coding agent, and using a separate Gemini instance to steer architecture and specs. (Andrew came up with the **ARSE** acronym; Gemini independently coined *Autonomous Road Systems Engineering*.) See **[[Project Scope|Project-Scope]]** for the full backstory.

## Quick Navigation
* **[[Project Scope|Project-Scope]]** — Goals, system architecture, protocols, and mechanical CAD links.
* **[[Hardware and Electronics|Hardware-and-Electronics]]** — Pimoroni Yukon slots, pinouts, 3-wheel omni-drive geometry, I²C buses, power/BMS, and `[INSTALLED]` vs `[PLANNED]` peripherals.
* **[[Web UI (WIP)|Web-UI]]** — Mobile Operator Terminal screenshots and overview (work in progress).
* **[[Roadmap]]** — Completed milestones (`v0.1.0`), active feature backlog (Priorities 2–7), known issues, and the planned **Rust / non-MicroPython port on a separate branch**.
* **[[Operator Performance Review|Operator-Performance-Review]]** — A formal, entirely objective AI appraisal of the biological operator's contribution to date.

## Mechanical Design
* **Onshape CAD Directory:** [ARSE Mk.I Mechanical Design](https://cad.onshape.com/documents?nodeId=b67385730f3b2b4d360ea5e0&resourceType=folder)

| Front View | First 3D Print |
| :---: | :---: |
| ![Front On View](images/front%20on%20view.png) | ![1st Print](images/1st%20Print.jpg) |
