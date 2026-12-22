# Kingsley C. Nwokebirinwa

**Scientific Machine Learning (Neural Operators) · Physics-Informed Digital Twins · Computational Mechanics & Energy Integrity**  
Weierstrass Institute for Applied Analysis and Stochastics (WIAS) & Technische Universität Berlin · Berlin, Germany  
[Email](mailto:chimezienwok@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kingsley-nwokebirinwa-b92123bb) · [GitHub](https://github.com/kingsleynwoke)

---

### What I Build
I build **physics-grounded, uncertainty-quantified simulation, neural-operator, and decision systems** for high-consequence energy, hydrogen, and subsurface storage infrastructure—uniting **2D coupled chemo-mechanical phase-field FEM (FEniCSx)**, **PyTorch physics-constrained Fourier Neural Operators & DeepONets**, **Bayesian Sequential Monte Carlo (SMC) Digital Twins**, and **adaptive POMDP risk-based inspection optimization**.

---

### Featured Flagship Projects

#### 1. Real-Time Hydrogen Pipeline Digital Twin & Adaptive POMDP
**[h2-digital-twin-pomdp](https://github.com/kingsleynwoke/h2-digital-twin-pomdp)** [![Live Demo](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://h2-digital-twin-pomdp-bcyryqk2w3ybqgnxvacehx.streamlit.app/) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kingsleynwoke/h2-digital-twin-pomdp/blob/main/notebooks/colab_runner.ipynb)

> **Try the Live Interactive Digital Twin Dashboard:** https://h2-digital-twin-pomdp-bcyryqk2w3ybqgnxvacehx.streamlit.app/

- **Physics-Informed Residual GP Surrogate (65 NIST API 5L X52/X70 lab records):** Cuts blind X52→X70 transfer RMSE by **74%** vs. black-box GP (`0.163` vs. `0.631`) and $1\to 0.1\text{ Hz}$ frequency-shift error by **$3.5\times$** vs. log-linear GP—evaluating in **$5.9\,\mu\mathrm{s}$/query** ($>10^7\times$ faster than 2D FEM).
- **Correlation-Aware Bayesian SMC Digital Twin & Out-of-Sample POMDP (10,000 paired 40-yr assets):** Attains **89.1%** empirical 90% CI coverage across 200 hidden flaws, cuts lifecycle integrity cost **31.9%–41.9%** vs. periodic inspection, and slashes failures **65%** under $-10\%$ EMAT wall undercall—deployed via **Streamlit Cloud & Docker**.

#### 2. Damköhler-Informed Physics-Constrained Neural Operators for 2D Coupled H₂ Phase-Field Fracture
**[h2-phasefield-neural-operator](https://github.com/kingsleynwoke/h2-phasefield-neural-operator)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kingsleynwoke/h2-phasefield-neural-operator/blob/main/notebooks/colab_runner.ipynb)

- **Unconfounded 7-Model 8-Input Multi-Seed PyTorch Operator Benchmark:** Proposed **DI-PI-FNO** predicts multi-element propagating 2D cracks ($a/L: 0.25 \to 0.84$), cutting blind API 5L X70 error **32.5%** below Vanilla FNO (`8.39 ± 0.31%` single-model, `7.39%` 5-Ens; **2.2×–3.3× below U-Net and DeepONet**, **43%–48% lower Sieverts BC error**) even against 3 non-collinear training grades (`X52, X60, X65`), and evaluates zero-shot $64\times 64$ super-resolution (**14.32%**, **12.95%** on $c_L/c_b$) at **105.3× CPU speedup** (`32.1 ms` vs. `3,378.5 ms` FE).
- **Unstructured V-Notched ASTM E647 C(T) 4-Field $J_2$-Elastoplastic P1-FEM & Active FE Fallback:** **Masked DI-PI-FNO** ($c_L, \sigma_h, d, \bar{\varepsilon}^p$) leads all 5 operators on blind X70 at **9.29%** (**7.37%** on fracture damage $d$, **2.7× below Unstructured DeepONet**) across a 2,204-triangle C(T) mesh, while disjoint conformal UQ (**91.0%** out-of-sample ID coverage) and active FE fallback cut $20\times$ OOD low-frequency error **2.3×** (`16.20% → 7.01%`, recovering coverage to **77.8%**).

---

### Open-Source Research & Engineering Portfolio (8 Public Repositories)

| Project | Engineering Focus | Key Verified Impact | Quick Links |
|---|---|---|---|
| **[h2-phasefield-neural-operator](https://github.com/kingsleynwoke/h2-phasefield-neural-operator)** | PyTorch DI-PI-FNO, Unstructured $J_2$-Elastoplastic C(T) P1-FEM, Conformal UQ, Active Learning | **7.39%** blind X70 (**32.5%** below Vanilla FNO); **105.3×** $64^2$ CPU speedup; **91.0%** OOS UQ; **9.29%** 4-field C(T) | [Code](https://github.com/kingsleynwoke/h2-phasefield-neural-operator) · [Colab](https://colab.research.google.com/github/kingsleynwoke/h2-phasefield-neural-operator/blob/main/notebooks/colab_runner.ipynb) |
| **[h2-corridor-fleet-rl](https://github.com/kingsleynwoke/h2-corridor-fleet-rl)** | 500-km Joseph-Form Bayesian Network Twin, Spatial-VoI Whittle POMDP, PyTorch Primal-Dual PPO | **35.6%** cost reduction vs. 5-yr TSO (**30.5%–35.9%** unconfounded Schur gain; **17.4%** vs. PPO w/ 4.7× fewer digs); **6.1 ms/yr** at 2,500 km | [Code](https://github.com/kingsleynwoke/h2-corridor-fleet-rl) · [Colab](https://colab.research.google.com/github/kingsleynwoke/h2-corridor-fleet-rl/blob/main/notebooks/colab_runner.ipynb) |
| **[h2-digital-twin-pomdp](https://github.com/kingsleynwoke/h2-digital-twin-pomdp)** | Physics-Informed GP, SMC Digital Twin, Grid-Bayes POMDP, Streamlit/Docker | **31.9%–41.9%** lifecycle cost reduction; **$5.9\,\mu\mathrm{s}$** surrogate; **89.1%** SMC CI coverage | [Code](https://github.com/kingsleynwoke/h2-digital-twin-pomdp) · [Live App](https://h2-digital-twin-pomdp-bcyryqk2w3ybqgnxvacehx.streamlit.app/) |
| **[wellbore-cement-phasefield](https://github.com/kingsleynwoke/wellbore-cement-phasefield)** | Coupled Reactive Transport + 2D Annular Phase-Field FEM for CO₂/H₂ Storage | Validated on Kutchko HPHT (`0.038 mm` RMSE) & Huerta/Walsh (`12/12`); **$13.1\times$** leakage separation; 56-run phase map | [Code](https://github.com/kingsleynwoke/wellbore-cement-phasefield) · [Colab](https://colab.research.google.com/github/kingsleynwoke/wellbore-cement-phasefield/blob/main/notebooks/colab_runner.ipynb) |
| **[h2-phasefield-paris](https://github.com/kingsleynwoke/h2-phasefield-paris)** | 2D Coupled Chemo-Elastoplastic Phase-Field FEM (FEniCSx / DOLFINx) | Universal Damköhler collapse $\Pi = D_L/(f r_p^2)$ + closed-form Modified Paris' Law (API 5L X52/X70) | [Code](https://github.com/kingsleynwoke/h2-phasefield-paris) |
| **[detection-trial-limit](https://github.com/kingsleynwoke/detection-trial-limit)** | Reliability Engineering, Probability of Detection, Repeated Inspections | How much risk reduction a detection trial can justify: at most about $n/3$ when all $n$ cracks are found (95% confidence), checked on 377 cracks measured by NASA | [Code](https://github.com/kingsleynwoke/detection-trial-limit) · [Colab](https://colab.research.google.com/github/kingsleynwoke/detection-trial-limit/blob/main/notebooks/colab_runner.ipynb) |
| **[h2fatigue-threshold](https://github.com/kingsleynwoke/h2fatigue-threshold)** | 2D Phase-Field Air-to-H₂ History Switching & Multi-Burst Fracture | Strict boundary-layer mesh ($h=\ell/5=4\,\mu\mathrm{m}$) quantifying air-precracking transfer & arrest thresholds | [Code](https://github.com/kingsleynwoke/h2fatigue-threshold) · [Colab](https://colab.research.google.com/github/kingsleynwoke/h2fatigue-threshold/blob/main/notebooks/colab_runner.ipynb) |
| **[repeated-inspection-bounds](https://github.com/kingsleynwoke/repeated-inspection-bounds)** | Correlated NDT Detectability, Markov–Krein Bounds, Structural Safety | Sharp analytical bounds proving naive independent-NDT models systematically understate escape risk | [Code](https://github.com/kingsleynwoke/repeated-inspection-bounds) · [Colab](https://colab.research.google.com/github/kingsleynwoke/repeated-inspection-bounds/blob/main/notebooks/colab_runner.ipynb) |

---

### Core Technical Stack
- **Scientific ML & Uncertainty Quantification:** PyTorch Neural Operators (FNO-2D, Masked Geo-FNO, DeepONet, U-Net), Buckingham-$\Pi$ Physics Lifting, Conformalized Deep Ensembles, Active Learning, Exact Cholesky Physics-Informed GPs, Sequential Monte Carlo (Particle Filtering / Liu–West), Grid-Bayes POMDP / VoI
- **Computational Mechanics & Energy Integrity:** Python (NumPy, SciPy, Pandas, Matplotlib), FEniCSx / DOLFINx, Sparse 2D FEA, Phase-Field Fracture (AT1/AT2, Miehe Split), Reactive Transport & Wellbore Cement Geomechanics, BS 7910 FAD / ASME B31.12 / DNV-RP-C210 / API 10A
- **Software & Deployment:** Python, Go, PostgreSQL, Git / GitHub, Automated Unit Testing (`unittest`), Docker, Streamlit Cloud Dashboards, Google Colab GPU Workflows, LaTeX

---

*Open to Scientific ML, Digital Twin, Computational Mechanics, Reliability & Energy/Pipeline Integrity R&D roles in Germany & Europe.*
