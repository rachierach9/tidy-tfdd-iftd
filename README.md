# Tidy IFTD

An R Markdown notebook that tidies the Transboundary Freshwater Dispute Database's
(TFDD) International Freshwater Treaties Database (IFTD). It standardizes naming
conventions (columns, basins, countries, document names), converts dates to
ISO 8601, and recodes agreement characteristics and features into analysis-ready
columns.


**Read the rendered notebook:** https://github.com/rachierach9/tidy-tfdd-iftd/blob/main/2026-iftd-tidy-git.Rmd


## Data
Download the IFTD from the
[TFDD at Oregon State University](https://transboundarywaters.ceoas.oregonstate.edu/international-freshwater-treaties-database).
Save the sheet as CSV, name it `MasterTreatiesDB_20231014_original.csv` (to match current code, or rename all), and put it
in `tidy-iftd-data/`. Please cite OSU's work.

## Run it
Open `tidy-iftd-git.Rproj`, then knit (set to html) `2026-iftd-tidy-git.Rmd`.
Required packages: tidyverse, haven, janitor, here.

## Cite
Urban, R. (2026). *Tidy Documentation of the International Freshwater Treaties
Database (IFTD)*. Version 1. GitHub. https://github.com/rachierach9/tidy-tfdd-iftd

## Notes
- Part of my dissertation research. Dissertation-specific tidying is not yet public. 

- I created two date columns in Excel *before* reading into R ("date_signed_iso" and "date_signed_iso_text"; later a third "raw" was created in R for further tracking), but determined it was too cumbersome and risky (overall) to clean in Excel.