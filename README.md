# Bandpass-type-Frequency-Selective-Surface-for-RADAR-Application-
Contains details about the project along with the original HFSS file for reference


# 📡 Bandpass Frequency Selective Surface (BPFSS) for RADAR and IoT Applications

This repository contains the **design, simulation, and documentation** for a **Bandpass Frequency Selective Surface (BPFSS)** optimized for **RADAR-based** and **indoor IoT** applications.  
The structure achieves **high selectivity** in the **6.75 GHz – 8.5 GHz** range, with **minimal insertion loss (~0 dB) in the 7.4–7.6 GHz band**.

---

## 🎯 Overview

Frequency Selective Surfaces (FSS) are periodic EM structures that control the propagation of specific frequency bands.  
This BPFSS design employs a **concentric polygonal split-ring resonator (SRR)** combined with **six circular patch resonators**, providing:

- **Wide operational bandwidth** (~1.75 GHz)
- **Sharp passband** centered at 7.5 GHz
- **Angular stability** up to 35°
- **Polarization insensitivity** for both TE and TM modes

**Simulation Tool:** ANSYS HFSS v2024 R2  
**Substrate:** Rogers RO5880 (εr = 2.2, thickness = 0.508 mm)  
**Metallization:** Copper, 0.017 mm thick  
**Unit Cell Size:** 10.8 mm × 10.8 mm × 0.508 mm

---

## 📊 Key Performance

| Parameter                  | Value |
|----------------------------|-------|
| Frequency Range (BW)       | 6.75 GHz – 8.5 GHz |
| 0 dB Passband               | 7.4 GHz – 7.6 GHz |
| Transmission Loss @ 7.5 GHz| ~0 dB |
| Stopband Rejection         | >50 dB |
| Angular Stability           | Up to 35° |
| Polarization Stability      | TE & TM |

---

## 🛠 Design & Simulation

### Structure Highlights
- **Core Geometry:** 24-sided concentric polygonal split-ring
- **Enhancement Elements:** Six equidistant circular resonators for improved selectivity
- **Topology:** Single-layer patch type
- **Boundary Setup:** Master–Slave periodic boundaries, Floquet ports
- **Analysis Type:** FEM-based full-wave electromagnetic simulation

### Simulation Files
- HFSS model: [`hfss/bpfss_design.aedt`](hfss/bpfss_design.aedt)
- Parametric sweep results for tuning radius, split gap, and resonator spacing

---

## 📐 Applications

- **RADAR systems** – filtering and RCS shaping
- **Indoor IoT** – interference mitigation in crowded RF environments
- **6G Reflectors & Smart Surfaces**
- **Substrate-Integrated Waveguide (SIW) Filters**
- **EMI Shielding** in data centers & communication towers

---

## 📂 Repository Contents

- `docs/` → Research paper, simulation plots, design notes
- `hfss/` → ANSYS HFSS project and parametric sweep data
- `fabrication/` → Gerber files, manufacturing drawings, assembly photos
- `measurement/` → Raw VNA data and simulated–measured comparisons

---

## 📌 Usage Instructions

1. **Open in HFSS**
   - Load `bpfss_design.aedt`
   - Apply master/slave periodic boundaries
   - Assign Floquet ports for infinite array simulation

2. **Fabrication**
   - Use `fabrication/gerber` files for PCB manufacturing
   - Ensure Rogers RO5880 substrate with εr = 2.2, thickness = 0.508 mm

3. **Measurement**
   - Calibrate VNA (SOLT method)
   - Measure S11/S21 under both TE & TM polarization
   - Compare with provided simulation plots

---

## 🚀 Future Work

- Multi-band design for simultaneous C/X-band operation
- Integration with reconfigurable metasurfaces
- Advanced angular stability (>45°)
- Miniaturized FSS for portable radar systems

---

## 📜 License
This project is licensed under the **Apache License 2.0** – see [`LICENSE`](LICENSE) for details.

---

## 👥 Authors
- **Anindya Ghosh**
- ANSYS HFSS for simulation support

