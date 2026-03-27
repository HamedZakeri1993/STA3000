# Simulation Study — Barber & Candès (2015)

![Language](https://img.shields.io/badge/language-R-276DC3?style=flat-square&logo=r)
![Status](https://img.shields.io/badge/status-complete-brightgreen?style=flat-square)
![Course](https://img.shields.io/badge/course-STA3000%20II-002A5C?style=flat-square)

**University of Toronto — Department of Statistical Sciences**

Reproducible simulation study accompanying the course report on  
[*Controlling the False Discovery Rate via Knockoffs*](https://doi.org/10.1214/15-AOS1337) — Barber & Candès (2015).

---

## 📁 Files

### Results

| File | Experiment | Fixed |
|---|---|---|
| `expA_results.rds` | Stress test A: `rho` × `A` | `k = 30` |
| `expB_results.rds` | Stress test B: `k` × `A` | `rho = 0` |
| `expC_results.rds` | Stress test C: `k` × `rho` | `A = 3.5` |
| `thresh_exp1_results.rds` | Threshold study: `q` × `rho` | `k = 30`, `A = 3.5` |
| `thresh_exp2_results.rds` | Threshold study: `q` × `A` | `k = 30`, `rho = 0` |
| `thresh_exp3_results.rds` | Threshold study: `q` × `k` | `A = 3.5`, `rho = 0` |

### Scripts

| File | Produces |
|---|---|
| `stress_test_experiments_STA3000.Rmd` | `expA/B/C_results.rds` — Cells 8–10 are independent |
| `threshold_experiments_STA3000.Rmd` | `thresh_exp1/2/3_results.rds` — Cells 8–10 are independent |

---

## ⚙️ Setup

```
n = 3000   p = 1000   q = 0.20   trials = 50   cores = 7
```

| Component | Choice | Justification |
|---|---|---|
| Construction | `create.fixed` | Fixed-X knockoffs — matches 2015 paper exactly |
| Statistic | `stat.glmnet_lambdasmax` | Paper's original (Section 2.3) |
| Methods | Knockoff, Knockoff+, BHq | `offset = 0`, `offset = 1`, OLS p-values |

---

## 📊 Reload and plot

```r
# Load one experiment and run Cell 11 onward in the corresponding Rmd
d <- readRDS("expA_results.rds")
```

> Cell 11 in each `.Rmd` auto-detects which `.rds` files exist —
> you do not need all three to run the plotting cells.

---

## 📝 Notes

> **q variation is free.**
> W statistics are computed once per trial. All q thresholds are applied
> to the same W vector in microseconds — a 5-point q grid costs the same as a 1-point grid.

> **KO = KO+ at high power or large k is expected.**
> The +1 correction in the Knockoff+ threshold is negligible when the
> number of selections is large. This is not a construction failure.

> **Warnings at rho ≥ 0.8 are non-fatal.**
> `create.fixed` falls back to the equivariant construction (Section 2.1),
> which also carries a valid FDR guarantee.

> **BHq power collapse at high correlation is a finding, not an artefact.**
> OLS z-scores under AR(1) correlation violate BHq's independence assumption,
> causing extreme conservatism.

---

## 📖 Reference

Barber, R. F. and Candès, E. J. (2015). Controlling the false discovery rate via knockoffs.
*Annals of Statistics*, **43**(5), 2055–2085.
[https://doi.org/10.1214/15-AOS1337](https://doi.org/10.1214/15-AOS1337)
