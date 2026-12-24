# TCGA p53 Capstone Project: AURKA Expression in Colon Adenocarcinoma

## 1. Project background and aim

This project was completed as part of the Programming for Life Sciences module at the University of Sussex. It investigates the relationship between TP53 mutation status and gene expression using human cancer data.

TP53 encodes the tumour suppressor protein p53, which regulates cellular processes including cell cycle arrest and apoptosis. Mutations in TP53 can disrupt these regulatory functions and contribute to cancer development.

The assigned gene, AURKA (Aurora Kinase A), encodes a protein kinase involved in mitosis and cell division. Its expression was investigated to determine whether TP53 mutation status is associated with changes in AURKA expression.

**Research question:** Is AURKA expression associated with loss of p53 function in colon adenocarcinoma, and in which direction does expression change?

- **Assigned gene:** AURKA (Aurora Kinase A)
- **Assigned cancer type:** COAD (Colon Adenocarcinoma)
- **Extension selected:** Option C — Does it hold in a different tissue?

## 2. Dataset

The project uses clinical and gene expression datasets supplied through the TCGA p53 Capstone Project. These contain human tumour samples from The Cancer Genome Atlas (TCGA) and normal tissue samples, including those from the Genotype-Tissue Expression (GTEx) project.

Gene expression is represented as `log2(TPM + 0.001)`, where TPM refers to transcripts per million.

The COAD expression dataset contained 596 samples, distributed as follows:

| Sample group | Number of samples |
|---|---:|
| Normal tissue | 308 |
| TP53 wild-type tumours | 106 |
| TP53-mutant tumours | 163 |
| Tumours without classified TP53 mutation status | 19 |
| **Total** | **596** |

All 288 tumour samples were included in the tumour versus normal tissue comparison. Only tumours classified as TP53-mutant or wild-type were included in the TP53 comparison.

## 3. Repository structure

The project is divided into three Jupyter notebooks.

| Notebook | Purpose |
|---|---|
| Notebook 01 — Cohort table | Cleans clinical patient data and generates a summary table describing the assigned cancer cohort. |
| Notebook 02 — p53 analysis | Investigates AURKA expression across cancer types, performs statistical comparisons and visualises expression distributions. |
| Notebook 03 — Extension | Investigates whether the association between TP53 mutation status and AURKA expression is consistent across different cancer types. |

## 4. Software requirements

The project was developed using Python 3 in Google Colab.

The main Python libraries used are:

- `pandas` — loading, cleaning, filtering and summarising datasets.
- `numpy` — numerical operations and positioning individual sample points in figures.
- `scipy` — performing statistical hypothesis tests.
- `matplotlib` — generating figures and visualising gene expression.

These libraries are generally available within the standard Google Colab environment.

## 5. How to run the notebooks

1. Open the required notebook from this repository in Google Colab.
2. Retain the original student identifier in the setup cell to reproduce the assigned AURKA and COAD analysis.
3. Execute the setup cells to import the required libraries and prepare the supplied datasets.
4. In Notebook 01, run the cells sequentially to reproduce the clinical data cleaning and cohort summary.
5. In Notebook 02, run the cells sequentially to reproduce the expression landscape, statistical comparisons, figure and final analysis.
6. In Notebook 03, run the setup cells followed by the cells associated with Option C, including the supplied and additional validation checks.
7. Review the resulting tables, figures, validation checks and written interpretations.

**Note:** Options A and B in Notebook 03 were not attempted, as only one extension was required.

Notebooks 02 and 03 can be executed independently of the outputs from Notebook 01.

## 6. Analysis methodology

The analysis was divided into reusable functions, each responsible for a specific stage of the project.

| Function | Description |
|---|---|
| `expression_landscape()` | Ranks cancer types according to median tumour gene expression. |
| `compare_groups()` | Compares gene expression between two groups using a Mann–Whitney U test. |
| `plot_comparison()` | Produces boxplots with individual sample points to visualise expression distributions. |
| `run_analysis()` | Combines the core expression analysis into a single structured dictionary. |
| `compare_across_cancers()` | Repeats the TP53 comparison across eligible cancer types. |

The Mann–Whitney U test was used as a non-parametric statistical test to compare expression distributions between groups. Statistical significance was assessed using a threshold of p < 0.05.

Median expression differences were calculated to describe the direction and magnitude of the observed changes.

## 7. Results

### Expression landscape

COAD had the highest median AURKA tumour expression among the 12 cancer types investigated, with a median expression of approximately 4.9194 log2 units.

### Statistical comparisons

| Measurement | Tumour vs normal | TP53 mutant vs wild-type |
|---|---:|---:|
| Group A sample size | 288 | 163 |
| Group B sample size | 308 | 106 |
| Group A median expression | 4.9194 | 5.1318 |
| Group B median expression | 0.5419 | 4.5504 |
| Median difference (log2 units) | +4.3774 | +0.5815 |
| P-value | 1.07 × 10⁻⁹⁵ | 5.76 × 10⁻⁹ |
| Statistically significant | Yes | Yes |

AURKA expression was significantly higher in COAD tumours than in normal tissue. Within the tumour samples, expression was also significantly higher in TP53-mutant tumours than in wild-type tumours.

### One-sentence answer to the research question

**AURKA expression was significantly higher in TP53-mutant COAD tumours than in TP53 wild-type tumours, with a median difference of +0.5815 log2 units (p = 5.76 × 10⁻⁹), consistent with its role in cell proliferation and suggesting an association between TP53 mutation status and increased AURKA expression.**

## 8. Extension: Cross-cancer comparison

Option C investigated whether the relationship identified in COAD was consistent across other cancer types.

A minimum of 30 samples in both the TP53-mutant and wild-type groups was required to avoid comparisons involving particularly small groups. Ten cancer types met this criterion, while ESCA and KICH were excluded.

The main findings were:

- AURKA expression was significantly higher in TP53-mutant tumours in nine of the ten eligible cancer types.
- BRCA showed the largest positive median difference (+1.2731 log2 units).
- LGG was the only exception, showing significantly lower AURKA expression in TP53-mutant tumours (−0.2156 log2 units).
- All ten comparisons would remain statistically significant under a Bonferroni-adjusted threshold of 0.005.

Performing multiple statistical tests increases the risk of false-positive results. The Bonferroni threshold was therefore considered when interpreting the findings.

The extension strengthens the original conclusion by demonstrating that the association observed in COAD is not restricted to a single cancer type. However, the opposite pattern observed in LGG suggests that the relationship may depend on the tissue or biological context.

## 9. Reflections on code design and testing

### Code design

The code was organised into functions to improve readability, reduce repetition and allow individual stages of the analysis to be tested independently.

For example, `compare_groups()` was reused for both the tumour versus normal comparison and the TP53 mutation comparison. The equivalent supplied function was also reused in Notebook 03, avoiding the need to rewrite the statistical testing procedure for every cancer type.

Descriptive variable names, comments and function docstrings were used to explain the purpose of the code and its individual stages.

### Testing and validation

The supplied validation checks were used throughout development to assess function outputs against the expected results.

Two additional checks were implemented for the extension:

- **Consistency check:** Verified that the COAD median expression difference matched the result obtained from a direct TP53 comparison. This helps detect incorrect group ordering or filtering.
- **Eligibility check:** Verified that exactly the expected cancer types were retained after applying the minimum group size. This helps detect incorrect sample counting or inclusion criteria.

All six supplied structural checks and both additional checks passed for the extension.

### Version control

GitHub commits were used throughout development to document intermediate code, function implementation, testing and biological interpretation.

This approach provided a record of the development process and allowed changes to be tracked as the analysis progressed.

## 10. Limitations

Although statistically significant associations were identified, the analysis does not establish a direct causal relationship between TP53 mutation and AURKA expression.

Several limitations should be considered:

- TP53 mutation status does not necessarily capture all mechanisms of p53 dysfunction.
- Other factors, including gene copy number, tumour characteristics and tissue-specific biological processes, may influence AURKA expression.
- The exclusion of ESCA and KICH due to insufficient group sizes limits the extent to which the cross-cancer findings can be generalised.
- Differences between tumour and normal tissue datasets may introduce additional biological or technical variation.

The findings should therefore be interpreted as evidence of an association rather than a direct regulatory or causal relationship.


