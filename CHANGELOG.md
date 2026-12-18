# Changelog

All notable work on this project, milestone by milestone. All data and results are simulated.

## 1.0.1 (18 December 2026)

### Project report
- `docs/report/Project_Report_Prabhu_Tejas.pdf`: wording revised in plainer language; every number, table, figure and reference unchanged. Amrita logo on the front page; A4 paper; still 16 pages.

## 1.0.0 (18 December 2026)

### The project notebook
- `RA_CATE_Project_Notebook.ipynb`: the whole project in one Jupyter notebook, 13 sections from the problem statement and the R4RA evidence to the conclusions; runs top to bottom with 0 errors; all outputs saved.
- Configuration (`CONFIG`): every constant with its published source, or labelled as an ASSUMPTION or a design choice.
- Simulator: seven baseline characteristics (Gaussian copula), response on rituximab calibrated to R4RA, true benefit τ(x) with three levels of difference between patients.
- Calibration check against R4RA: 11 of 11 checks pass (seven published baseline summaries used as inputs, four subgroup response rates matched by construction).
- Methods: S-learner and T-learner (gradient boosting), causal forest (EconML `CausalForestDML`), trial average; tuned on observed data only.
- Experiment runner: 12 scenarios (none / half-R4RA / R4RA-sized difference × 124, 164, 500, 1,000 patients) × 100 trials, each scored on 5,000 new patients; two robustness variants (smooth B-cell effect, 35% B-cell poor).
- Analysis: PEHE, bias, spread, correct drug, regret with paired Monte Carlo intervals, false subgroups; Friedman and Nemenyi tests.

### Results
- `results/`: raw results of the full study and the robustness runs (CSV), tuned settings of every scenario, summaries, final tables and 1920 × 1080 figures.
- `data/`: `CONFIG.json` and one simulated 164-patient trial per scenario (analyst view and answer key).

### Documents
- `docs/`: IP1, IP2, IP3 and final presentations, the literature review report, the project report and the IEEE-format paper.
