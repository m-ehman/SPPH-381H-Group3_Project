# AI Use Note

## Audit trail

```text
# AI prompt: R/knitr. A tibble has a character column `variable` (NHANES names RIDAGEYR, INDFMPIR, dpq_score) and an integer column `missing_n`. Label each name in plain language, keep the name in code format, and print it with kable() using the column names "Variable" and "Missing (n)".
# Verified: missingness$missing_n is 0, 831 and 838, the same as Table 1 in report/report.html.

# AI prompt: R/ggplot2. Enlarge the text, points and n labels of an existing line plot (mean_phq9 by the 6-level factor income_band, labels from column n) so they read at slide size, and split the long y-axis title over two lines.
# Verified: the six points and n labels match Table 2 in report/report.html, and the text is readable on this slide after rendering.

# AI prompt: R/knitr. Print an existing 4-column summary table with kable(), using shorter column names ("Income-to-poverty ratio", "N", "Weighted %", "Weighted mean PHQ-9 (SD)"), left-aligning the first column and right-aligning the rest.
# Verified: all seven rows match Table 2 in report/report.html.
```

## What AI Helped With

- **Slides (`slides.qmd`):** The first slide draft was written without AI. When we revised the slides, AI helped format the missingness and summary tables and resize the figure text so it reads at slide size.
- **`source-and-limitations-note.md` and `presentation-checklist.md`:** AI organized the required items from the M5 brief into note and checklist sentences, based on the final slides and report.

## What We Changed

- We edited the wording of the AI-organized drafts of `source-and-limitations-note.md` and `presentation-checklist.md`, and checked that their terms, numbers, and slide references are consistent with the slides, the final report, and the rest of the project.

## How We Verified the Result

- We checked that the values in the slide tables and figure match Table 1 and Table 2 in the final report, and that the figure text is readable at slide size after rendering.
- We checked that the figures in `source-and-limitations-note.md` match the Analyzed Dataset slide and the final report.
