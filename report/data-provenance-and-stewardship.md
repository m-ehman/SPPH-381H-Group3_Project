
# Data Provenance and Stewardship

## Data Source and Access

This project uses publicly available data from the National Health and Nutrition Examination Survey (NHANES), August 2021–August 2023, conducted by the National Center for Health Statistics (NCHS) within the Centers for Disease Control and Prevention (CDC).

Only the August 2021–August 2023 survey cycle was used because the project focuses on this specific survey period. No other survey cycles were pooled.

| Dataset | Description | Source |
| --- | --- | --- |
| DEMO_L | Demographic data and sample weights | [CDC codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/DEMO_L.htm) |
| DPQ_L | Depression screener data | [CDC codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/DPQ_L.htm) |

Both files are stored in `data/raw/` in their original XPT format. These public-use files are freely available through the CDC website without requiring access to restricted NHANES data.

## Data Preparation

The original datasets were imported into R using the `haven` package and linked through an inner join using `SEQN`, the unique participant identifier.

Duplicate participant identifiers were checked before and after linkage to ensure that the merged dataset contained one row per participant.

The prepared dataset is stored in `data/nhanes_merged.csv`. The code used to generate this file is available in the [M2 preliminary analysis](../milestones/m2-preliminary-analysis/submission/preliminary-analysis.qmd).

Additional information on data preparation is available in the [data README](../data/README.md).

## Key Variables

| Variable | Description |
| --- | --- |
| SEQN | Unique participant identifier used for linkage |
| RIDAGEYR | Age in years, top-coded at 80 |
| INDFMPIR | Ratio of family income to the federal poverty guideline |
| DPQ010–DPQ090 | Nine Patient Health Questionnaire items |
| dpq_score | Derived Patient Health Questionnaire (PHQ-9) total score |
| WTMEC2YR | Two-year Mobile Examination Center examination weight |
| SDMVSTRA | Masked variance pseudo-stratum |
| SDMVPSU | Masked variance pseudo-primary sampling unit |

Family income-to-poverty ratio was categorized into six bands: under 1, 1 to under 2, 2 to under 3, 3 to under 4, 4 to under 5, and 5 or higher.

A ratio below 1 indicates family income below the federal poverty guideline. NHANES top-codes this variable at 5, meaning the highest category includes ratios of 5 or higher.

## PHQ-9 Scoring and Missing Data

The PHQ-9 measures the frequency of depression symptoms over the previous two weeks. Each of the nine items is scored from 0 to 3, with a possible total score ranging from 0 to 27. Higher scores indicate greater depression symptom severity.

The following project-specific scoring rules were applied:

- Responses coded as 7 (refused) or 9 (don't know) were treated as missing.
- When all nine items were available, the total score was calculated by summing the items.
- When one or two items were missing, the score was prorated by multiplying the mean of the available items by nine.
- When three or more items were missing, the total score was recorded as missing.
- When DPQ090 was missing, the total score was recorded as missing regardless of the number of other completed items.

These scoring decisions are documented in the data preparation code and the data README. Prorating may introduce additional uncertainty because missing item responses are estimated from the available responses.

## Analytical Sample

The analysis was restricted to adults aged 18 years
and older to match the population defined in the
research question and the eligibility criteria of
the NHANES August 2021–August 2023 depression
screener. All 6,337 participants in the linked
dataset met this age requirement.

| Cohort step | Unweighted sample count |
| --- | ---: |
| Linked dataset | 6,337 |
| After age restriction | 6,337 |
| Excluded due to missing income ratio or unusable PHQ-9 score | 1,506 |
| Final analytical sample | 4,831 |

Of the initial 6,337 participants, 1,506 (23.8%) were excluded because they did not have both a family income-to-poverty ratio and a usable PHQ-9 score.

Missingness before complete-case exclusions was as follows:

| Variable | Missing count | Missing percentage |
| --- | ---: | ---: |
| Age | 0 | 0.0% |
| Family income-to-poverty ratio | 831 | 13.1% |
| PHQ-9 total score | 838 | 13.2% |

Percentages were calculated using the initial linked sample of 6,337 participants. Missingness may overlap across variables, so individual missing counts should not be added to calculate the total number of excluded participants.

## Survey Design

The final analysis accounts for the complex NHANES survey design.

The Mobile Examination Center (MEC) examination weight (`WTMEC2YR`) was selected because the depression screener was administered at the MEC.

The survey design also includes `SDMVSTRA` for strata and `SDMVPSU` for clustering, with `nest = TRUE`.

The survey design was created using the linked dataset before restricting it to the eligible analytical sample through survey subsetting.

Sample counts and missingness percentages are unweighted. The final descriptive means, standard deviations (SDs) and income-band percentages are survey-weighted.

## Data Restrictions and Privacy

The datasets used in this project are publicly available NHANES public-use files. No restricted-use datasets, direct personal identifiers or private clinical records were obtained.

Although the files are publicly available, individual-level health and socioeconomic information should still be handled responsibly.

The participant identifier `SEQN` is used for linkage between the NHANES datasets. No attempt is made to identify participants or link them to external identifiable information.

The report, dashboard and presentation communicate aggregate findings rather than individual participant records.

## Stewardship and Responsible Interpretation

The data are used for educational and descriptive analytical purposes.

The following considerations apply:

- Income and depression symptoms are self-reported and may be affected by recall bias, social desirability bias and misclassification.
- The PHQ-9 is a screening tool and does not establish a clinical diagnosis of depression.
- Excluding participants with missing data may introduce selection bias.
- Survey weights do not correct for the additional complete-case exclusions made in this analysis.
- The cross-sectional study design does not establish causation.
- Potential confounding variables were not adjusted for.

The public-use source files and derived dataset can be shared for legitimate research and educational purposes, subject to the CDC's data-use requirements. Aggregate outputs are appropriate for sharing with the intended public health audience.

Findings should be interpreted as descriptive associations rather than evidence that family income causes depression.

Income-group comparisons should be communicated without stigmatizing individuals or communities. National survey findings should not be interpreted as direct estimates of depression symptom scores within a specific municipality.

## Traceability

The original data, prepared dataset, data preparation code and final analytical outputs are retained within the project repository.

- [Original data files](../data/raw/)
- [Prepared dataset](../data/nhanes_merged.csv)
- [Data documentation](../data/README.md)
- [Data preparation code](../milestones/m2-preliminary-analysis/submission/preliminary-analysis.qmd)
- [Final report source](report.qmd)
- [Rendered final report](report.html)
- [Dashboard source](../dashboard/dashboard.qmd)
- [Rendered dashboard](../dashboard/dashboard.html)
- [Presentation source](../milestones/m5-presentation/submission/slides.qmd)
- [Rendered presentation](../milestones/m5-presentation/submission/slides.html)
- [References](../references.bib)
