# Replication of Study 2 from Markowitz (2024, *PNAS Nexus*)

This repository contains the experiment, anonymized data, analysis code, and report for a replication of 
Study 2 in Markowitz (2024), "From complexity to clarity: How AI enhances perceptions of scientists and the public's understanding of science." 
Participants read AI-generated and human-written summaries of five PNAS papers and rated how trustworthy the scientist who wrote each summary seemed. 
The project is part of UCSD's PSYC 201A with Dr. Bria Long. The study was pre-registered at <https://aspredicted.org/zq9qv4>.

`index.html` and `stimuli.js` make up the jsPsych experiment that was run on the university's subject pool. 
`demo_index.html` is a demo version hosted at <https://sisegall.github.io/markowitz2024/demo_index.html>. 
The stimuli are the original summary pairs from the study's OSF page (<https://osf.io/64am3/>).

`data/raw/main/` contains one anonymized CSV per participant in the main study, with no personal identification. Pilot data are not included.

`analysis/` contains the analysis code. `analyze-ratings.qmd` runs the pre-registered confirmatory test, 
`other-study2-outcomes.qmd` runs the other Study 2 ratings, and `demographics.qmd` describes the sample. 
The files starting with `_` hold the shared code that these files and the report pull in.

`writeup/` contains the replication report (`Replication Report.qmd` and the rendered PDF).

`original_paper/` contains the original article and its supplementary materials.

To reproduce the analyses, open `markowitz2024.Rproj` in RStudio, run `renv::restore()` to install the package versions in `renv.lock`, 
and render `writeup/Replication Report.qmd`.