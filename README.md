# RA-CATE benchmark

![python](https://img.shields.io/badge/python-3.10%2B-blue)
![notebook](https://img.shields.io/badge/Jupyter-one%20notebook-orange)
![data](https://img.shields.io/badge/data-synthetic%20only-lightgrey)

**Recovering Conditional Treatment Effects Under Counterfactual Uncertainty: An Evidence-Calibrated Synthetic Benchmark for Biologic Selection in Rheumatoid Arthritis**

24AI698 Case Study (PhD) · Prabhu Tejas (BL.EN.R4AIE26008) · Guide: Dr Vasavi · Amrita Vishwa Vidyapeetham, Bengaluru · December 2026

**The whole project is one Jupyter notebook: [`RA_CATE_Project_Notebook.ipynb`](RA_CATE_Project_Notebook.ipynb).** It holds the code, the saved outputs and the explanations, from the published evidence to the final conclusions. GitHub shows it with all outputs, so it can be read without running it.

## What this project does

In rheumatoid arthritis (RA), when a first biologic (anti-TNF) fails, doctors must choose the next drug. In an RNA-sequencing subgroup analysis of the R4RA trial, the better choice between **rituximab** and **tocilizumab** appeared to depend on the patient's synovial B-cell status (the trial's primary, histology-based comparison was not significant). Machine-learning methods can estimate the expected benefit of one drug over the other for patients with given characteristics (the conditional average treatment effect, CATE), but on real trial data these estimates can never be checked: each patient receives only one drug.

The notebook builds a **simulated trial with an answer key**. Simulated patients and response rates are calibrated to the published R4RA numbers, and the oracle CATE of every simulated patient profile is known. Three methods (S-learner, T-learner, causal forest) and a no-model reference (the trial average) are then scored on how accurately they recover it and how often their estimates choose the right drug, across 12 scenarios × 100 repeats (9 main scenarios plus the biomarker-evaluable R4RA size of 124 patients), plus two robustness checks.

All results are **simulated**. The simulator is a measuring instrument for methods; it makes no claim about real patients and supports no treatment recommendation.

![System architecture](results/figures_1080p/fig0_system_architecture.png)

## Run it

Requires Python 3.10 or later (tested with 3.13).

```bash
git clone https://github.com/Ptejas-Phd/ra-cate-benchmark.git
cd ra-cate-benchmark
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook RA_CATE_Project_Notebook.ipynb
```

Then choose **Run All**.

* **Quick inspection** (default, about 3–5 minutes): a live mini-study of 3 scenarios × 3 trials shows the whole pipeline working, and every table and figure of the full study is regenerated from the stored raw results.
* **Full reproduction**: set `RUN_FULL_STUDY = True` in Section 9.5 to rerun all 12 scenarios × 100 trials (about 35–60 minutes on one CPU).
* **What you should see**: Section 5 prints *11 of 11 calibration checks pass*, and the quick run in Section 9.5 completes in about a minute.

Seeds are derived from one `master_seed` in `CONFIG`, and the tuned settings of every scenario are saved in `results/tuned_params_*.json`; refitting with those settings reproduces the stored repeats exactly. One caveat: EconML grows the causal forest in parallel threads, so when two candidate settings score almost equally in tuning, a rerun can choose the other one (13 of 16 cells chose identical settings in three reruns). For fully repeatable tuning, start Jupyter with one forest thread:

```bash
FOREST_N_JOBS=1 jupyter notebook RA_CATE_Project_Notebook.ipynb      # slower, fully repeatable forest tuning
```

## What is in the notebook

| Section | Content |
|---|---|
| 1 | Problem statement, research questions RQ1–RQ3 and objectives O1–O5 |
| 2 | Paper evidence: every simulator input traced to the R4RA paper (with page images) |
| 3 | Setup and reproducibility settings |
| 4 | Data generation: `CONFIG` (every constant with its source), data dictionary, the simulator |
| 5 | Data validation: calibration check against R4RA (O1) |
| 6 | Exploratory data analysis of the simulated patients and the hidden answer key |
| 7 | Data preparation: analyst view versus answer key (no leakage) |
| 8 | Model building: S-learner, T-learner, causal forest, trial average; tuning on observed data only |
| 9 | Model evaluation: measures, one-trial evaluation, the repeated-trial design, live mini-study and statistical tests |
| 10 | Output analysis of the full study (RQ1–RQ3), Friedman and Nemenyi tests, robustness |
| 11 | Conclusion and future work |
| 12–13 | Reproducibility notes, references and image credits |

## Results at a glance (R4RA-sized difference; 124 = biomarker-evaluable R4RA size, 164 = all randomised)

| | PEHE, 124 | PEHE, 164 | Responders lost per 100, 124 | Responders lost per 100, 164 |
|---|---|---|---|---|
| S-learner | 17.2 | 16.9 | 6.34 | 4.42 |
| T-learner | 20.5 | 18.5 | 2.72 | 2.21 |
| **Causal forest** | **14.8** | **13.7** | 1.61 | 1.33 |
| Trial average (no model) | 16.2 | 15.8 | 2.11 | 1.46 |
| Everyone on tocilizumab (no model) | – | – | **0.82** | **0.82** |

* **RQ1:** only the causal forest beats the trial average at real trial size, and only when patients differ as much as in R4RA.
* **RQ2:** at 124 or 164 patients no method chooses drugs better than giving everyone tocilizumab (forest minus rule +0.80 and +0.51 per 100, paired 95% Monte Carlo intervals above zero). From 500 patients the forest is better, but only by 0.10–0.18 responders per 100. The T-learner invents a false subgroup in 88–90% of R4RA-sized trials where none exists.
* **RQ3:** the ranking holds with a smooth B-cell effect and with 35% B-cell-poor patients.

All results by scenario are in [`results/RESULTS.md`](results/RESULTS.md), [`results/summary_full.csv`](results/summary_full.csv) (all 12 scenarios) and [`results/regret_vs_all_tcz.csv`](results/regret_vs_all_tcz.csv) (paired decision intervals). Figures (1920 × 1080 PNG) are in [`results/figures_1080p/`](results/figures_1080p/) and tables in [`results/tables/`](results/tables/).

## Repository contents

```
ra-cate-benchmark/
├── RA_CATE_Project_Notebook.ipynb   the whole project: code, outputs and explanations
├── README.md                        this file
├── requirements.txt                 minimum package versions
├── requirements-lock.txt            exact tested versions
├── CHANGELOG.md                     what was built, milestone by milestone
├── CITATION.cff                     how to cite
├── data/                            synthetic data: CONFIG.json and one simulated 164-patient trial per scenario
├── results/                         raw results (CSV), tuned settings, summaries
│   ├── figures_1080p/               final figures, 1920 x 1080 PNG
│   └── tables/                      final tables (CSV, percentage points)
└── docs/
    ├── presentations/               IP1, IP2, IP3 and final presentation (PPTX)
    ├── literature-review/           literature review report (PDF)
    ├── report/                      project report and IEEE-format paper (PDF)
    └── video/                       presentation video
```

## Study design (ADEMP)

| | |
|---|---|
| **Aims** | RQ1: how accurately do S-learner, T-learner and causal forest recover the oracle CATE at each patient profile? RQ2: do their estimates lead to the right drug? RQ3: do the answers survive changed assumptions? |
| **Data-generating mechanism** | Seven baseline characteristics (age, sex, disease duration, CDAI, CRP, RF/ACPA, synovial B-cell score) via a Gaussian copula, distributions from R4RA Table 1. Rituximab response from a logistic model calibrated to R4RA; tocilizumab response = rituximab probability + τ(x) on the risk-difference scale. 1:1 randomisation. |
| **Estimand** | τ(x) = P(CDAI50% at week 16 \| x, tocilizumab) − P(CDAI50% at week 16 \| x, rituximab): a conditional expected difference (oracle CATE in the simulator), not an individual's realised effect |
| **Methods** | S-learner and T-learner (gradient boosting, tuned by 5-fold cross-validated log loss), causal forest (EconML `CausalForestDML`, tuned with `tune()`: R-score on a held-out 30% validation split); reference: the trial's average effect for everyone. Tuned on observed data only. |
| **Performance measures** | PEHE, bias of the average, spread ratio; correct-drug rate, expected responders lost per 100 (regret), false-subgroup rate. 100 repeats per scenario, each scored on 5,000 new patients; paired Monte Carlo intervals for regret against everyone-on-tocilizumab. |

Scenarios: no / moderate / strong difference between patients × 164, 500, 1,000 patients (the nine main scenarios, fixed in advance), plus 124 patients for each level: R4RA randomised 164, but only 124 had an RNA-sequencing B-cell result (33 + 30 + 32 + 29), so 164 assumes a biomarker result for everyone. All share the same average benefit (about +12.8 points); *strong* reproduces the R4RA B-cell contrast (+26.1 points in B-cell-poor, −1.7 in B-cell-rich patients).

## Data

Everything is synthetic. The only real-world inputs are published summary numbers from R4RA (Humby et al., *Lancet* 2021; doi:10.1016/S0140-6736(20)32341-2), each cited in the notebook's `CONFIG` (also saved as [`data/CONFIG.json`](data/CONFIG.json)). No patient-level data is used. See [`data/README_DATA.md`](data/README_DATA.md).

## Limitations

* Covariate correlations and weak prognostic effects are not reported by R4RA; they are stated assumptions in `CONFIG`.
* The B-cell effect is taken from a secondary RNA-sequencing subgroup analysis of one trial whose primary (histology) comparison was not significant; it is a simulation hypothesis, not a validated biomarker. The subgroup response rates are not varied within their confidence intervals.
* The B-cell class is assumed known without error for every simulated patient; missing or misclassified biomarkers are not modelled.
* The calibration check confirms that the simulator reproduces its R4RA inputs; it is not an independent validation against new data.
* Binary outcome, two drugs, three methods.

## Citation

If you use this benchmark, please cite it using [CITATION.cff](CITATION.cff) (GitHub shows a "Cite this repository" button).
