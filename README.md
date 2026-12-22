# Tidy IFTD

An R Markdown notebook that tidies the Transboundary Freshwater Dispute Database's
(TFDD) International Freshwater Treaties Database (IFTD). It standardizes naming
conventions (columns, basins, countries, document names), converts dates to
ISO 8601, and recodes agreement characteristics and features into analysis-ready
columns.


**Read the [notebook](https://github.com/rachierach9/tidy-tfdd-iftd/blob/main/2026-iftd-tidy-git.Rmd) OR view via [web](https://01a29f9b-f31f-eb43-25b5-bdf04785df15.share.connect.posit.cloud/) (recommended)** 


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
Database (IFTD): Standardizing the Transboundary Freshwater Dispute Database’s IFTD*. Version 1. GitHub. https://github.com/rachierach9/tidy-tfdd-iftd

OR 

Urban, R. (2026). *Tidy Documentation of the International Freshwater Treaties
Database (IFTD): Standardizing the Transboundary Freshwater Dispute Database’s IFTD*. Version 1. Posit Connect Cloud. https://01a29f9b-f31f-eb43-25b5-bdf04785df15.share.connect.posit.cloud/

## Notes
- Part of my dissertation research. Dissertation-specific tidying is not yet public. 

- I created two date columns in Excel *before* reading into R ("date_signed_iso" and "date_signed_iso_text"; later a third "raw" was created in R for further tracking), but determined it was too cumbersome and risky (overall) to clean in Excel.