
# Family Income and Depression Symptoms among U.S. Adults, 2021–2023

SPPH 381H: Health Data Science (AI and Knowledge Translation)
Group 3 – Red Team

## Project Overview

This project examines the association between family income-to-poverty ratio and depression symptom scores among adults aged 18 and older using data from the National Health and Nutrition Examination Survey (NHANES), August 2021–August 2023.

## Research Question and Audience

**Research question:** How is family income-to-poverty ratio associated with depression symptom scores among U.S. adults aged 18 and older?

**Audience:** Staff in a municipal public health department who are preparing an internal briefing on health equity.

The purpose of this project is to describe differences in depression symptom scores across income groups and communicate these findings in a way that is accessible to the intended audience.

## Data and Analytical Sample

We used two publicly available NHANES files from the August 2021–August 2023 survey cycle:

- `DEMO_L`: Demographic data, including age, family income-to-poverty ratio and survey design variables.
- `DPQ_L`: Depression screener data, including the nine items of the Patient Health Questionnaire (PHQ-9).

The two files were linked using the participant identifier `SEQN`.

The linked dataset contained 6,337 participants, all of whom met the age requirement of 18 years or older. After excluding 1,506 participants (23.8%) with missing family income-to-poverty ratios or unusable PHQ-9 scores, the final analytical sample consisted of 4,831 adults.

The PHQ-9 measures depression symptom severity on a scale from 0 to 27, with higher scores indicating greater symptom severity.

Family income-to-poverty ratio was divided into six categories:

| Income-to-poverty ratio |
| --- |
| Under 1 |
| 1 to under 2 |
| 2 to under 3 |
| 3 to under 4 |
| 4 to under 5 |
| 5 or higher |

A ratio below 1 indicates family income below the federal poverty guideline. NHANES top-codes the ratio at 5, so the final category represents ratios of 5 or higher.

## Analysis and Key Findings

The final analysis accounts for the NHANES complex survey design using the Mobile Examination Center (MEC) examination weight (`WTMEC2YR`), masked variance pseudo-strata (`SDMVSTRA`) and masked variance pseudo-primary sampling units (`SDMVPSU`).

Sample counts and missingness percentages are unweighted. The final descriptive means, standard deviations (SDs) and income-band percentages are survey-weighted.

Mean PHQ-9 scores decreased across the six income bands, from 5.6 among adults below the poverty guideline to 2.9 among adults with an income-to-poverty ratio of 5 or higher.

These findings suggest an association between lower family income and higher depression symptom scores. However, the results are descriptive and do not establish causation.

## Project Files

| Component | Files |
| --- | --- |
| Final report | [Source](report/report.qmd) / [Rendered report](report/report.html) |
| Dashboard-style knowledge translation (KT) product | [Source](dashboard/dashboard.qmd) / [Rendered dashboard](dashboard/dashboard.html) |
| Final presentation | [Source](milestones/m5-presentation/submission/slides.qmd) / [Rendered slides](milestones/m5-presentation/submission/slides.html) / [Narrated recording](milestones/m5-presentation/submission/Group3_Presentation_Recording.mp4) |
| Data documentation | [Data README](data/README.md) |
| Data provenance and stewardship | [Documentation](report/data-provenance-and-stewardship.md) |
| Reproducibility | [Reproducibility note](report/reproducibility-note.md) |
| Preliminary analysis and data preparation | [M2 analysis](milestones/m2-preliminary-analysis/submission/preliminary-analysis.qmd) |
| Presentation supporting materials | [Presentation submission](milestones/m5-presentation/submission/) |
| Final portfolio supporting materials | [Final portfolio submission](milestones/final-portfolio/submission/) |
| AI-use documentation | [Final AI-use note](milestones/final-portfolio/submission/ai-use-note.md) |
| References | [BibTeX references](references.bib) |
| Codespace environment | [Devcontainer configuration](.devcontainer/devcontainer.json) |

The `milestones/` folder also contains the earlier project submissions, documenting the development of the project.

## Reproducing the Analysis

### Environment and Packages

Open this repository in GitHub Codespaces using the Code menu and allow the environment setup to finish.

The course devcontainer provides R, Quarto, Git and the required package setup.

The analysis uses the following R packages:

- `tidyverse`
- `dplyr`
- `haven`
- `knitr`
- `gt`
- `survey`

### Rendering the Project

Run the following commands from the repository root.

Check the Quarto environment:

```bash
quarto check
```

Render the final report:

```bash
quarto render report/report.qmd
```

Render the dashboard:

```bash
quarto render dashboard/dashboard.qmd
```

Render the presentation:

```bash
quarto render milestones/m5-presentation/submission/slides.qmd
```

The prepared dataset, `data/nhanes_merged.csv`, is included in the repository. To regenerate it from the original NHANES files, render the preliminary analysis before rendering the final report and dashboard:

```bash
quarto render milestones/m2-preliminary-analysis/submission/preliminary-analysis.qmd
```

### Viewing the Outputs

The rendered HTML files are linked in the Project Files section above. They can be downloaded from GitHub and opened in a web browser or opened directly using the HTML preview in Codespaces.

Rendered versions are also available online through GitHub Pages:

- [Final report](https://m-ehman.github.io/SPPH-381H-Group3_Project/report/report.html)
- [Dashboard](https://m-ehman.github.io/SPPH-381H-Group3_Project/dashboard/dashboard.html)
- [Presentation slides](https://m-ehman.github.io/SPPH-381H-Group3_Project/milestones/m5-presentation/submission/slides.html)

The dashboard is a static, code-based KT product. To compare a different income band, change the `selected_band` value in `dashboard/dashboard.qmd` to one of the six valid income categories and render the dashboard again.

## Limitations

- The cross-sectional study design does not establish causation.
- Self-reported income and depression symptoms may introduce recall bias, social desirability bias and misclassification.
- Potential confounding variables were not adjusted for.
- The PHQ-9 is a screening tool and not a clinical diagnosis of depression.
- Excluding participants with missing data may introduce selection bias. Survey weights do not correct for these exclusions.

## Data Stewardship

This repository is public. It contains only NHANES public-use files and aggregate results.

The project uses publicly available, de-identified NHANES survey data for educational purposes.

The report, dashboard and presentation communicate aggregate findings rather than individual participant records. No attempt is made to identify participants or link them to external identifiable information.

Further information on data preparation and PHQ-9 scoring is available in the [data documentation](data/README.md).

## Data Source

Centers for Disease Control and Prevention (CDC), National Center for Health Statistics (NCHS). National Health and Nutrition Examination Survey, August 2021–August 2023.

https://wwwn.cdc.gov/nchs/nhanes/
