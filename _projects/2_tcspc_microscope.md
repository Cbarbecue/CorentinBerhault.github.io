---
layout: page
title: TCSPC Epifluorescence Microscope & Time-Resolved Fluorescence
description: Building and characterizing a picosecond single-photon counting microscope to probe molecular lifetimes, viscosity, and collisional quenching.
importance: 2
category: lab reports
permalink: /projects/tcspc-microscope/
img: assets/img/tcspc_setup.jpg
---

**Type:** QTEP M2 Advanced Laboratory Practice · **Location:** IPCMS, Université de Strasbourg (November 2026)  
**Partners & Supervision:** Corentin Berhault & Eve Gilquin · Supervised by Jérémie Léonard and Ana Tender

<a href="/assets/pdf/tcspc_fluorescence_report.pdf" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener noreferrer" style="border: 1px solid var(--global-theme-color); color: var(--global-theme-color);">Download Full Report (PDF)</a>

---

### Overview

Time-correlated single-photon counting (TCSPC) resolves excited-state fluorescence decays with picosecond timing precision, turning a single fluorophore species into a nanoscale probe of local viscosity and molecular collisions. Over four days at IPCMS, we assembled, aligned, and characterized a benchtop epifluorescence TCSPC microscope from individual optical and timing components.

### Experimental Setup & Characterization

* **Optical & timing chain:** Frequency-doubled pulsed excitation laser (*λ*<sub>exc</sub> ≈ 515 nm, 40 MHz), dichroic beam splitter, twin 10× (NA = 0.25) microscope objectives, CCD alignment camera, **ID Quantique ID100 SPAD**, and **ID1000 Time Controller**.
* **Stray-reflection debugging:** Initial histograms showed a parasitic pre-pulse arriving Δ*t* ≈ 0.67 ns early. Converting the timing delay into optical path length (Δ*d* = *c*Δ*t* ≈ 20 cm) traced the artifact to direct excitation leakage between the dichroic mirror and the SPAD—which we removed via spatial filtering and dichroic realignment.
* **Temporal resolution & linear regime:** Measured a Gaussian Instrument Response Function of **FWHM = 66.8 ± 0.6 ps** and mapped the count-rate saturation curve (plateauing at ~2.05 × 10⁵ photons/s) so all decays were acquired safely in the linear, pile-up-free regime (~20,000 photons/s).

### Main Measurements (Rhodamine B)

* **Lifetime & model validation:** Upgraded the Python weighted least-squares analysis script with automated peak detection and weighted residual panels, confirming strictly mono-exponential decay in water: **τ = 2.029 ± 0.004 ns** (χ²<sub>ν</sub> = 1.0713, *R*² = 0.9929).
* **Polarized anisotropy & viscosity:** Acquired three-angle polarized decays (90°, magic angle 54.7°, and 0°) with experimental *G*-factor calibration (*G* = 1.18 in water, *G* = 1.89 in glycerol). Magic-angle detection cleanly removed rotational artifacts, while time-resolved anisotropy *r*(*t*) contrasted fast tumbling in water (**θ = 0.258 ns**, τ<sub>MA</sub> = 1.687 ns) against viscous hindrance in glycerol (**θ = 12.03 ns**, τ<sub>MA</sub> = 3.292 ns).
* **Dynamic collisional quenching (KI):** Progressive addition of potassium iodide followed the linear Stern–Volmer law (*R*² = 0.9974), yielding **k<sub>q</sub> = (1.37 ± 0.03) × 10⁹ L·mol⁻¹·s⁻¹** and **K<sub>SV</sub> = 2.73 ± 0.10 L/mol** (~20% of the Smoluchowski diffusion limit).
