# Kingsley C. Nwokebirinwa

**Computational Mechanics · Physics-Informed AI & Digital Twins · Hydrogen Pipeline Integrity & Reliability**  
Weierstrass Institute for Applied Analysis and Stochastics (WIAS) & Technische Universität Berlin · Berlin, Germany  
[Email](mailto:chimezienwok@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kingsley-nwokebirinwa-b92123bb) · [GitHub](https://github.com/kingsleynwoke)

---

### What I Build
I build **physics-grounded, uncertainty-quantified simulation and decision systems** for high-consequence energy and hydrogen infrastructure—bridging **2D finite-element chemo-mechanical fracture mechanics (FEniCSx)**, **fast physics-informed machine learning surrogates**, **Bayesian Sequential Monte Carlo (SMC) Digital Twins**, and **adaptive POMDP inspection & asset-management optimization**.

---

### Featured Flagship Project — Real-Time Hydrogen Pipeline Digital Twin & Adaptive POMDP
**[h2-digital-twin-pomdp](https://github.com/kingsleynwoke/h2-digital-twin-pomdp)** [![Live Demo](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://h2-digital-twin-pomdp-bcyryqk2w3ybqgnxvacehx.streamlit.app/) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kingsleynwoke/h2-digital-twin-pomdp/blob/main/notebooks/colab_runner.ipynb)

> **Try the Live Interactive Digital Twin Dashboard:** https://h2-digital-twin-pomdp-bcyryqk2w3ybqgnxvacehx.streamlit.app/

- **Physics-Informed Residual GP Surrogate (65 NIST API 5L X52/X70 lab records):** Cuts blind X52→X70 transfer RMSE by **74%** vs. black-box GP (`0.163` vs. `0.631`) and $1\to 0.1\text{ Hz}$ frequency-shift error by **$3.5\times$** vs. log-linear GP—evaluating in **$5.9\,\mu\text{s}$/query** ($>10^7\times$ faster than 2D FEM).
- **Correlation-Aware Bayesian SMC Digital Twin:** 2,048-particle filter with active PI-GP epistemic propagation and exact Liu–West shrinkage modeling persistently hard-to-detect flaws—attaining **89.1%** empirical 90% CI coverage across 200 hidden flaws (vs. 79.6% for naive independent filters).
- **Out-of-Sample Grid-Bayes POMDP (10,000 paired 40-year X65 assets):** Cuts lifecycle integrity cost by **31.9%** vs. periodic 2-year EMAT schedules, beats cost-optimal open-loop Pareto scheduling by **12.4%**, and slashes failures by **65%** under $-10\%$ EMAT wall undercall (**41.9%** cost savings).
- **Production-Ready:** Automated unit tests, containerized **Streamlit interactive Digital Twin dashboard (`app.py`, `Dockerfile`)**, and one-click Google Colab GPU notebook.

---

### Open-Source Research & Engineering Portfolio (5 Public Repositories)

| Project | Engineering Focus | Key Verified Impact | Quick Links |
|---|---|---|---|
| **[h2-digital-twin-pomdp](https://github.com/kingsleynwoke/h2-digital-twin-pomdp)** | Physics-Informed GP, SMC Digital Twin, Grid-Bayes POMDP, Streamlit/Docker | **31.9%–41.9%** lifecycle cost reduction; **$5.9\,\mu\text{s}$** surrogate; **89.1%** SMC CI coverage | [Code](https://github.com/kingsleynwoke/h2-digital-twin-pomdp) · [Colab](https://colab.research.google.com/github/kingsleynwoke/h2-digital-twin-pomdp/blob/main/notebooks/colab_runner.ipynb) |
| **[h2-phasefield-paris](https://github.com/kingsleynwoke/h2-phasefield-paris)** | 2D Coupled Chemo-Elastoplastic Phase-Field FEM (FEniCSx / DOLFINx) | Universal Damköhler collapse $\Pi = D_L/(f r_p^2)$ + closed-form Modified Paris' Law (API 5L X52/X70) | [Code](https://github.com/kingsleynwoke/h2-phasefield-paris) |
| **[hydrogen-inspection-windows](https://github.com/kingsleynwoke/hydrogen-inspection-windows)** | Reliability Engineering, BS 7910 FAD, Pareto Scheduling, Betting Martingales | Exact minimum EMAT/UT inspection certificates under $10^{-3}$/yr rolling risk limits (1M–2M Monte Carlo paths) | [Code](https://github.com/kingsleynwoke/hydrogen-inspection-windows) · [Colab](https://colab.research.google.com/github/kingsleynwoke/hydrogen-inspection-windows/blob/main/notebooks/colab_runner.ipynb) |
| **[h2fatigue-threshold](https://github.com/kingsleynwoke/h2fatigue-threshold)** | 2D Phase-Field Air-to-H₂ History Switching & Multi-Burst Fracture | Strict boundary-layer mesh ($h=\ell/5=4\,\mu\text{m}$) quantifying air-precracking transfer & arrest thresholds | [Code](https://github.com/kingsleynwoke/h2fatigue-threshold) · [Colab](https://colab.research.google.com/github/kingsleynwoke/h2fatigue-threshold/blob/main/notebooks/colab_runner.ipynb) |
| **[repeated-inspection-bounds](https://github.com/kingsleynwoke/repeated-inspection-bounds)** | Correlated NDT Detectability, Markov–Krein Bounds, Structural Safety | Sharp analytical bounds proving naive independent-NDT models systematically understate escape risk | [Code](https://github.com/kingsleynwoke/repeated-inspection-bounds) · [Colab](https://colab.research.google.com/github/kingsleynwoke/repeated-inspection-bounds/blob/main/notebooks/colab_runner.ipynb) |

---

### Core Technical Stack
- **Scientific Computing & Simulation:** Python (NumPy, SciPy, Pandas, Matplotlib), FEniCSx / DOLFINx, Finite Element Analysis (FEA), Phase-Field Fracture, Coupled Chemo-Mechanics, Newman–Raju / BS 7910 FAD / ASME B31.12 / DNV-RP-C210
- **Scientific ML & Uncertainty Quantification:** Physics-Informed Gaussian Processes (Cholesky / ARD Matérn), PyTorch Deep Ensembles, Sequential Monte Carlo (Particle Filtering / Liu–West), Hidden Markov Grid-Bayes Filters, Out-of-Sample POMDP / Value-of-Information Optimization
- **Software & Deployment:** Python, Go, PostgreSQL, Git / GitHub, Automated Unit Testing (`unittest`), Docker, Streamlit Dashboards, Google Colab GPU Workflows, LaTeX

---

*Open to R&D, Digital Twin, Scientific ML, Reliability & Pipeline Integrity Engineering roles in Germany & Europe.*
