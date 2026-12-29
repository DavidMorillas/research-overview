# Research Overview — David Morillas Armendáriz

This repository provides a structured overview of my research at the intersection
of **computational neuroscience, complex systems, and numerical modeling**.
It consolidates references, code, reproducible experiments, and ongoing
investigations across several domains:

- Neural and cortico-hippocampal models of learning and predictive cognition  
- Fractal and multi-scale structures in spatial and symbolic data  
- Computational exploration of prime number distributions and generative models  
- Large-scale data visualization, graph structures, and pattern extraction  
- Archaeological LiDAR prospection, benchmark evaluation, and browser-based terrain analysis

The objective is not to assert final theoretical conclusions, but to **develop,
test, and refine reproducible methods** for exploring structure in
high-dimensional systems—biological, mathematical, or informational.

---

## Research Lines

### 1. Neural Dynamics & Cognitive Models *(primary ongoing research)*
Models focused on memory encoding, predictive coding, attractor dynamics,
sequence learning, and hippocampal–cortical interaction.

**Keywords:** predictive coding, episodic memory, CA3/EC loop dynamics,
self-organizing representations, neural simulation.

**Status:** Private (in preparation for publication).

---

### 2. Fractal and Multi-Scale Spatial Structures
Study of fractal geometry and scale-adaptive representation systems,
originating from work conducted at the **Cartography Service (SCUAM), UAM**.

Includes:
- Spatial multi-resolution modeling  
- Structure extraction across scales  
- Symbolic–spatial representation frameworks  

---

## 3. Computational Exploration of Prime Number Sequences

**Goal:** Investigate structural and statistical patterns in prime distribution
via analytical approximations, fractal transforms, and computational validation.

### • Morillas–Fourier Method (MFM)
A computational framework combining fractal functional transforms with
frequency-domain analysis to generate candidate prime distributions.

Zenodo: https://doi.org/10.5281/zenodo.14961057  
Repository: https://github.com/DavidMorillas/Morillas-Fourier-Method-MFM  

Code included for full reproducibility.

### • Hybrid Fractal + ML Prediction Framework
Combines analytical approximation with machine learning residual correction
and adaptive weighting.

Zenodo: https://doi.org/10.5281/zenodo.14963071  
Repository: https://github.com/DavidMorillas/prime_prediction  

Code included for full reproducibility.

**Note:** These are **computational and exploratory works**, not formal proofs
of conjectures in number theory.

---

## 4. Archaeological LiDAR Prospection & Research Software

### How Evaluation Choices Alter Apparent Recovery in Archaeological LiDAR Prospection

Morillas Armendáriz, D. (2026). *How Evaluation Choices Alter Apparent
Recovery in Archaeological LiDAR Prospection*. Preprints.org, version 1.
[Preprint record](https://www.preprints.org/manuscript/202612.2677).

**Editorial status:** Preprint article, posted 24 December 2026. Version 1
has not been peer reviewed. Submission ID `preprints-252278`.
DOI [10.20944/preprints202612.2677.v1](https://doi.org/10.20944/preprints202612.2677.v1).

The study examines how candidate geometry, raster grid spacing, matching
rules, and agreement across terrain surfaces affect measured catalogue
recovery and review workload in archaeological LiDAR case studies in Spain.

**Public replication materials:** The version 1.0.0 archive contains
aggregate results, figure sources, and a synthetic matching check. Run
`python verificar-emparejamiento.py` for the synthetic check and
`python figuras/generar.py` with Matplotlib and Pillow to regenerate the two
figures from the aggregate CSVs. Empirical reruns require approved access
to restricted coordinates, georeferenced predictions, and terrain crops.
[GitHub repository](https://github.com/Morillas7/lidar-evaluation-replication) ·
[Zenodo v1.0.0 (DOI 10.5281/zenodo.25530444)](https://zenodo.org/records/25530444).

### GeoAutoTrainer-WASM: Local Browser Training and Inference for Archaeological LiDAR

Morillas Armendáriz, D. (2026). *GeoAutoTrainer-WASM: Local Browser
Training and Inference for Archaeological LiDAR*. Preprints.org, version 1.
[Preprint record](https://www.preprints.org/manuscript/202612.2632).

**Editorial status:** Preprint technical note, posted 24 December 2026.
Version 1 has not been peer reviewed. Submission ID `preprints-252359`.
DOI [10.20944/preprints202612.2632.v1](https://doi.org/10.20944/preprints202612.2632.v1).

The note describes GeoAutoTrainer-WASM 0.1.0, which trains a segmentation
model and runs inference locally in the browser on georeferenced terrain.
It documents a fixed-weight synthetic repeatability check and a separate
two-scene Gor example with limited catalogue recovery.

**Public software and test materials:** Release 0.1.0 includes the source,
dependency lockfile, synthetic terrain and labels, browser test runner,
and recorded test report. The release instructions use `npm ci`,
`npm run build`, and `node probar-browser.mjs` with Chrome on Windows.
The synthetic check tests the browser workflow. Rerunning the empirical
Gor example requires access to the excluded terrain crops, georeferenced
outputs, and checkpoints.
[GitHub release v0.1.0](https://github.com/Morillas7/geo-autotrainer-wasm/releases/tag/v0.1.0) ·
[Zenodo v0.1.0 (DOI 10.5281/zenodo.25548232)](https://zenodo.org/records/25548232).

**Preprint registration.** Preprints.org confirmed registration of both DOIs
on 28 December 2026. ORCID confirmed their addition to my record on
29 December 2026. Both DOI links resolve to the corresponding version 1
records on Preprints.org.

**Shared reference dataset:** Both studies cite the public Gor River
megalithic landscape inventory. The dataset accompanies the 2023 data
paper by Cabrero González and colleagues.
[Zenodo dataset v2 (DOI 10.5281/zenodo.10049759)](https://zenodo.org/records/10049759) ·
[Data paper (DOI 10.5334/joad.117)](https://doi.org/10.5334/joad.117).

---

## Reproducibility & Data

The public prime-number experiments above are:

- Fully reproducible from the provided Python scripts  
- Parameterized with explicit experiment conditions  
- Version-controlled and documented  

---

## Author & Contact

**ORCID:** https://orcid.org/0009-0005-9642-1786  
**Zenodo (works index):** https://zenodo.org/search?q=%22Morillas%20Armendariz%22&l=list&p=1&s=10&sort=bestmatch

**LinkedIn:** https://www.linkedin.com/in/david-morillas-armend%C3%A1riz-83961383/

---

## Licensing

Unless otherwise noted, code is released under **MIT License**.  
Documents and figures are released under **CC-BY 4.0**.
