R code for the manuscript "Effective Spectrum-Based Antibiotic Resistance Index for Monitoring Resistance in Gram-Negative Bacilli"

Files included in abx_resistance_index GitHub:

01_clean_GNB.Rmd: cleans culture microbe names and selects Gram-negative bacilli
02_MICE.Rmd: performs Multiple Imputation by Chained Equations by GNB species to fill in missing antibiotic susceptibility results
03_calculate_AES_ARI.Rmd: calculates antibiotic effective spectrum (AES) and antibiotic resistance index (ARI)
04_figures.Rmd: creates figures and supplemental figures included in manuscript