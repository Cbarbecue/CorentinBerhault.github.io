---
layout: page
permalink: /cv/
title: cv
nav: true
nav_order: 3
description: Extended academic background, research experience, instrumentation projects, and technical skills.
---

A condensed one-page version is available as a PDF: **[Download CV (PDF)](/assets/pdf/cv.pdf)**.

**Jump to:** [Experience](#research-and-industry-experience) · [Posters](#posters-and-presentations) · [Education](#education) · [Exchanges & Hackathons](#international-exchanges-and-hackathons) · [Projects](#selected-laboratory-and-technical-projects) · [Honors](#honors-and-fellowships) · [Skills](#technical-skills) · [Engagement](#governance-inclusion-and-outreach)

---

### Profile

I am a double master's student in **Quantum Engineering and Physics** in Strasbourg (Télécom Physique Strasbourg & University of Strasbourg), specializing in **levitated optomechanics** and **quantum sensing**. My work spans the full experimental and modeling stack—from optical bench design, AOM/EOM modulation, and low-latency FPGA feedback control to single-photon counting, custom embedded hardware, and statistical physics simulations.

* **Email:** [corentin.berhault@etu.unistra.fr](mailto:corentin.berhault@etu.unistra.fr)
* **LinkedIn:** [linkedin.com/in/corentin-berhault](https://www.linkedin.com/in/corentin-berhault)
* **Location:** Strasbourg, France

---

### Research and Industry Experience

#### Graduate Researcher in Levitated Optomechanics
**ISIS (*Institut de Science et d'Ingénierie Supramoléculaires*), [LIMACS](https://nano.isis.unistra.fr/) Team (CESQ–ISIS)** · Strasbourg, France  
*September 2026 – Present*

Leading and managing an independent experimental research project in levitated optomechanics and non-equilibrium thermodynamics across the full experimental lifecycle—from optical bench engineering and FPGA firmware to automated data acquisition and physical modeling.

* **Non-Equilibrium Optomechanics & *Mutual Linearity*:** Investigating non-equilibrium dynamics, nonreciprocal coupling, and mutual linearity in optically trapped nanoparticles. Modeling overdamped Langevin dynamics, estimating optical trap stiffness, and testing thermodynamic relations and bounds against experimental trajectories.
* **Custom FPGA Firmware & Real-Time Feedback Control:** Designing and iterating low-latency firmware (`red_pitaya_top.sv`, V1–V5) for **Red Pitaya** boards at 125 MHz using **Vivado** and **SystemVerilog** to deliver deterministic 8 ns feedback pushes via an AXI-mapped register interface. Implemented a periodic 2<sup>N</sup>-cycle DC baseline calibration FSM with a post-run settling dead-time state, a 6-state directional hysteresis FSM to reject ADC noise chatter without exit lag, a 32-bit DDS phase accumulator with a 4096-point Block-RAM sine LUT for in-situ gain calibration, and a 3-level DAC state marker for oscilloscope synchronization—controlled remotely over SSH via custom **MATLAB** pipelines.
* **Optical Engineering, Detection & Laser Cooling:** Aligning and optimizing optical trapping and interferometric detection setups (heterodyne and homodyne position detection), including **AOM driving** and precision beam modulation. Implementing protocols for Anti-Stokes laser cooling and ratiometric thermometry of up-converting nanoparticles (UCNPs — YLF:Er,Yb).
* **Collaboration & Ownership:** Managing the project roadmap, experimental protocols, and hardware integration alongside PhD researchers, postdocs, and faculty to validate nonequilibrium thermodynamic models.

#### Quantum Engineering & Sensing Intern
**QT Sense** · Groningen, Netherlands  
*May 2026 – August 2026 · Supervised by Dr. Mohammad Reza Taheri, Hamid Ghasemi, and Dr. Liam Hanlon*

Fourteen-week R&D internship bridging live-cell thermal hardware engineering and nanoscale quantum sensing physics on the *Quantum Nuova* platform (NV-center <i>T</i><sub>1</sub> relaxometry for intracellular oxidative stress sensing).

* **Project 1 — Multi-Zone Well-Plate Micro-Incubator (Hardware & Control):**
  * **Thermal Modeling:** Ran 2D transient Conjugate Heat Transfer (CHT) simulations in **BaramFLOW (OpenFOAM)** to work around the strict bottom-up confocal optical clearance ("no heating zone") and characterize lateral thermal edge effects (0.2–0.6 °C).
  * **Mechanical Prototyping:** Designed the iterative 3D enclosure in **OnShape** (hidden wire routing, high-tolerance 96-well plate seating cavity, custom petri-dish adapter, and gas-permeable membrane integration) and produced functional 3D-printed prototypes.
  * **Custom Electronics & Firmware:** Designed, routed, and hand-soldered a custom analog PCB shield (with star-grounding, N-channel MOSFET heater drivers, flyback protection, four NTC 10K thermistor dividers, and an I²C Senseair NDIR CO₂ sensor + solenoid valve) mounted on an **STM32** microcontroller. Wrote **C (STM32 HAL)** firmware implementing Steinhart–Hart conversion, four isolated hardware-PWM thermal PID loops, and a 4000 ms software-PWM CO₂ loop.
  * **Real-Time Control Interface:** Built an interrupt-driven **Python (Tkinter & Matplotlib)** desktop dashboard over 115200-baud UART enabling on-the-fly PID tuning, live plotting, and emergency shutoff—achieving ±0.1 °C thermal stability across 20–50 °C.
* **Project 2 — All-Optical Nanoscale Thermometry for Bimodal Quantum Sensing:**
  * **Core-Shell Elastic Network Modeling (ENM):** Built a Python simulation pipeline (**NumPy, SciPy, PyVista**) generating 3D Convex Hull and Delaunay tetrahedral meshes of faceted 70 nm fluorescent nanodiamonds (FNDs) with a rigid sp³ core and softer sp²-contaminated surface shell. Solved the sparse 3N×3N Hessian eigenvalue problem (`eigsh`) across 1,500 simulated particles (mean effective Debye temperature <i>T</i><sub>D</sub> ≈ 1803.7 K) to quantify depth-dependent phonon softening.
  * **Statistical Viability & Dual-Channel Protocol:** Ran 10,000-particle Monte Carlo error-propagation simulations incorporating shot noise and cellular autofluorescence, establishing strict batch-variance bounds (ΔS/S < 6.5% for sub-500 mK error) and showing why surface sp² variability limits commercial scalability of uncalibrated Debye–Waller Factor (DWF) thermometry. Repurposed the architecture into a simultaneous dual-channel optical protocol (APD ODMR + spectrometer DWF and NV⁻/NV⁰ charge-state readout) to algorithmically isolate electric-field dipole artifacts from true intracellular thermal shifts.

#### R&D Intern
**UBERTONE** · Schiltigheim, France  
*June 2025 – July 2025*

* Contributed to the production, testing, and quality control of ultrasonic Doppler velocimetry instruments used for fluid flow measurement.

---

### Posters and Presentations

* **Simulation of mutual linearity in nonequilibrium Brownian dynamics** *(Scientific Poster, 2026)* — [Project page](/projects/mutual-linearity/) · [Poster PDF](/assets/pdf/mutual_linearity_poster.pdf) 
  Albert Mridul Grass, **Corentin Berhault**, Dima Borishkovsky, Pedro Harunari, Eloïse Devaux, Cyriaque Genet, Salambô Dago — *ISIS (UMR 7006, Université de Strasbourg) & CINaM (Aix-Marseille Université / CNRS)*.  
  *Simulated overdamped Langevin dynamics of an optically trapped silica nanoparticle under Red Pitaya threshold-triggered feedback kicks, verifying mutual linearity of stationary states and Laplace-transformed relaxation currents across perturbation strengths.*

---

### Education

#### MSc in Physics — Quantum Technologies European Program (QTEP)
**Université de Strasbourg · ITI QMat Interdisciplinary Graduate School** · Strasbourg, France  
*2026 – 2027*

* **Q-Master Excellence Fellowship:** Merit-based scholarship co-funded by ITI QMat, QuantEdu, and the European DigiQ (Digital Europe) initiatives.
* **Training:** Multidisciplinary research-oriented track bridging quantum physics, materials science, nanotechnology, and numerical modeling, with hands-on access to cleanrooms, microscopy, and specialized quantum optics laboratories.

#### MSc in Engineering (*Diplôme d'Ingénieur*) — Quantum Science & Technologies Track
**Télécom Physique Strasbourg** · Strasbourg, France  
*2024 – 2027*

* **Academic Standing:** Ranked **1st** in the Quantum Science & Technologies track (Spring semester 2026).
* **Physics Coursework:** Advanced Quantum Mechanics, Quantum Information & Sensing, Statistical Physics, Light–Matter Interaction, Analytical Physics.
* **Engineering Coursework:** Probability & Stochastic Processes, Signal Analysis, Thermodynamics, Control Theory, Electronics.

#### Preparatory Classes for *Grandes Écoles* (CPGE, MPSI–MP)
**Lycée Alain-Fournier** · Bourges, France  
*2022 – 2024*

* Intensive two-year undergraduate curriculum in advanced mathematics and physics preparing for France's national engineering entrance examinations (*concours*).

---

### International Exchanges and Hackathons

#### Quantum Defense — Adopt AI Hackathon
*2026 · Participation supported by ITI QMat*

* Modeled a concrete defense problem from scratch as part of a seven-person multidisciplinary team, working directly with domain experts to test practical formulations under tight time constraints.
* Built a custom mathematical benchmarking framework comparing a quantum computing approach against a classical baseline, executing photonic quantum simulations on the **Quandela Merlin** simulator via **OVHcloud**.

#### DigiQ Advanced Quantum Laboratory Exchange
**Universitat de Barcelona · Catalonia Quantum Academy** · Barcelona, Spain  
*October 21–23, 2026*

* Participated in a three-day intensive experimental exchange between the University of Strasbourg and the Universitat de Barcelona (within the European DigiQ framework), running hands-on setups for **Electromagnetically Induced Transparency (EIT)**, **Bell inequality tests**, and **atomic laser frequency locking**, alongside technical exchanges with the Barcelona Master in Quantum Science and Technology cohort.

---

### Selected Laboratory and Technical Projects

#### Time-Correlated Single-Photon Counting (TCSPC) Epifluorescence Microscope
[Project page](/projects/tcspc-microscope/) · [Report PDF](/assets/pdf/tcspc_fluorescence_report.pdf)
**IPCMS · QTEP M2 Advanced Laboratory Practice** · *November 2026*  
*With Eve Gilquin · Supervised by Jérémie Léonard and Ana Tender*

* Designed, aligned (CCD-assisted), and characterized a custom epifluorescence microscope coupled to a 515 nm frequency-doubled pulsed laser (40 MHz), an **ID Quantique ID100 SPAD**, and an **ID1000 Time Controller**.
* Diagnosed and eliminated a parasitic pre-pulse reflection (Δt ≈ 0.67 ns, corresponding to Δd ≈ 20 cm) via optical-path analysis, spatial filtering, and dichroic realignment. Measured a Gaussian Instrument Response Function of **FWHM = 66.8 ± 0.6 ps** and mapped the linear, pile-up-free excitation regime below saturation.
* Improved the Python weighted least-squares fitting pipeline with automated peak detection and residual diagnostics, confirming strictly mono-exponential decay of aqueous Rhodamine B (**τ = 2.029 ± 0.004 ns**, χ²<sub>ν</sub> = 1.0713).
* Performed three-angle polarized TCSPC (90°, magic angle 54.7°, 0°) with G-factor calibration to contrast rotational diffusion in water (**θ = 0.258 ns**) versus glycerol (**θ = 12.03 ns**), and verified dynamic collisional quenching by potassium iodide via the Stern–Volmer relation (**k<sub>q</sub> = (1.37 ± 0.03) × 10⁹ L·mol⁻¹·s⁻¹**, R² = 0.9974).

#### Laser Frequency Locking via Cesium-133 Saturated Absorption Spectroscopy
[Project page](/projects/cs-frequency-locking/) · [Report PDF](/assets/pdf/cs_laser_locking_report.pdf)
**Universitat de Barcelona · DigiQ EFFEQT Practical** · *October 2026*  
*With Naël Alhamadah · Supervised by Antonio Rubio-Abadal*

* Built and aligned a room-temperature 852 nm counter-propagating pump–probe saturated absorption setup on a vacuum Cs-133 vapor cell, tuning laser temperature and current modulation to resolve both Doppler-broadened fine transitions (F = 3, F = 4) and Doppler-free hyperfine peaks.
* Integrated an **Electro-Optic Modulator (Qubig EOM)** driven by a **Red Pitaya** running **Linien** open-source FPGA locking software through a +20 dBm RF amplifier, generating the derivative error signal and successfully locking the laser frequency onto an F = 4 hyperfine transition via PID control.

#### Quantum Key Distribution (BB84) & Single-Photon Source Characterization
[Project page](/projects/qkd-entangled-photons/) · [Report PDF](/assets/pdf/qkd_entangled_photons_report.pdf)
**IPCMS · Guided Research Project** · *April 2026*  
*With Naël Alhamadah*

* Physically implemented the BB84 protocol on a 635 nm polarization-encoded optical testbed (Thorlabs EDU-QCRY1), completing 52-bit key exchange, basis sifting (23 retained bits), secret-message encryption, and eavesdropper detection via an intercept–resend attack (**QBER = 43.4%**).
* Transitioned to genuine single-photon hardware using **Spontaneous Parametric Down-Conversion (SPDC)** in a χ⁽²⁾ nonlinear crystal and characterized Geiger-mode **SPAD** dark-count statistics (Poisson fit λ = 3.88 counts per 2 μs bin at −62 V), linking hardware noise floors to the ~11% QBER unconditional security threshold.

#### 3D Quantum Mechanics Educational Tool: Hydrogen Wavefunctions
**Personal / Academic Project** · *February 2026 – March 2026*

* Built an interactive Python 3D visualization tool for atomic orbitals and hydrogen wavefunctions that goes beyond static probability clouds by implementing **Bohmian mechanics (pilot-wave theory)** to compute and animate electron probability flows and trajectories.

#### 2D Flow Simulation around Simple Profiles
**Engineering Project** · *March 2025*

* Modeled 2D fluid dynamics and fluid–structure interactions around simple aerodynamic and civil-engineering profiles using numerical flow simulations.

---

### Honors and Fellowships

* **Q-Master Excellence Fellowship** *(June 2026 – Present)* — Co-funded by ITI QMat, QuantEdu, and the European DigiQ initiative, Université de Strasbourg.
* **1st Rank, Quantum Science & Technologies Track** *(Spring 2026)* — Télécom Physique Strasbourg.

---

### Technical Skills

* **Experimental Optics & Photonics:** Optical tweezers & levitated optomechanics, epifluorescence microscopy, interferometric detection (heterodyne & homodyne), saturated absorption spectroscopy, AOM & EOM modulation, laser frequency locking (Linien), TCSPC (ID Quantique ID100 SPAD, ID1000 Time Controller), SPDC sources, CCD beam profiling.
* **FPGA, Embedded Systems & Electronics:** SystemVerilog (`.sv`), Xilinx Vivado, Red Pitaya, STM32 (C / HAL), real-time PID & state-space feedback control, PCB schematic & routing (star-grounding, MOSFET power switching, sensor conditioning), micro-soldering, electrical testing.
* **Programming, Simulation & CAD:** Python *(proficient: NumPy, SciPy, PyVista, Matplotlib, Tkinter)*; MATLAB & Simulink, C, C++ *(advanced)*; Langevin dynamics, Elastic Network Models, Monte Carlo error propagation, Quandela Merlin (quantum simulation), COMSOL Multiphysics, BaramFLOW (OpenFOAM), LabVIEW, OnShape, AutoCAD.

---

### Governance, Inclusion, and Outreach

* **Student Union Secretary & Board Representative** *(Télécom Physique Strasbourg)* — Managed internal union operations, team coordination, and campus life logistics, and represented student perspectives on the institutional board.
* **Trained Representative against SGBV** — Trained peer representative on preventing and addressing sexual and gender-based violence.
* **STEM Diversity Mentor** — Mentored young women across two editions of *Robotech Girl's Day* to promote representation in engineering and robotics.

---

### Languages and Interests

* **Languages:** French *(native)*, English *(fluent)*, German *(intermediate)*.
* **Outside the Lab:** Cycling, multi-instrumentalist, photography.
