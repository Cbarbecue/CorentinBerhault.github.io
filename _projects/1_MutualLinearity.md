---
layout: page
title: Mutual Linearity in Nonequilibrium Brownian Dynamics
description: Scientific poster & ongoing optical-trapping experiment testing mutually linear perturbation responses with Red Pitaya FPGA feedback.
importance: 1
category: research
permalink: /projects/mutual-linearity/
img: assets/img/projects/MLSimu.png
---

**Type:** Scientific Poster & Ongoing Research · **Group:** [LIMACS (CESQ–ISIS, Université de Strasbourg)](https://nano.isis.unistra.fr/) & CINaM (Aix-Marseille Université / CNRS)  
**Authors:** Albert Mridul Grass, **Corentin Berhault**, Dima Borishkovsky, Pedro Harunari, Eloïse Devaux, Cyriaque Genet, Salambô Dago

<a href="/assets/pdf/mutual_linearity_poster.pdf" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener noreferrer" style="border: 1px solid var(--global-theme-color); color: var(--global-theme-color);">Open Poster (PDF)</a>

---

### What Is Happening Here?

Far from thermal equilibrium, there is no simple closed-form theory predicting how thermodynamic currents respond to an external perturbation of strength *λ*. Recent theoretical work predicts **mutual linearity**: even when two observables depend nonlinearly on the perturbation strength *λ*, they can still remain strictly linear with respect to one another.

Our goal in the LIMACS group is to test this prediction experimentally on an optically trapped silica nanoparticle in a harmonic potential, driven out of equilibrium by deterministic feedback kicks.

### Simulation Results (Poster)

* **System modeled:** Overdamped Langevin dynamics of a silica nanoparticle (*D* = 180 nm²/ms) in a harmonic optical trap, receiving a feedback kick whenever its measured position crosses a set threshold.
* **Stationary-state sanity check:** Plotting the stationary probability density at two distinct positions (*x*₁ = −20 nm vs. *x*₂ = +20 nm) across kick strengths confirms a clean linear relationship, even though each position probability varies nonlinearly with *λ*.
* **Dynamical relaxation:** Splitting trajectories into post-kick relaxation segments and taking the Laplace transform of the position probability shows that mutual linearity holds across fixed imaginary frequencies of the relaxation current.

### Experimental Implementation & Custom FPGA Feedback

Work in progress...
