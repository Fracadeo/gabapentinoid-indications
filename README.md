# Indications of gabapentin and pregabalin from Norwegian registries

R code of my master's thesis in Biostatistics (University of Milano-Bicocca), carried out during an Erasmus traineeship at the University of Oslo.

The question is: for which diagnoses are gabapentin and pregabalin started? The data are Norwegian health registries (prescriptions NorPD, hospitals NPR, primary care KUHR) in the OMOP Common Data Model. The design is a nested case-control study in new users 2019-2023, with risk-set matching.

## Contents

- `gabapentinoid_indications_pipeline.Rmd`: one R Markdown file, run chunk by chunk:
  1. connection to the OMOP CDM database (`DBI`, `RPostgres`, `CDMConnector`);
  2. cohorts of new users, attrition table and descriptives;
  3. risk-set matching of the cases (1:1 and up to 1:4) with quality checks;
  4. diagnoses before the index date by source and most frequent codes;
  5. switching between the two drugs (Sankey);
  6. analysis of the matched sample: ORs of positive and negative controls, screening with six penalised regressions (LASSO, Ridge, Elastic Net, SLOPE, L0, Dantzig), causal discovery (`bnlearn`, `pcalg`), double machine learning with conditional logistic regression, comparison of the methods.
- `docs/`: the same code as a Word and a PDF document.
- `protocol/`: the study protocol, updated to the analysis as it is run now (R Markdown and Word).

Knitting with the default `params: run: false` gives a document with the code only; `run: true` runs the analysis (inside TSD).

## Data

Individual-level data are in the secure TSD environment of the University of Oslo and are not included. The code reads user, password and schemas from environment variables (`CDM_USER`, `CDM_PASSWORD`, `CDM_HOST`, `CDM_PORT`, `CDM_SCHEMA`, `CDM_WRITE_SCHEMA`, `DIR_TESI`), for example in `~/.Renviron`.
