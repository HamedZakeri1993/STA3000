Simulation Study — Barber & Candès (2015)
STA3000 II | University of Toronto, Department of Statistical Sciences
Reproducible simulation study accompanying the course report on Controlling the False Discovery Rate via Knockoffs.

Files
FileDescriptionexpA_results.rdsStress test A: ρ × A — joint effect of correlation and amplitude (k=30 fixed)expB_results.rdsStress test B: k × A — joint effect of sparsity and amplitude (ρ=0 fixed)expC_results.rdsStress test C: k × ρ — joint effect of sparsity and correlation (A=3.5 fixed)thresh_exp1_results.rdsThreshold study 1: q × ρ (k=30, A=3.5 fixed)thresh_exp2_results.rdsThreshold study 2: q × A (k=30, ρ=0 fixed)thresh_exp3_results.rdsThreshold study 3: q × k (A=3.5, ρ=0 fixed)stress_test_experiments_STA3000.RmdProduces expA/B/C. Cells 8–10 are independent and can be run separately.threshold_experiments_STA3000.RmdProduces thresh_exp1/2/3. Cells 8–10 are independent and can be run separately.

Setup

n = 3000, p = 1000, q = 0.20, 50 trials per grid point, 7 parallel cores
Construction: create.fixed + stat.glmnet_lambdasmax — the paper's original fixed-X construction and statistic (Section 2.3)
Methods compared: Knockoff (offset=0), Knockoff+ (offset=1), BHq on OLS p-values


Reload and plot
r# Load any experiment and run Cell 11 onward in the corresponding Rmd
d <- readRDS("expA_results.rds")
Cell 11 in each .Rmd auto-detects which .rds files exist — you do not need all three to plot.

Notes

q variation is free — W statistics are computed once per trial; all q thresholds are applied to the same W vector at zero extra cost.
KO = KO+ at high power or large k is mathematically expected — the +1 correction in the Knockoff+ threshold is negligible when the number of selections is large.
Warnings at ρ ≥ 0.8 are non-fatal — create.fixed falls back to the equivariant construction (Section 2.1), which also carries a valid FDR guarantee.
BHq at high correlation collapses in power — a genuine finding, not a numerical artefact. OLS z-scores under AR(1) correlation violate BHq's independence assumption.


Reference
Barber, R. F. and Candès, E. J. (2015). Controlling the false discovery rate via knockoffs. Annals of Statistics, 43(5), 2055–2085.
