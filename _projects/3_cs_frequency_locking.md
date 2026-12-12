---
layout: page
title: Laser Frequency Locking on Cesium-133 Hyperfine Transitions
description: Saturated absorption spectroscopy and FPGA-based PID frequency stabilization at 852 nm during the DigiQ Barcelona exchange.
importance: 3
category: lab reports
permalink: /projects/cs-frequency-locking/
img: assets/img/laserlock.jpg
---

**Type:** DigiQ EFFEQT Advanced Laboratory Practical · **Location:** Universitat de Barcelona (October 2026)  
**Partners & Supervision:** Corentin Berhault & Naël Alhamadah · Supervised by Antonio Rubio-Abadal

<a href="/assets/pdf/cs_laser_locking_report.pdf" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener noreferrer" style="border: 1px solid var(--global-theme-color); color: var(--global-theme-color);">Download Full Report (PDF)</a>

---

### Overview

Atomic cooling, trapping, and precision metrology require lasers locked to an absolute atomic frequency reference rather than drifting with temperature or current. During the DigiQ laboratory exchange in Barcelona, we built a room-temperature saturated absorption spectroscopy bench to resolve the hyperfine structure of the **cesium-133 D₂ line (852 nm)** and actively lock a diode laser onto an atomic transition.

### What We Built & Measured

* **Finding the fine structure:** Swept the laser current with a triangle ramp and tuned the laser temperature (~43 °C via thermistor resistance control) through a vacuum Cs-133 vapor cell until the Doppler-broadened *F* = 3 and *F* = 4 absorption dips appeared on the photodiode trace.
* **Doppler-free hyperfine spectroscopy:** Opened a counter-propagating pump–probe beam path through the vapor cell. Because only atoms with near-zero axial velocity interact with both beams simultaneously, narrow hyperfine transmission peaks emerged directly inside the broad Doppler dips—matching theoretical transmittance profiles.
* **EOM modulation & FPGA PID locking:** Added a **Qubig Electro-Optic Modulator (EOM)** driven by a **Red Pitaya** FPGA running open-source **Linien** software through a +20 dBm RF amplifier (respecting the 1 W / 30 dBm EOM input limit). From the demodulated derivative error signal, we closed the PID loop and held the laser frequency locked onto an *F* = 4 hyperfine peak over multi-minute runs.
