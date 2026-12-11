# Final risk list

[After the final fresh Codespace test, state the result here. For example: "On 2026-12-XX we opened a new Codespace on `main` (commit `xxxxxxx`) and rendered the report, dashboard and slides without errors or manual steps. No known render blocker remains." If anything failed, list it under "Rendering and reproducibility" instead.]

The remaining risks are below. Most are limits on how the results should be read, not hidden failures.

## Rendering and reproducibility

- **The same analysis code lives in three files.** The report, dashboard and slides each rebuild the survey design and income bands from `data/nhanes_merged.csv`. If the data or the analysis changes, all three must be updated and re-rendered together, or they will disagree. For example, the y-axis change in December had to be made in all three files.
- **The report finds the data through Git.** `report/report.qmd` locates the project root with `git rev-parse`, so it renders from a clone or Codespace but not from a downloaded ZIP of the repository. The dashboard and slides use a plain relative path and do not have this limit.
- **Older Codespaces lack a package.** The `survey` package was added to the Codespace setup on 17 November 2026. A Codespace created before then must be deleted and recreated before rendering.
- **The analysis file is built by a milestone file.** `data/nhanes_merged.csv` is created from the raw CDC files by a setup chunk in `milestones/m2-preliminary-analysis/submission/preliminary-analysis.qmd`, not by a separate script. The merged file is committed, so rebuilding it is only needed if the raw files change.

## Interpretation limits

- **The results show an association, not a cause.** The data are cross-sectional, so they cannot tell us whether income affects depression symptoms, whether depression symptoms affect income, or whether neither does.
- **About 1 in 4 adults were excluded.** 1,506 of 6,337 adults (23.8%) were missing a family income-to-poverty ratio, a usable PHQ-9 total, or both. The survey weights do not correct for this. If the excluded adults differ from those included, the estimates could be biased.
- **Other factors were not accounted for.** Employment, education, access to health care and other factors may affect both income and depression symptoms.
- **The PHQ-9 screens for symptoms; it does not diagnose depression.** Answers are self-reported and may be affected by recall or social desirability bias. Our scoring rules (prorating one or two missing items, and leaving totals missing when item 9 was missing) are one reasonable choice, and we did not test whether other rules would change the results.
- **Precision is not shown.** We report weighted means and standard deviations but not confidence intervals, so small differences between neighbouring income bands (for example, 3.8 and 3.6) should not be over-read.

## Stewardship and communication

- **The figures use a zoomed-in axis.** The y-axis starts at 2 so the differences between bands are visible. This can make the gap look larger than it would on the full 0 to 27 scale. Every caption states where the axis starts, and the text describes the gap as modest.
- **Results could be read in a stigmatizing way.** Comparing depression symptoms by income could be used to label people or communities. All products show group-level results only and describe an association, not a cause.
- **The repository is public and holds NHANES public-use files.** The raw files and the merged analysis file are committed. They are public-use data that CDC/NCHS releases for this purpose, and NHANES users must not try to identify any participant. Our outputs show aggregate results only.
