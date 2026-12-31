# Youngseo Koh

**Integrated Photonics & Optical I/O Researcher** · Ph.D. Candidate in Electrical Engineering, Yale University  
Advised by [Prof. Hong X. Tang](https://www.eng.yale.edu/tanglab/) · Qualifying exam passed & Prospectus approved Nov 2026 · En-route M.S. expected May 2027 · B.S. in Electrical Engineering, KAIST (*summa cum laude*, 2023)

[Portfolio](https://kys1007-coder.github.io/) · [CV (PDF)](https://kys1007-coder.github.io/Youngseo_Koh_CV.pdf) · [Google Scholar](https://scholar.google.com/citations?user=UWSBetIAAAAJ) · [LinkedIn](https://www.linkedin.com/in/youngseo-koh) · [ORCID](https://orcid.org/0000-0002-5673-421X) · [kys100705@gmail.com](mailto:kys100705@gmail.com)

---

### Research Focuses

I characterize coherent optical receivers, design RF-photonic interfaces, and develop reproducible optical-link models. My work spans measured low-LO receiver performance, pre-fabrication cryogenic co-packaging, and simulated PAM4/WDM link optimization:

- **Silicon Photonics & Optical I/O:** Energy-efficient integrated optical interconnects, C-band WDM link architectures, and fabrication-tolerant photonic integrated circuits (PICs).
- **1550 nm Coherent Optical Receivers:** Cryogenic low-LO heterodyne optical detection (34.5 dB measured shot-noise clearance at 100 MHz with 1.03 µW LO/detector) and automated PyVISA optical/RF testbed characterization.
- **DC–35+ GHz Flip-Chip RF-Photonic Co-Packaging:** Pre-fabrication multi-lane 50 Ω CPW RF-photonic transitions, broadband bias networks, RT5880/Si package co-design, and 300 K–4 K thermo-mechanical FEA.
- **PAM4 Equalization & WDM Modeling:** Reduced simulated PAM4 BER **7.8×** (`5.19×10⁻³ → 6.64×10⁻⁴`) at 24 dB SNR in a 2M-bit comparison of 9-tap MMSE-FFE vs. 9-tap FFE + 3-tap DFE (24-pytest Python suite). Separate studies cover closed-loop Mueller–Müller CDR, 8–16ch WDM link budgets, and zero-LO 50 GBd PAM4 IM/DD optical signal energy (`<20 aJ/gross-bit` receiver-input).
- **Thin-Film Lithium Niobate (TFLN) & Silicon PICs:** Broadband TFLN rapid adiabatic couplers, light-recycling silicon nanophotonic delay lines, and diamond micro-optics.

---

### Featured Repositories

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| [**`optical-io-wdm-link-modeling`**](https://github.com/kys1007-coder/optical-io-wdm-link-modeling) | Python · Physics & Link Modeling | Analytical and numerical suite covering 1550 nm low-LO coherent & zero-LO unipolar IM/DD 50 GBd PAM4 models, Gray-coded PAM4/PAM8 MMSE FFE/DFE, 8–16ch C-band WDM budgets, Mueller–Müller/Early–Late CDR, 50 Ω CPW synthesis, analytical ABCD bias-tee model, and SVD-checked passive DC–40 GHz 4-port crosstalk (MIT licensed, 24-test `pytest` suite). |
| [**`kys1007-coder.github.io`**](https://github.com/kys1007-coder/kys1007-coder.github.io) | Research Portfolio & CV | Academic homepage presenting research highlights, publications with BibTeX, cleanroom/simulation background, and downloadable CV. |

---

### Selected Publications & Conference

- **Koh, Y.** et al., *"A thermal route to coherent optical measurement,"* First-author manuscript under revision (2026).
- Moon, S., ..., **Koh, Y.**, et al., *"Broadband thin-film lithium niobate rapid adiabatic couplers enabling highly visible two-photon interference,"* **Photonics Research** 13, 1579–1590 (2025). [DOI: 10.1364/PRJ.550799](https://doi.org/10.1364/PRJ.550799)
- Park, S., **Koh, Y.-S.**, et al., *"Fresnel-type solid immersion lens for efficient light collection from quantum defects in diamond,"* **Optics Express** 31, 20586–20594 (2023). [DOI: 10.1364/OE.487913](https://doi.org/10.1364/OE.487913)
- **Koh, Y.-S.**, Xiong, X. & Sohn, Y.-I., *"Robust, ultralow-loss, and broadband light-recycling for a nanophotonic delay line,"* **Optics Letters** 47, 2330–2333 (2022). [DOI: 10.1364/OL.457213](https://doi.org/10.1364/OL.457213)
- Moon, S., Lee, J., **Koh, Y.**, Jang, H.-S., Jung, H. & Kwon, H., *"Rapid Adiabatic Couplers Based on Lithium Niobate-on-Insulator Platform,"* **CLEO-PR**, Paper P3_017 (2024). [Optica Digest: P3_017](https://opg.optica.org/abstract.cfm?uri=CLEOPR-2024-P3_017)

---

### Technical Stack

| Category | Tools & Methods |
| :--- | :--- |
| **EM, Circuit & FEA** | Lumerical FDTD/MODE/EME, COMSOL, MIT Meep FDTD, RCWA, ngspice / LTspice, CalculiX / Gmsh FEA |
| **Test & Computing** | VNA, Spectrum Analyzer, High-Speed Oscilloscope, SCPI / PyVISA, Fiber-to-Chip Alignment, MATLAB, Linux / Slurm HPC |
| **CAD, Layout & Code** | gdsfactory, KLayout, gdstk (GDSII/DRC), KiCad 8 (PCB/Gerber), CadQuery (3D STEP), Python (NumPy/SciPy/Matplotlib), Git / pytest |
| **Cleanroom Fabrication** | E-Beam Lithography, ALD, ICP-RIE, PVD / PECVD, Optoelectronic Packaging |
| **Languages** | Korean (Native), English (Fluent), Japanese (Conversational) |

---

### Honors, Service & Teaching

- **Honors & Awards:** KAIST Presidential Fellowship · *Summa Cum Laude* (GPA 4.12 / 4.30, B.S. Electrical Engineering, KAIST) · Woonhae Scholarship
- **Academic Service & Community:** Optica Certified Reviewer (Dec 2026; Completed Optica Reviewer Certification Course) · Member, Yale Optica Student Chapter
- **Teaching & Leadership:** Incoming Teaching Fellow (`TF10`, `ECE 4011 / ECE 5111: Photonics and Optoelectronics for AI Hardware`, Yale ECE, Spring 2027) · Teaching Fellow (`ECE 2031: Circuits and Systems Design`, Yale ECE, Jan–May 2026) · Strategy Consultant (`Yale Graduate Student Consulting Club`, Apr–Jun 2026)
