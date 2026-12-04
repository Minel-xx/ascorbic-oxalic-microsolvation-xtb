# Supramolecular Interactions and Microsolvation in L-Ascorbic Acid–Oxalic Acid Complexes

**GFN2-xTB quantum mechanical investigation of pH-dependent protonation speciation, hydrogen-bond association, and explicit water competition.**

---

## 1. Background and Motivation
L-Ascorbic acid (vitamin C) is an essential water-soluble antioxidant and active pharmaceutical/nutraceutical compound that undergoes rapid, irreversible oxidative degradation in aqueous media (Du et al., 2012). Its chemical stability is strongly governed by solution pH: below its first acid dissociation constant (pK<sub>a1</sub> = 4.17), ascorbic acid exists predominantly in its fully protonated, neutral form (H<sub>2</sub>Asc), whereas above pK<sub>a1</sub>, deprotonation at the C3 hydroxyl position yields the monoanionic ascorbate species (HAsc<sup>−</sup>), which exhibits a markedly higher susceptibility to autoxidation and metal-catalyzed degradation (Du et al., 2012).

During my undergraduate research project quantifying L-ascorbic acid across three indigenous Nigerian *Capsicum* cultivars—*Ata Rodo* (*Capsicum chinense*), *Tatase* (*Capsicum annuum* var. *grossum*), and *Nsukka Yellow Pepper* (*Capsicum chinense* var. *Nsukka Yellow*)—using high-performance liquid chromatography with ultraviolet detection (HPLC-UV), **4% aqueous oxalic acid (pH ≈ 1.5)** proved indispensable for preventing vitamin C loss during sample extraction. While oxalic acid is routinely employed as an acidic stabilizing medium in analytical and formulation workflows, an important mechanistic question remains at the molecular level: does oxalic acid stabilize L-ascorbic acid purely via bulk thermodynamic pH control (suppressing deprotonation to HAsc<sup>−</sup>), or does direct supramolecular hydrogen-bonded complexation between the two acids also contribute in aqueous solution?

To address this question, this study employs tight-binding semi-empirical quantum mechanical calculations (**GFN2-xTB**) combined with implicit continuum solvation and mass-balanced explicit microsolvation cycles to evaluate the energetics of L-ascorbic acid–oxalic acid association across relevant protonation states.

---

## 2. Computational Methodology

### 2.1 Quantum Chemical Level of Theory and Solvation
All geometry optimizations and electronic energy evaluations were performed using the **GFN2-xTB** (v6.7.1) semi-empirical tight-binding quantum chemical method, which incorporates self-consistent multipole electrostatics and density-dependent D4 London dispersion corrections parameterized for non-covalent interactions (Bannwarth et al., 2019). Bulk aqueous dielectric screening was modeled using the **Analytical Linearized Poisson–Boltzmann (ALPB)** implicit solvation model parameterized for water (Ehlert et al., 2021).

### 2.2 Automated Conformational Sampling
To eliminate manual docking bias, 3D molecular structures were generated from canonical SMILES strings using **RDKit** (v2024+) via the ETKDGv3 distance-geometry algorithm (Riniker & Landrum, 2015) and pre-optimized using the MMFF94 force field (Halgren, 1996). Multi-component clusters were constructed via an automated random rotation–translation algorithm incorporating a 2.0 Å minimum interatomic distance filter to prevent initial steric clashes prior to quantum mechanical relaxation.

### 2.3 Stage 1: Monomer Baselines, 1:1 Dimer Screening, and pH Speciation
* **Monomer Baselines:** Ten randomized conformers each of neutral L-ascorbic acid (H<sub>2</sub>Asc), C3-deprotonated ascorbate (HAsc<sup>−</sup>), and neutral oxalic acid (H<sub>2</sub>C<sub>2</sub>O<sub>4</sub>) were optimized in ALPB implicit water to establish global-minimum monomer reference energies.
* **1:1 Dimer Conformational Search:** Ten randomized starting orientations were optimized for both the neutral dimer (H<sub>2</sub>Asc · H<sub>2</sub>C<sub>2</sub>O<sub>4</sub>, net charge 0) and the anionic dimer (HAsc<sup>−</sup> · H<sub>2</sub>C<sub>2</sub>O<sub>4</sub>, net charge −1) in ALPB water. Electronic interaction energies (ΔE<sub>int</sub>) were calculated as:

> ΔE<sub>int</sub> = [E<sub>dimer</sub> − (E<sub>ascorbic</sub> + E<sub>oxalic</sub>)] × 627.5095 kcal/mol

* **Method Benchmarking:** Gas-phase (H<sub>2</sub>O)<sub>2</sub> dimer binding energy was computed across five randomized starts and benchmarked against the coupled-cluster CCSD(T)/complete basis set (CBS) literature reference of −5.02 kcal/mol (Tschumper et al., 2002).
* **pH Speciation Modeling:** Molar species fractions of H<sub>2</sub>Asc and HAsc<sup>−</sup> were modeled across pH 0.5–8.5 at 25 °C using the Henderson–Hasselbalch relationship (pK<sub>a1</sub> = 4.17; Du et al., 2012).

### 2.4 Stage 2: Explicit Microsolvation (+4 H<sub>2</sub>O) Thermodynamic Cycle
Because continuum solvation models lack directional hydrogen-bond competition from discrete solvent molecules, four explicit water molecules (+4 H<sub>2</sub>O) were introduced around each species in ALPB continuum water across 15 randomized starting geometries per cluster: (H<sub>2</sub>O)<sub>4</sub>, H<sub>2</sub>Asc · 4H<sub>2</sub>O, H<sub>2</sub>C<sub>2</sub>O<sub>4</sub> · 4H<sub>2</sub>O, and [H<sub>2</sub>Asc · H<sub>2</sub>C<sub>2</sub>O<sub>4</sub>] · 4H<sub>2</sub>O. Net association under explicit water competition (ΔE<sub>int,4w</sub>) was evaluated via a mass-balanced cluster cycle:

> Asc · 4H<sub>2</sub>O + Ox · 4H<sub>2</sub>O ⟶ [Asc · Ox] · 4H<sub>2</sub>O + (H<sub>2</sub>O)<sub>4</sub>

> ΔE<sub>int,4w</sub> = [(E<sub>complex·4w</sub> + E<sub>(H2O)4</sub>) − (E<sub>Asc·4w</sub> + E<sub>Ox·4w</sub>)] × 627.5095 kcal/mol

---

## 3. Results

### 3.1 pH-Controlled Protonation Speciation
![pH Speciation Plot](results/stage1_ph_speciation_plot.png)

*Figure 1.* Henderson–Hasselbalch protonation speciation curve of L-ascorbic acid at 25 °C (pK<sub>a1</sub> = 4.17), contrasting the 4% oxalic acid extraction buffer regime (pH ≈ 1.5, >99.7% H<sub>2</sub>Asc) against unbuffered aqueous extracts (pH 5.5–7.0, >95% HAsc<sup>−</sup>).

### 3.2 Benchmark and Interaction Energetics Summary

*Table 1.* Summary of GFN2-xTB benchmark, Stage 1 implicit-water dimer interaction energies, and Stage 2 explicit microsolvation energetics.

| System / Benchmark | Solvation Model | Lowest ΔE<sub>int</sub> (kcal/mol) | Conformational Spread (kcal/mol) |
| :--- | :--- | :---: | :---: |
| Gas-phase (H<sub>2</sub>O)<sub>2</sub> Benchmark | Gas Phase | **−4.97** *(Ref: −5.02)* | — |
| Neutral H<sub>2</sub>Asc · Oxalic Acid (1:1) | ALPB Implicit Water | **−10.52** | 8.56 |
| Anionic HAsc<sup>−</sup> · Oxalic Acid (1:1) | ALPB Implicit Water | **−14.81** | 14.02 |
| Microsolvated [H<sub>2</sub>Asc · Ox] · 4H<sub>2</sub>O | Explicit +4 H<sub>2</sub>O + ALPB | **+5.41** | 7.81 *(complex)* |

### 3.3 Stage 2 Explicit Microsolvation Cluster Breakdown (+4 H<sub>2</sub>O)

*Table 2.* Lowest electronic energies (E<sub>h</sub>) and 15-start conformational spreads across explicit four-water clusters in ALPB water.

| Cluster System | Converged Starts | Lowest Energy (E<sub>h</sub>) | 15-Start Spread (kcal/mol) |
| :--- | :---: | :---: | :---: |
| (H<sub>2</sub>O)<sub>4</sub> Water Tetramer | 15 / 15 | −20.352762 | 4.29 |
| L-Ascorbic Acid + 4 H<sub>2</sub>O | 15 / 15 | −61.714537 | 10.77 |
| Oxalic Acid + 4 H<sub>2</sub>O | 15 / 15 | −41.957075 | 12.81 |
| Ascorbic–Oxalic Complex + 4 H<sub>2</sub>O | 12 / 15 | −83.310232 | 7.81 |

---

## 4. Discussion and Limitations
1. **Method Validation:** GFN2-xTB reproduces the CCSD(T)/CBS gas-phase water dimer dissociation energy within **0.05 kcal/mol** (−4.97 vs. −5.02 kcal/mol; Tschumper et al., 2002), confirming reliable treatment of directional hydrogen bonding.
2. **Continuum vs. Explicit Solvent Competition:** Under continuum ALPB solvation alone (Ehlert et al., 2021), 1:1 association appears strongly exothermic for both neutral (ΔE<sub>int</sub> = −10.52 kcal/mol) and anionic (ΔE<sub>int</sub> = −14.81 kcal/mol) complexes due to bidentate carboxylic–enediol hydrogen bonding. However, introducing four discrete water molecules shifts the balanced reaction energy to **ΔE<sub>int,4w</sub> = +5.41 kcal/mol**, demonstrating that explicit water–solute hydrogen bonding outcompetes direct solute–solute dimerization.
3. **Mechanistic Interpretation:** In a 4% aqueous oxalic acid medium (pH ≈ 1.5), stabilization of L-ascorbic acid is governed predominantly by **bulk thermodynamic pH control**—maintaining >99.7% of the vitamin in its oxidation-resistant neutral H<sub>2</sub>Asc form below pK<sub>a1</sub> = 4.17 (Du et al., 2012)—rather than persistent 1:1 complexation in bulk solution.
4. **Methodological Limitations:** Reported values represent electronic interaction energies (ΔE<sub>int</sub>) on the 0 K potential energy surface rather than finite-temperature Gibbs free energies (ΔG), which require quasi-harmonic vibrational entropy corrections on anharmonic multi-water modes, and employ a four-water microsolvation shell rather than periodic bulk molecular dynamics.

---

## 5. Repository Contents
* `ascorbic_oxalic_gfn2_xtb_debugged.ipynb` — Complete reproducible Google Colab / Jupyter workflow.
* `results/` — Tabulated interaction energies (`.csv`) and high-resolution pH speciation figure (`.png`).
* `structures/` — Lowest-energy optimized 3D Cartesian coordinates (`.xyz`) for all monomers, dimers, and microsolvated clusters.

---

## 6. Acknowledgments
Calculations were performed using Grimme lab's `xtb` (`GFN2-xTB`) and RDKit. Python workflow automation and log-parsing scripts were developed with AI coding assistance and verified against literature benchmarks.

---

## 7. References

Bannwarth, C., Ehlert, S., & Grimme, S. (2019). GFN2-xTB—An accurate and broadly parametrized self-consistent tight-binding quantum chemical method with multipole electrostatics and density-dependent dispersion contributions. Journal of Chemical Theory and Computation, 15(3), 1652–1671. https://doi.org/10.1021/acs.jctc.8b01176

Du, J., Cullen, J. J., & Buettner, G. R. (2012). Ascorbic acid: Chemistry, biology and the treatment of cancer. Biochimica et Biophysica Acta (BBA) - Reviews on Cancer, 1826(2), 443–457. https://doi.org/10.1016/j.bbcan.2012.06.003

Ehlert, S., Stahn, M., Spicher, S., & Grimme, S. (2021). Robust and efficient implicit solvation model for fast semiempirical methods. Journal of Chemical Theory and Computation, 17(7), 4250–4261. https://doi.org/10.1021/acs.jctc.1c00471

Halgren, T. A. (1996). Merck molecular force field. I. Basis, form, scope, parameterization, and performance of MMFF94. Journal of Computational Chemistry, 17(5–6), 490–519. https://doi.org/10.1002/(SICI)1096-987X(199604)17:5/6<490::AID-JCC1>3.0.CO;2-P

Riniker, S., & Landrum, G. A. (2015). Better informed distance geometry: Using what we know to improve conformation generation. Journal of Chemical Information and Modeling, 55(12), 2562–2574. https://doi.org/10.1021/acs.jcim.5b00654

Tschumper, G. S., Leininger, M. L., Hoffman, B. C., Valeev, E. F., Schaefer, H. F., III, & Quack, M. (2002). Anchoring the water dimer potential energy surface with explicitly correlated computations and focal point analyses. The Journal of Chemical Physics, 116(2), 690–701. https://doi.org/10.1063/1.1408302
