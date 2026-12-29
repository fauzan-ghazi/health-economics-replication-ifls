# health-economics-replication-ifls

Replication code for data cleaning and empirical analysis using Indonesian Family Life Survey (IFLS) data for a health economics research project.

## Scope & Repository Status

This repository is dedicated exclusively to **data cleaning** and **data analysis** scripts. No raw microdata or survey questionnaires are redistributed here.

> **Note (Work in Progress):** This codebase is maintained on an ongoing basis and may be updated periodically as the author refines and corrects the scripts to ensure consistency and smooth execution.

## Data Availability & Using IFLS Only

* **IFLS Waves 4 (2007) and 5 (2014):** Raw microdata and survey questionnaires (including the pre-constructed IFLS 4 per capita expenditure file, `pce07nom.dta`) are publicly accessible free of charge upon registration through the RAND Corporation: https://www.rand.org/health/surveys/FLS/IFLS.html
* **Auxiliary Data (PODES 2008 & 2014):** During model development, the author explored multiple auxiliary datasets to identify the preferred specification, including restricted village-level microdata from *Pendataan Potensi Desa* (PODES) 2008 and 2014 published by Statistics Indonesia (BPS). Because these are licensed data, they are not included in this repository.
* **Note on Data Appending & IFLS-Only Replication:** Due to iterative testing with multiple data sources, parts of the data-appending script have not yet been fully cleaned up or adjusted. Researchers who wish to use **IFLS data only** can run the IFLS 4 and IFLS 5 data-cleaning scripts directly (commenting out or skipping the auxiliary PODES merge step), merge/append the cleaned wave datasets, and proceed straight to the analysis script.

## Script Overview

1. `00_prepare_podes.do` *(optional/auxiliary)* — Imports and aggregates village-level PODES 2008 and 2014 data to the district (*kabupaten/kota*) level.
2. `01_prepare_ifls4.do` — Cleans and constructs individual- and household-level variables from IFLS 4 (2007).
3. `02_prepare_ifls5.do` — Cleans and constructs individual- and household-level variables from IFLS 5 (2014), including manual per capita expenditure (PCE) construction replicated from earlier-wave PCE code (see note below).
4. `03_append_ifls.do` — Appends the cleaned IFLS 4 and IFLS 5 datasets and constructs the pooled and panel analytical subsamples *(subject to ongoing cleanup)*.
5. `04_main_and_heterogeneity.do` — Runs the main estimations (OLS, Poisson AME/IRR, LPM, Probit AME), dose-response tests, subgroup heterogeneity analyses, cross-tabulations, *t*-tests, and ANOVA.

## Note on IFLS 5 Per Capita Expenditure (PCE) Construction

Because an official pre-constructed Per Capita Expenditure (PCE) dataset is not available for IFLS Wave 5 (2014)—unlike Wave 4 (2007), which provides `pce07nom.dta`—the PCE variable in `02_prepare_ifls5.do` was constructed manually by replicating the procedure from the PCE replication code of earlier IFLS waves. Researchers who wish to inspect or verify the reference PCE replication code can find it after logging in to the RAND Corporation website and navigating to the IFLS data download section: https://www.rand.org/health/surveys/FLS/IFLS.html

## Software Requirements

* **Stata** (version 14 or newer recommended for the refactored scripts)
* **User-written package:** `estout` (install via `ssc install estout, replace`)

## Note on Output Tables

The `.rtf` table files exported by the analysis scripts contain **raw estimation outputs** and are **not automatically formatted to match the final journal layout**. Tables presented in the manuscript were compiled manually by inputting the estimation results and selecting the relevant variables from these script outputs.
