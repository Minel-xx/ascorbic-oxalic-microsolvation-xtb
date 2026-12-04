# Supramolecular Interactions and Microsolvation in L-Ascorbic Acid–Oxalic Acid Complexes

**GFN2-xTB quantum mechanical investigation of pH-dependent protonation speciation, hydrogen-bond association, and explicit water competition.**

---

## 1. Motivation
During my B.Sc. thesis quantifying L-ascorbic acid in three Nigerian *Capsicum* cultivars (*Ata Rodo*, *Tatase*, and *Nsukka Yellow Pepper*) by HPLC-UV, I saw firsthand how rapidly vitamin C extracts degrade unless stabilized in **4% aqueous oxalic acid (pH ≈ 1.5)**. 

I built this computational follow-up to answer a mechanistic question from that lab work: does oxalic acid protect vitamin C purely by keeping the solution acidic enough to prevent deprotonation (pK<sub>a1</sub> = 4.17), or does it also form direct hydrogen-bonded complexes with ascorbic acid in water?

---

## 2. Methodology
* **Quantum Method:** GFN2-xTB (v6.7.1) with D4 dispersion corrections and **ALPB implicit water** solvation.
* **Conformational Sampling:** Automated 3D conformer generation in RDKit with randomized multi-orientation docking (2.0 Å minimum atom-distance filter to avoid steric clashes).
* **Stage 1 (Implicit Water & Speciation):** 10-conformer baselines for neutral ascorbic acid (H<sub>2</sub>Asc), C3-deprotonated ascorbate (HAsc<sup>−</sup>), and oxalic acid; 10-orientation searches for neutral and anionic 1:1 dimers; and Henderson–Hasselbalch speciation profiling across pH 0.5–8.5.
* **Stage 2 (Explicit Microsolvation):** 15-start randomized cluster searches with **4 explicit water molecules** (+4 H<sub>2</sub>O) using a mass-balanced cycle to test solute–solute binding against real water competition:

> Asc · 4H<sub>2</sub>O + Ox · 4H<sub>2</sub>O ⟶ [Asc · Ox] · 4H<sub>2</sub>O + (H<sub>2</sub>O)<sub>4</sub>
---

## 3. Key Results

### pH-Controlled Protonation Speciation
![pH Speciation Plot](results/stage1_ph_speciation_plot.png)

### Binding & Microsolvation Energetics Summary

| System / Benchmark | Solvation Model | Lowest ΔE<sub>int</sub> (kcal/mol) | Conformational Spread (kcal/mol) |
| :--- | :--- | :---: | :---: |
| Gas-phase (H<sub>2</sub>O)<sub>2</sub> Benchmark | Gas Phase | **−4.97** *(Ref: −5.02)* | — |
| Neutral H<sub>2</sub>Asc · Oxalic Acid (1:1) | ALPB Implicit Water | **−10.52** | 8.56 |
| Anionic HAsc<sup>−</sup> · Oxalic Acid (1:1) | ALPB Implicit Water | **−14.81** | 14.02 |
| Microsolvated [H<sub>2</sub>Asc · Ox] · 4H<sub>2</sub>O | Explicit +4 H<sub>2</sub>O + ALPB | **+5.41** | 7.81 *(complex)* |

### Stage 2 Explicit Cluster Breakdown (+4 H<sub>2</sub>O)

| Cluster System | Lowest Energy (E<sub>h</sub>) | 15-Start Spread (kcal/mol) |
| :--- | :---: | :---: |
| (H<sub>2</sub>O)<sub>4</sub> Water Tetramer | −20.352762 | 4.29 |
| L-Ascorbic Acid + 4 H<sub>2</sub>O | −61.714537 | 10.77 |
| Oxalic Acid + 4 H<sub>2</sub>O | −41.957075 | 12.81 |
| Ascorbic–Oxalic Complex + 4 H<sub>2</sub>O | −83.310232 | 7.81 |

---

## 4. Key Takeaways & Limitations
* **Benchmark Accuracy:** GFN2-xTB reproduces the CCSD(T)/CBS gas-phase water dimer energy within **0.05 kcal/mol** (−4.97 vs. −5.02 kcal/mol).
* **Water Outcompetes Direct Dimerization:** While continuum ALPB water predicts favorable 1:1 association (−10.52 kcal/mol), adding four explicit water molecules shifts the net association energy to **+5.41 kcal/mol**. In bulk aqueous solution, 4% oxalic acid stabilizes vitamin C primarily through **thermodynamic pH control** (keeping >99% of ascorbic acid in its oxidation-resistant neutral H<sub>2</sub>Asc form) rather than persistent 1:1 complexation.
* **Limitations:** These results report electronic interaction energies (ΔE<sub>int</sub>) rather than full Gibbs free energies (ΔG), and use a 4-water microsolvation shell rather than bulk periodic molecular dynamics.

---

## 5. Repository Contents
* `ascorbic_oxalic_gfn2_xtb_debugged.ipynb` — Complete Colab / Jupyter workflow.
* `results/` — Energy tables (`.csv`) and pH speciation plot (`.png`).
* `structures/` — Lowest-energy optimized 3D coordinates (`.xyz`) for all monomers, dimers, and microsolvated clusters.

---

## 6. Acknowledgments
Built using Grimme lab's `xtb` and RDKit. Python automation and log-parsing scripts were developed with AI coding assistance and verified against benchmark calculations.
