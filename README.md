# GDSC2 Drug Response – Exploratory Data Analysis

An exploratory analysis of the GDSC2 fitted dose-response dataset (242,036 cell line–drug measurements), focused on three questions: **how reliable are the response metrics, how do they relate to each other, and how does in-vitro drug sensitivity differ across cancer types?**

> All findings describe **relative drug sensitivity in cancer cell-line models**. They are not statements about clinical effectiveness or patient outcomes.

---

## 1. Project Overview

The Genomics of Drug Sensitivity in Cancer (GDSC) project screens cancer cell lines against a large panel of compounds and fits a dose-response curve to each cell line–drug pair. This project does not model the data; it examines it critically before anyone relies on it:

- Is the dataset structurally sound, and where is it uneven?
- How do the four response metrics (`LN_IC50`, `AUC`, `Z_SCORE`, `RMSE`) behave, and how much can each one be trusted?
- What does the data say about differences in drug response across cancer types, using five selected drugs as a case study?

The full analysis is in [`drug_response.ipynb`](drug_response.ipynb). This README summarises what it found and why it matters.

## 2. Research Questions

1. **Data quality:** Are there missing values, duplicates, or identifier problems that would distort drug-level analysis?
2. **Metric behaviour:** What are the distributions of `LN_IC50`, `AUC`, `Z_SCORE` and `RMSE`, and are extreme values errors or biology?
3. **IC50 reliability:** How often does the fitted IC50 fall outside the concentration range that was actually tested?
4. **Metric relationships:** How strongly do `LN_IC50`, `AUC`, `Z_SCORE` and `RMSE` relate to each other, and is that consistent across individual drugs?
5. **Cancer-type differences:** For five drugs with broad coverage and heterogeneous response (Navitoclax, PD0325901, Trametinib, Gemcitabine, Dasatinib), which cancer types look relatively sensitive or resistant in vitro?

## 3. Dataset

| Property | Value |
|---|---|
| File | `GDSC2_fitted_dose_response_27Oct23.xlsx` |
| Rows × columns | 242,036 × 16 |
| Cell line models | 969 |
| Cancer types | 42 |
| Drug screens (`DRUG_ID`) | 295 (286 unique drug names) |

Key variables: `LN_IC50` (natural log of the fitted IC50), `AUC` (area under the dose-response curve), `Z_SCORE` (LN_IC50 standardised within each drug), `RMSE` (curve-fit error), plus `MIN_CONC` / `MAX_CONC` (tested concentration range), `CANCER_TYPE`, `DRUG_NAME`, `DRUG_ID`, `PUTATIVE_TARGET` and `PATHWAY_NAME`.

**Reading the metrics:** lower `LN_IC50` and lower `AUC` indicate greater in-vitro sensitivity. `Z_SCORE` expresses how a cell line responds relative to other cell lines tested with the *same* drug. `RMSE` describes curve-fitting quality, not sensitivity.

**The original Excel file is not included in this repository.** To reproduce the analysis, obtain the file from the GDSC project and place it in the project folder. The notebook reads a CSV copy (`GDSC2_fitted_dose_response_27Oct23.csv`); the one-time Excel-to-CSV conversion is included in the notebook as commented-out code.

## 4. Tools and Libraries

- **Python** in a **Jupyter Notebook**
- **pandas**, **NumPy** – data handling and summaries
- **Matplotlib**, **seaborn** – visualisation
- **SciPy** (`pearsonr`, `spearmanr`) – correlation analysis

## 5. Data Quality Assessment

| Check | Result |
|---|---|
| Missing values | Only `PUTATIVE_TARGET` is affected: 27,155 rows (11.22%) |
| Exact duplicate rows | 0 |
| Duplicate (cell line, `DRUG_ID`) pairs | 0 |
| Cell line name ↔ Sanger model ID | One-to-one |
| Impossible concentrations (`MIN_CONC` > `MAX_CONC`) | None |
| Drug names with two `DRUG_ID`s | 9 drugs (Acetalax, Dactinomycin, Docetaxel, Fulvestrant, GSK343, Oxaliplatin, Selumetinib, Ulixertinib, Uprosertib) |

Two structural issues shaped the rest of the analysis:

- **Duplicate drug names are not duplicates.** For the nine drugs above, the two `DRUG_ID`s differ in tested concentration range and/or number of cell lines. Grouping by name would create 6,288 repeated (cell line, drug name) pairs and mix different screens, so **`DRUG_ID` is used as the drug key** for drug-level analysis. For example, Docetaxel looks like it was tested on 968 cell lines by name, but its two screens covered 967 (ID 1007) and 670 (ID 1819).
- **The cell line × drug matrix is incomplete.** Cell lines were tested in between 12 and 295 screens, and the number of cell lines per drug screen ranges from 225 to 969 (median 893). Cancer-type coverage is also uneven, from 88 models for Non-Small Cell Lung Carcinoma down to 4 for Biliary Tract Carcinoma.

## 6. Analytical Approach

The analysis followed these steps:

1. **Data selection and quality assessment:** The GDSC2 dataset was examined for missing values, duplicate records, identifier consistency, drug-screen coverage, and cancer-type distribution.

2. **Drug selection:** Five compounds were selected from 295 drug screens based on two criteria: cell-line coverage and variability in `LN_IC50`, measured using standard deviation and interquartile range (IQR). The selected compounds were PD0325901, Trametinib, Navitoclax, Gemcitabine, and Dasatinib.

3. **Cancer-type selection:** Cancer types were included only if at least 30 cell lines had been tested with each of the five selected drugs. This resulted in ten cancer types and 477 cell lines, of which 469 had data for all five drugs.

4. **Relative drug sensitivity:** For each cancer type–drug combination, relative sensitivity was calculated as the difference between the median `LN_IC50` of that cancer type and the median `LN_IC50` across all analyzed cell lines for the same drug. Negative values indicated greater relative sensitivity, whereas positive values indicated lower relative sensitivity.

5. **Statistical testing:** Differences among cancer types were assessed separately for each drug using the Kruskal–Wallis test. Each cancer type was subsequently compared with all remaining cancer types using one-versus-rest Mann–Whitney U tests, resulting in 50 comparisons (10 cancer types × 5 drugs).

6. **Multiple-testing correction and effect sizes:** All p-values were adjusted simultaneously using the Benjamini–Hochberg false discovery rate (FDR) procedure. Effect sizes were evaluated using rank-biserial correlation (r).

7. **Robustness assessment:** Area under the dose-response curve (AUC) was used as an alternative drug response measure to examine whether the observed patterns were consistent across response metrics.
   

## 7. Key Findings

### 7.1 Most fitted IC50 values lie beyond the tested concentration range

Converting `LN_IC50` back to IC50 and comparing it with the tested range shows a strong asymmetry:

- **71.81%** of all measurements (173,805 rows) have an estimated IC50 **above** `MAX_CONC`, meaning 50% inhibition was not reached within the tested range.
- Only **0.31%** (740 rows) fall **below** `MIN_CONC`.
- At the drug level the pattern is widespread but uneven: the mean proportion is about 72%, the median about 84%, and it ranges from 0.3% to 100%. At least ten screens (for example VTP-B, SL0101, GSK343 and Cyclophosphamide) have 100% of their IC50 values above the maximum tested concentration.

**Why it matters:** for the large resistant majority, `LN_IC50` is a model extrapolation rather than a measured potency. This is the most important caveat for interpreting any IC50-based ranking in this dataset.

### 7.2 The four metrics have very different shapes, and extreme values are mostly signal

- `LN_IC50` has a mean (2.82) below its median (3.24) and `AUC` has a mean (0.883) below its median (0.944), i.e. both are negatively skewed. `RMSE` has the opposite pattern (mean 0.083, median 0.076). `Z_SCORE` is centred on zero with a standard deviation of about 1.
- The IQR rule flags 4.77% of `LN_IC50` values (11,543 rows), **88% of them on the low, sensitive side** (10,138 low vs 1,405 high), as well as 8.29% of `AUC`, 1.24% of `Z_SCORE` and 2.25% of `RMSE` values.
- Inspecting the most extreme rows showed that very low `LN_IC50` and very low `AUC` occur together, which is consistent with strong in-vitro sensitivity rather than data errors. They were therefore retained.
- `RMSE` never exceeds about 0.30. This matches the GDSC documentation that curves with `RMSE` above 0.3 were excluded before release, so the dataset's worst fits were already filtered out.

### 7.3 LN_IC50 and AUC agree, but pooled correlations hide drug-specific behaviour

| Pair | Pooled (all rows) | Within five high-coverage drugs |
|---|---|---|
| `LN_IC50` – `AUC` | Pearson 0.76, Spearman 0.76 | Pearson 0.83–0.98, Spearman 0.82–0.995 |
| `LN_IC50` – `Z_SCORE` | Pearson 0.51, Spearman 0.57 | exactly 1.00 |
| `AUC` – `Z_SCORE` | Pearson 0.44, Spearman 0.45 | same as `LN_IC50` – `AUC` (0.83–0.98) |
| `LN_IC50` – `RMSE` | Pearson −0.43 | **−0.64 to +0.31, depending on the drug** |

- The correlation within each drug is higher than the pooled value for all five drugs examined. The scatter plots show why: each drug traces its own curve, so pooling them blurs the relationship.
- `Z_SCORE` is a within-drug standardisation of `LN_IC50`, so its correlation with `LN_IC50` is exactly 1 inside a drug (an expected consequence of how it is built, not a finding). It should **not** be used to compare absolute sensitivity *between* drugs.
- The pooled `RMSE` correlation is moderate and negative, but at the drug level it ranges from clearly negative (PD0325901, −0.64) to slightly positive (Staurosporine, +0.31) and near zero (MG-132, 0.08). The pooled number should not be generalised to individual drugs.

These are correlations between two metrics derived from the same dose-response curve. They say the metrics agree, not that one drives the other.

### 7.4 Drug sensitivity varies across cancer types and is compound-specific

Drug sensitivity patterns differed substantially across the ten cancer types and five selected compounds.

- **Melanoma:** Showed particularly high relative sensitivity to the two MEK inhibitors, PD0325901 and Trametinib, with relative median `LN_IC50` differences of −2.4 and −3.6, respectively (rank-biserial r = −0.76 and −0.77; FDR q less than 0.0001). In contrast, melanoma showed lower relative sensitivity to Dasatinib (r = 0.41) and Navitoclax (r = 0.36).

- **B-cell non-Hodgkin lymphoma:** Exhibited marked relative sensitivity to Gemcitabine (relative median `LN_IC50` = −4.8; r = −0.85; q less than 0.0001).

- **Small cell lung carcinoma:** Showed lower sensitivity to the two MEK inhibitors (r = 0.57–0.67), but relatively high sensitivity to Navitoclax (relative median `LN_IC50` = −0.8; r = −0.60).

- **Breast carcinoma:** Showed significantly lower sensitivity to PD0325901, Trametinib, and Gemcitabine (r = 0.41–0.50), with the largest difference observed for Gemcitabine (relative median `LN_IC50` = 2.7).

**Statistical significance and effect sizes:** Of the 50 cancer type–drug comparisons, 23 met both predefined criteria: statistical significance after Benjamini–Hochberg FDR correction (q less than 0.05) and a meaningful effect size (absolute rank-biserial correlation at least 0.30).

**Consistency across response metrics:** Effect sizes derived from AUC and `LN_IC50` showed a strong rank correlation (Spearman's ρ = 0.97). Furthermore, 19 of the 23 comparisons meeting both criteria were also statistically significant using AUC, with consistent directions of effect.

**Key observation:** Drug sensitivity is compound-specific. A cancer type showing high sensitivity to one drug does not necessarily show the same response to another, even when the compounds share a therapeutic target or pathway.

## 8. Selected Visualizations

Five of the eleven exported figures are shown, chosen because each adds a distinct insight. Reasons for the omitted figures are given in the notes at the end of this section.

### 8.1 Four metrics, four different shapes

![Boxplots of LN_IC50, AUC, Z_SCORE and RMSE across all 242,036 observations](images/outlier_boxplots.png)

This single figure shows why the four metrics cannot be treated alike. `LN_IC50` has a wide interquartile range with long tails, heavier on the low (sensitive) side. `AUC` is compressed against its upper limit of 1, with a dense run of low values below the box. `Z_SCORE` is symmetric around zero. `RMSE` has a long upper tail that stops abruptly near 0.30, the GDSC quality cut-off.

**Takeaway:** the many points flagged as "outliers" mainly describe a population of strongly responding cell line–drug pairs, not measurement errors, so they were kept. The `RMSE` ceiling is a visible trace of the dataset's own quality filtering.

### 8.2 Most drug screens are dominated by extrapolated IC50 values

![Histogram of the proportion of upper-extrapolated IC50 values per drug screen](images/IC50upper_Extrapolation.png)

Each observation counted here is a fitted IC50 above the highest concentration tested. The distribution is strongly weighted toward 100%: the tallest bar is at the far right, while the remaining screens spread across lower proportions.

**Takeaway:** the 71.81% figure is not driven by a handful of unusual compounds. For most drug screens, the majority of fitted IC50 values are not directly supported by measurements within the tested range, which limits how precisely resistant responses can be ranked using `LN_IC50`.

### 8.3 Pooled correlations mix drug-specific curves

![LN_IC50 vs AUC, Z_SCORE vs LN_IC50 and Z_SCORE vs AUC for five drugs, 600 sampled points each](images/5drugs_correlation.png)

*600 randomly sampled points per drug (`random_state=42`).* In the left panel, each drug follows its own curve, and `AUC` flattens out near 1 once `LN_IC50` becomes large. In the middle panel, `Z_SCORE` is a perfectly straight line against `LN_IC50` for each drug, but the lines have different slopes and offsets. In the right panel, the same drug-specific structure appears as curves.

**Takeaway:** the pooled correlation of 0.76 between `LN_IC50` and `AUC` summarises a family of drug-specific relationships. The flattening of `AUC` near 1 also suggests that `AUC` distinguishes little between weakly responding cell lines that still differ in `LN_IC50`. And because `Z_SCORE` is rescaled per drug, equal `Z_SCORE` values for two different drugs do not mean equal potency.

### 8.4 Fit quality relates to response differently for each drug

![Correlation heatmaps of LN_IC50, AUC, Z_SCORE and RMSE for MG-132, Palbociclib, MK-2206, PD0325901 and Staurosporine](images/heatmapcorr_selectedrugs.png)

`LN_IC50`–`AUC` is strongly positive for every drug (0.83–0.98), and `LN_IC50`–`Z_SCORE` is 1.00 by construction. The `RMSE` row is where the drugs diverge: negative for Palbociclib (−0.61), MK-2206 (−0.48) and PD0325901 (−0.64), positive for Staurosporine (+0.31), and close to zero for MG-132 (0.08).

**Takeaway:** the whole-dataset heatmap's negative `RMSE` correlations (−0.43 with `LN_IC50`) are an average over very different drug-level behaviours. Curve-fit error cannot be assumed to track sensitivity in the same way for every compound. The five drugs here were selected for high coverage, so they illustrate the inconsistency rather than estimate how common each pattern is.

### 8.5 Drug sensitivity differs across cancer types and is compound-specific

![Heatmap of relative median LN_IC50 across 10 cancer types and five selected drugs](images/mainoutput.png)

This analysis compares the relative drug sensitivity of ten cancer types across five selected compounds: PD0325901, Trametinib, Navitoclax, Gemcitabine and Dasatinib. Cancer types were included only when at least 30 cell lines had been tested with each of the five drugs. The resulting analysis covered 477 cell lines, with 469 having data for all five compounds.

Relative sensitivity was calculated as the difference between the median LN_IC50 of each cancer type and the overall median LN_IC50 for the corresponding drug. Negative values indicate greater sensitivity, while positive values indicate lower sensitivity relative to the overall cell-line population.

The results revealed distinct drug-specific patterns. Melanoma showed particularly high sensitivity to the two MEK inhibitors, PD0325901 and Trametinib, whereas B-cell non-Hodgkin lymphoma was notably sensitive to Gemcitabine. In contrast, melanoma showed lower sensitivity to Dasatinib and Navitoclax, highlighting that sensitivity to one compound does not necessarily predict sensitivity to another.

Statistical significance was assessed using the Kruskal–Wallis test and one-versus-rest Mann–Whitney U tests, with Benjamini–Hochberg FDR correction. Effect sizes were evaluated using rank-biserial correlation. Overall, 23 of the 50 cancer type–drug comparisons met both the statistical significance and predefined effect-size criteria.

**Takeaway:** Drug sensitivity is compound-specific rather than an inherent property of a cancer type. Evaluating individual cancer type–drug combinations provides a more informative picture of in-vitro drug response than assigning a general sensitivity or resistance label to an entire cancer type.

## 9. Limitations

- **In vitro, not clinical:** The analysis is based on cancer cell-line models. Observed drug sensitivity patterns cannot be directly extrapolated to clinical treatment effectiveness or patient outcomes.

- **Restricted cancer-type selection:** Only ten cancer types meeting the minimum coverage criterion of at least 30 cell lines for each of the five selected drugs were included. Therefore, the findings do not represent all cancer types available in GDSC2.

- **Unequal sample sizes:** Although all included cancer types met the minimum coverage requirement, the number of cell lines was not identical across cancer types and drug screens. Differences in sample size may affect the stability and precision of the estimates.

- **One-versus-rest comparisons:** Each cancer type was compared with the pooled group of all remaining cancer types rather than with every other cancer type individually. Therefore, the results identify relative differences against the combined reference group, not specific pairwise differences.

- **Exploratory drug selection:** The five compounds were selected based on cell-line coverage and variability in `LN_IC50`. The findings therefore reflect the selected compounds and should not be generalized to all anticancer drugs.

- **Response metric limitations:** `LN_IC50` is a fitted measure, and some estimated IC50 values may lie outside the tested concentration range. This can limit the precision of sensitivity estimates, particularly for weakly responding cell lines.

- **Alternative response measure:** AUC was used to assess the consistency of the findings. Although the results showed strong agreement in effect-size rankings, the two metrics are derived from the same dose-response experiments and are not independent biological validations.

- **No molecular data integration:** This analysis focuses on differences in drug response across cancer types and does not investigate the underlying genomic or transcriptomic mechanisms. Integrating gene expression and other molecular features will be necessary to identify potential biomarkers and explain the observed differences.

## 10. Conclusion

This exploratory analysis of GDSC2 data demonstrates substantial variation in in-vitro drug sensitivity across cancer types and selected anticancer compounds. The findings indicate that drug response is compound-specific rather than an inherent property of a cancer type. For example, melanoma showed marked sensitivity to the two MEK inhibitors, PD0325901 and Trametinib, but lower sensitivity to Dasatinib and Navitoclax. Similarly, B-cell non-Hodgkin lymphoma showed pronounced sensitivity to Gemcitabine, highlighting the importance of evaluating individual cancer type–drug combinations.

Statistical testing identified 23 comparisons with both significant FDR-adjusted results and meaningful effect sizes. The strong agreement between effect-size rankings based on `LN_IC50` and AUC further supported the consistency of many observed patterns across alternative drug response measures.

Although these findings are limited to in-vitro cell-line models and cannot establish clinical treatment outcomes, they provide a useful basis for further pharmacogenomic investigation.

A natural next step is to integrate drug response profiles with gene expression and other molecular characteristics to investigate the molecular mechanisms underlying differential drug sensitivity, identify potential predictive biomarkers, and support research in precision medicine and personalized cancer treatment.

---

## Repository Contents

```
├── README.md
├── drug_response.ipynb   # full analysis
└── images/               # exported figures (the five above are used in this README)
```

The GDSC2 Excel file (`GDSC2_fitted_dose_response_27Oct23.xlsx`) is not included.
