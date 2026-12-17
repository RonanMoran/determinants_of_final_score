# ECON30520 — Final Project
### Determinants of Economics Students' Final Exam Scores

This repository contains the full Quarto project for my ECON30520 (R for Economists) assignment, which received an A-.
The analysis explores the determinants of university economics students' final exam performance using:

- **OLS regressions** with diagnostic checks
- **Generalized Additive Models (GAMs)** to capture non-linear effects
- **Random forest machine learning models** to assess variable importance
- **Data cleaning, visualisation and diagnostics in R**

The project uses a dataset of 856 students with variables covering academic performance, demographics, attendance and standardised test scores.

**Main finding:** college GPA, high school GPA and ACT composite score are the strongest predictors of final exam score, while gender, attendance and parental education play an insignificant role.

---

## Repository structure

| File | Description |
|---|---|
| `ECON30520-Project.qmd` | Quarto source: all code and write-up |
| `ECON30520-Project.html` | Rendered report (open in a browser to read without running anything) |
| `ECON30520-Project.pdf` | PDF version of the report |
| `ECON30520-Project_files/` | Figures and supporting files for the HTML report |
| `references.bib` | Bibliography |
| `tinytable_assets/` | Table assets used by the report |

## Data

The data is the `econmath` dataset from the [`wooldridge`](https://cran.r-project.org/package=wooldridge) R package (856 students taking an introductory economics course), which accompanies Wooldridge's *Introductory Econometrics*. It is loaded directly in the code, so no separate data file is needed.

## How to run

1. Install R (4.x), RStudio and [Quarto](https://quarto.org/).
2. Install the required packages:

```r
install.packages(c(
  "tidyverse", "dplyr", "readr", "modelsummary", "GGally", "ggfortify",
  "wooldridge", "mgcv", "patchwork", "randomForest", "randomForestExplainer"
))
```

3. Open `ECON30520 Project.Rproj` in RStudio and click **Render**, or from a terminal run:

```bash
quarto render ECON30520-Project.qmd
```
