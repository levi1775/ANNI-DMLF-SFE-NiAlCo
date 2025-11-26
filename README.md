# Stacking Fault Energy Modelling in Ni–Al–Co Alloys using ANNI & DMLF Models

This repository contains the complete workflow, scripts, and analysis used to model **stacking fault energies (SFE)** in the **Ni–Al–Co ternary alloy system**, using a combination of:

- **Axial Nearest Neighbour Ising (ANNI) model**
- **Diffuse Multilayer Fault (DMLF) model**
- **Molecular Dynamics simulations (LAMMPS)**
- **Ternary and binary composition mapping (Python)**

The project was completed as part of the **MM309 Materials Modelling Laboratory** course.

---

## 🚀 Project Overview

This work investigates how alloying with **Ni, Al, and Co** affects:

- Lattice parameters  
- Intrinsic Stacking Fault Energy (ISF)  
- Extrinsic Stacking Fault Energy (ESF)  
- Twin Fault Energy (TF)  

across binary and ternary compositions and at temperatures: **150 K, 300 K, 500 K**.

Two independent models — **ANNI and DMLF** — were implemented and compared using structural energies obtained via molecular dynamics.

---

## 🧪 Methods & Models

### 🔹 1. ANNI Model
Analytical derivation of stacking fault energies based on spin interactions in:

- FCC (ABCABC)
- HCP (ABAB)
- DHCP (ABAC)

Formulas implemented include:

- **ISF:**  \( E_{ISF} = \frac{3E_{FCC} - 2E_{HCP}}{5A} \)
- **ESF:**  \( E_{ESF} = \frac{5E_{FCC} + 2E_{HCP}}{7A} \)
- **Twin:** \( E_{Twin} = \frac{2E_{FCC} + E_{HCP}}{3A} \)

---

### 🔹 2. DMLF Model
Approximates the environment around planar faults using diffusely mixed layers.

Implemented formulas include:

- **ISF:**  \( 4\rho_{111}(E_{DHCP} - E_{FCC}) \)
- **ESF:**  \( \rho_{111}(2E_{DHCP} + E_{HCP} - 3E_{FCC}) \)
- **Twin:** \( 2\rho_{111}(E_{DHCP} - E_{FCC}) \)

---

### 🔹 3. Molecular Dynamics
- **Software:** LAMMPS  
- **Potential:** `FeNiCrCoAl-heaweight.setfl` (HEA EAM potential)  
- **Supercells:** FCC / HCP / DHCP (3×3×3)  
- **Conditions:** 0 atm, 150–500 K, NPT for equilibration → NVT for data collection  

LAMMPS outputs were used to compute:
- \( E_{FCC} \), \( E_{HCP} \), \( E_{DHCP} \)
- Energies for stacking-faulted configurations  

---

## 📊 Analysis & Visualizations

Python scripts (NumPy, Matplotlib, mpltern) were used to generate:

- **Binary composition plots**
- **Ternary lattice parameter maps**
- **Ternary SFE maps (ANNI vs. DMLF)**
- **Temperature-dependent trends**

A key observation was a **sign reversal** between ANNI (negative SFE) and DMLF (positive SFE), highlighting the limitations of spin-based models in multicomponent alloys.


---

## 📁 Repository Structure

