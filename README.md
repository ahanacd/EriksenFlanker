# Attentional Control & Conflict Processing in an Online Eriksen Flanker Task

An end-to-end, reproducible computational cognitive science project investigating visual selective attention, executive conflict resolution, and post-error cognitive control using an online **Eriksen Flanker task** built in **PsyToolkit** and analyzed in **Python**.

---

## 1. Overview & Motivation
In the classic Eriksen Flanker paradigm, participants identify the direction of a central target arrow (`→` or `←`) surrounded by four distracting flanker arrows. When flankers point in the opposite direction (**Incongruent**: `>><>>`, `<<><<`), competing motor responses slow reaction times (RT) and increase errors compared to matching flankers (**Congruent**: `>>>>>`, `<<<<<`).

This independent undergraduate project demonstrates established cognitive control effects using a pre-specified statistical analysis plan, trial-level mixed-effects modeling, joint speed–accuracy efficiency metrics, and distributional sensitivity checks.

---

## 2. Experimental Design & Recruitment Audit
* **Platform & Ethics:** Implemented in **PsyToolkit** (`flanker_arrows` + `survey.txt`) with an 18+ informed consent screen and strict anonymization (no names, emails, or IP addresses collected).
* **Task Structure:** 100 randomized main trials per participant (`A` = Left, `L` = Right; 2,000 ms response deadline).
* **Hardware Routing & Data Hygiene:** To eliminate touchscreen vs. physical keyboard timing confounds, conditional branching routed mobile/tablet visitors away from the keyboard task:
  * **105 total link accesses:** 88 Mobile/Tablet (routed out), 2 exited at consent, 15 Laptop/Desktop.
  * **11 completed desktop sessions** (1,100 total trials).
  * **9 clean participants** (900 total trials; **850 trimmed correct RT trials** within 150–1500 ms) retained after applying a pre-specified **≥ 80% overall accuracy** criterion (excluding 1 non-responder at 0% accuracy and 1 low-accuracy session at 69%).

---

## 3. Key Statistical Findings

### Primary Hypothesis (H1): Flanker Congruency Effect & Joint Efficiency

| Metric | Congruent Mean (SD) | Incongruent Mean (SD) | Conflict Cost (Δ) | Paired *t* (df=8) | *p*-value | Effect Size (*d*_z) | Wilcoxon *p* |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Correct RT (ms)** | 480.62 (88.07) | 545.93 (111.72) | **+65.31 ms** | 4.1116 | **0.0034** | **1.3705** | **0.0039** |
| **Error Rate (%)** | 3.78% (3.23) | 7.11% (5.11) | **+3.33%** | 1.6222 | 0.1434 | 0.5407 | — |
| **Inverse Efficiency (IES)** | 498.77 (86.25) | 588.04 (117.41) | **+89.27 ms** | 3.6892 | **0.0061** | **1.2297** | **0.0117** |

* **Bootstrap 95% CI (10,000 iterations):** `[+36.92 ms, +95.31 ms]`, with **9/9 participants** showing slower mean RTs on incongruent trials.
* **RT Trimming Sensitivity:** The congruency effect remained stable across the pre-specified 150–1500 ms window (850 trials), untrimmed correct trials (851 trials), and within-participant ±2.5 SD outlier cutoffs.

### Trial-Level Mixed-Effects Models & Gamma Sensitivity Check (N = 850 Trials)

| Model Specification | Congruency Estimate (β₁) | SE | *z*-stat | *p*-value | Fit / Scale Interpretation |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Primary: Log-RT LMM** | **+0.125** | 0.015 | 8.334 | **< 0.001** | AIC = -120.13, BIC = -96.40 |
| **Reference: Raw-RT LMM** | **+66.41 ms** | 9.557 | 6.949 | **< 0.001** | AIC = 10846.50, BIC = 10870.22 |
| **Sensitivity: Gamma (Log Link)** | **+0.1295** | 0.026 | 4.901 | **< 0.001** | exp(β₁) = **1.1383** (**+13.83% RT**) |

### Exploratory Secondary Analyses (H2 & H3)
* **Post-Error Slowing (H2):** Correct trials immediately following an error (M = 649.29 ms) were slower than post-correct trials (M = 502.10 ms), showing a **+147.19 ms** slowing (*t*(8) = 2.1533, *p* = 0.0635, *d*_z = 0.7178; Wilcoxon *p* = 0.0195).
* **Speed–Accuracy Correlation (H3):** Weak, non-significant correlation between overall RT and incongruent accuracy (*r* = 0.2519, *p* = 0.5131; Spearman ρ = 0.1646, *p* = 0.6721), ruling out speed–accuracy trade-off confounding.

---

## 4. Repository Structure

```text
├── Eriksen_Flanker_Analysis.ipynb                 # Complete Google Colab / Jupyter analysis pipeline
├── anonymized_clean_trials.csv                    # Trial-level dataset (850 trimmed correct trials, P01–P11)
├── anonymized_participant_summary_complete.csv    # Participant-level summary means, error rates & IES
├── figures/
│   ├── Figure0_Recruitment_Funnel.png             # Device breakdown (N=105) & cleaning funnel
│   ├── Figure1_Congruency_Slope.png               # Within-subject paired slope plot
│   ├── Figure2_Vincentized_Quantiles.png          # Vincentized RT quantile curves (10th–90th percentiles)
│   ├── Figure3_LMM_Residual_Diagnostics.png       # Log-RT LMM residuals vs. fitted & Normal Q-Q plot
│   └── Figure4_Speed_Accuracy.png                 # Speed–accuracy bivariate regression plot
└── README.md
```

---

## 5. Tech Stack
* **Experiment Deployment:** PsyToolkit
* **Data Processing & Statistics:** Python 3 (`numpy`, `pandas`, `scipy.stats`, `statsmodels`)
* **Visualization:** `matplotlib`, `seaborn`

---

## 6. Author & Acknowledgment
* **Author:** Ahana Chanda — B.A. (Hons.) English (Minor: Statistics), Visva-Bharati University
* **Acknowledgment:** Thanks to Dr. Debashis Chatterjee (Department of Statistics, Visva-Bharati University) for valuable methodological feedback on mixed-effects modeling, residual diagnostics, and data-cleaning sensitivity analyses.

---

## 6. How to Reproduce
1. Open `Eriksen Flanker.ipynb` in [Google Colab](https://google.com) or Jupyter Notebook.
2. Install required Python libraries if running locally: `pip install numpy pandas scipy statsmodels matplotlib seaborn`
3. Run all cells sequentially to reproduce the statistical outputs and 300-DPI figures.
