---
layout: page
title: Quantum Key Distribution (BB84) & Single-Photon Characterization
description: Macroscopic BB84 protocol implementation, eavesdropper QBER detection, SPDC photon pairs, and Geiger-mode SPAD noise statistics.
importance: 4
category: lab reports
permalink: /projects/qkd-entangled-photons/
img: assets/img/QKD.jpg
---

**Type:** Guided Research Project · **Location:** IPCMS, Université de Strasbourg (April 2026)  
**Authors:** Corentin Berhault & Naël Alhamadah

<a href="/assets/pdf/qkd_entangled_photons_report.pdf" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener noreferrer" style="border: 1px solid var(--global-theme-color); color: var(--global-theme-color);">Download Full Report (PDF)</a>

---

### Overview

Quantum Key Distribution (QKD) shifts communication security from computational hardness to physical laws—specifically basis incompatibility and the no-cloning theorem. In this two-part project at IPCMS, we first demonstrated the logic of the **BB84 protocol** on a polarization-encoded optical bench, then moved to genuine single-photon hardware to see why physical photon statistics matter for real-world security.

### Part 1 — BB84 Protocol & Eavesdropper Detection

* **Optical testbed:** Built a 635 nm polarization-encoded channel (Thorlabs EDU-QCRY1) using rectilinear (+) and diagonal (×) mutually unbiased bases between Alice, Bob, and an optional intercept–resend eavesdropper (Eve).
* **Secure key exchange:** Transmitted 52-bit random sequences, sifted 23 matching-basis bits, corrected a systematic diagonal-basis inversion in the optical setup, and encrypted/decrypted a test message (`ORDI`) with 0% bit error.
* **Intercept–resend attack:** Inserting Eve forced random basis collapses and produced **10 errors out of 23 sifted bits (QBER = 43.4%)**—far above the ~11% unconditional security threshold—immediately exposing the intrusion.

### Part 2 — SPDC Single-Photon Source & SPAD Noise Floor

* **Why classical pulses aren't enough:** Attenuated laser pulses follow Poissonian photon-number statistics, leaving multi-photon pulses vulnerable to Photon-Number-Splitting (PNS) attacks.
* **SPDC circuit & detector statistics:** Worked on a χ⁽²⁾ nonlinear-crystal Spontaneous Parametric Down-Conversion (SPDC) circuit (700 nm pump generating telecom-band 1400 nm photon pairs, filtered from the residual pump) and characterized a Geiger-mode **SPAD** at −62 V over 500 s (2 μs bins). The dark-count histogram followed a Poisson distribution (**λ = 3.88 counts/bin**), directly illustrating how detector dark counts set the intrinsic baseline QBER of a real quantum link.
