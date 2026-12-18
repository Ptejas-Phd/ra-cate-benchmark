# Results - full grid (O2-O4) and robustness (O5) - SIMULATED DATA

> **Update 12 Dec 2026 (after external review):** three 124-patient scenarios and paired decision intervals were added; see the section *Added after the external review* at the end. The tables below are the nine main scenarios, unchanged.

9 scenario cells + 4 robustness cells + effect-tuned S-learner variant; 100 replications each; independent
5,000-patient test set per replication. Monte Carlo SEs in `summary_full.csv` (PEHE MCSE <= 0.005 everywhere).
"Trial average" = the trial's overall difference in response rates applied to every patient (reference).
"Everyone tocilizumab" = regret of giving every patient tocilizumab (the rule a trial average supports).

## O1 - calibration: 11/11 checks pass in the main design and in both robustness variants.

## RQ1 / O3 - per-patient error (PEHE; lower is better)
| Difference | n | S-learner | T-learner | Causal forest | Trial average |
|---|---|---|---|---|---|
| None     | 164 | 0.074 | 0.168 | 0.097 | **0.055** |
| None     | 500 | 0.063 | 0.102 | 0.052 | **0.033** |
| None     | 1000| 0.065 | 0.075 | 0.051 | **0.027** |
| Moderate | 164 | 0.122 | 0.171 | 0.107 | **0.101** |
| Moderate | 500 | 0.098 | 0.125 | 0.081 | **0.080** |
| Moderate | 1000| 0.088 | 0.097 | 0.077 | **0.076** |
| Strong   | 164 | 0.169 | 0.185 | **0.137** | 0.158 |
| Strong   | 500 | 0.157 | 0.120 | **0.107** | 0.145 |
| Strong   | 1000| 0.156 | 0.098 | **0.093** | 0.142 |

Causal forest ranked best of the three methods in 8/9 cells (Friedman p < 0.001 in every cell; S-learner ranked best only in None, n = 164).
Strong difference: forest beats the trial average by 13% (164), 26% (500), 35% (1000); T-learner only from 500 (17%, 31%); S-learner never.
Moderate difference (half of R4RA): no method beats the trial average at any size up to 1,000.
S-learner flattens differences (spread ratio 0.006-0.07); T-learner exaggerates them at small n (1.2-2.2).

## RQ2 / O4 - decisions
Regret = responders lost per 100 patients vs the best possible choice.
| Difference | n | S | T | Forest | Trial-average rule | Everyone tocilizumab |
|---|---|---|---|---|---|---|
| None     | 164 | 1.41 | 2.89 | 1.28 | 0.64 | 0.00 |
| Moderate | 164 | 4.75 | 2.39 | 0.98 | 0.77 | 0.00 |
| Strong   | 164 | 4.42 | 2.21 | 1.33 | 1.46 | 0.82 |
| Strong   | 500 | 1.47 | 0.94 | 0.72 | 0.82 | 0.82 |
| Strong   | 1000| 0.82 | 0.72 | **0.64** | 0.82 | 0.82 |

False-subgroup rate (no true difference; method recommends rituximab to >= 10% of patients):
T-learner 88% / 44% / 13%; forest 29% / 4% / 2%; S-learner 11% / 4% / 1% at n = 164 / 500 / 1,000.

## RQ3 / O5 - robustness (strong difference)
| Variant | n | S | T | Forest | Trial average | Forest regret | Everyone-TCZ regret |
|---|---|---|---|---|---|---|---|
| Main (step, 52% B-cell poor) | 164 | 0.169 | 0.185 | **0.137** | 0.158 | 1.33 | 0.82 |
| Main | 1000 | 0.156 | 0.098 | **0.093** | 0.142 | 0.64 | 0.82 |
| Smooth B-cell effect | 164 | 0.179 | 0.178 | **0.137** | 0.172 | 1.84 | 1.80 |
| Smooth B-cell effect | 1000 | 0.111 | 0.116 | **0.081** | 0.156 | 0.97 | 1.81 |
| B-cell poor 35% | 164 | 0.149 | 0.214 | **0.137** | 0.151 | 1.67 | 1.12 |
| B-cell poor 35% | 1000 | 0.124 | 0.118 | **0.089** | 0.137 | 0.79 | 1.12 |
Causal forest ranked best in all 6 robustness cells (Friedman p < 0.001).

Effect-tuned S-learner (R-loss): strong n = 164 PEHE 0.160 (vs 0.169), n = 1000 0.096 (vs 0.156).
Its flattening at trial size is not a tuning artefact; at 1,000 patients tuning for the effect matters.

## Answer to the research question
At the size of a real biologic trial (~164 patients), per-patient machine-learning estimates for rituximab vs
tocilizumab are trustworthy only in a narrow case: causal forest, and a patient-to-patient difference as large as
R4RA reported - and even then they do not lead to better drug choices than giving everyone tocilizumab.
With half that difference, no method beats the trial average even at 1,000 patients. The T-learner invents
subgroups in most small trials and should not be used at this scale. Findings hold under all robustness variants.

## Added after the external review (12 Dec 2026)

**124 patients** = the R4RA patients with an RNA-sequencing B-cell result (33 + 30 + 32 + 29); 164 assumes a biomarker result for everyone. Tables: `tables/rq_124_patients.csv`.

| Difference, n = 124 | S-learner | T-learner | Causal forest | Trial average | Everyone tocilizumab |
|---|---|---|---|---|---|
| PEHE, none (points) | 10.0 | 22.4 | 10.4 | **7.6** | – |
| PEHE, moderate | 13.0 | 19.4 | 11.3 | **10.4** | – |
| PEHE, strong | 17.2 | 20.5 | **14.8** | 16.2 | – |
| Responders lost per 100, strong | 6.34 | 2.72 | 1.61 | 2.11 | **0.82** |
| False-subgroup rate, none | 46% | 90% | 23% | 10% | – |

Causal forest ranked best in all three 124-patient cells (Friedman p < 0.001); Nemenyi: forest vs S-learner not significant with no difference (p = 0.50). Across all 12 scenarios the forest ranks best in 11. Largest PEHE MCSE: 0.57 points (0.46 in the main nine).

**Paired decision intervals** (strong difference; forest regret minus everyone-tocilizumab regret, same trials; mean and 95% Monte Carlo interval; `regret_vs_all_tcz.csv`, `tables/rq2_regret_paired_vs_everyone_tcz.csv`):

| n | Forest − everyone TCZ (per 100) | 95% interval | Trials where forest is better |
|---|---|---|---|
| 124 | +0.80 | 0.35 to 1.24 | 28% |
| 164 | +0.51 | 0.15 to 0.87 | 34% |
| 500 | −0.10 | −0.15 to −0.05 | 63% |
| 1,000 | −0.18 | −0.21 to −0.15 | 92% |

So at R4RA size no method beats the simple rule; from 500 patients the forest is better, but only by 0.10–0.18 responders per 100 (about one responder per 550–1,000 patients). Robustness (forest − everyone TCZ): smooth effect +0.04 (−0.17 to 0.26) at 164 and −0.84 (−0.92 to −0.75) at 1,000; 35% B-cell poor +0.55 (0.22 to 0.88) at 164 and −0.33 (−0.38 to −0.28) at 1,000.

**Calibration** now also requires Q1 and Q3 within ±10% of R4RA (largest deviation 4.9%, CRP Q3 25.7 vs 27.0) and labels each row as an input, a solved target or a scenario value. It is a check that the simulator reproduces its inputs, not an independent validation. R4RA's B-cell pattern is a secondary RNA-seq finding; the primary, histology-based comparison was not significant.
