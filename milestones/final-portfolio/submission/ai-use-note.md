# Final project AI-use audit

This note summarizes how we used AI across the whole project, from M0 to the final portfolio, and how we checked the results. The `ai-use-note.md` in each milestone folder has the full `# AI prompt:` and `# Verified:` pairs for AI-drafted code.

## How we used AI

- **Tools:** GitHub Copilot in Codespaces and Claude (Anthropic). [Group to confirm: any other tools, for example in M1.]
- **Approach:** AI drafted code and suggested wording. We ran all code ourselves in the Codespace, so every number in the report, dashboard and slides comes from code output, not from an AI answer. We checked each AI-assisted claim against the output before keeping it.

## Major uses by milestone

### M0: Group formation

AI was not used.

### M1: Proposal

- AI helped interpret the M1 requirements, refine the research questions, and organize the wording across the M1 files.
- AI suggested relevant NHANES variables and how to represent them in the analysis and visual plan.
- **Checks:** We verified dataset descriptions, variable definitions and coding against the CDC/NCHS NHANES documentation, and confirmed the plan was feasible with the chosen data.

### M2: Preliminary analysis

- **Data setup and PHQ-9 scoring (Yoon):** AI drafted the code that merges `DEMO_L` and `DPQ_L` and creates `dpq_score` and `age_cat`. **Checks:** 6,337 rows; `dpq_score` matched an independent calculation; `age_cat` matched the codebook.
- **Missingness and first Table 1 (Humnah):** AI drafted the missingness summary and the first Table 1. **Checks:** missing counts rechecked with `is.na()` before complete-case filtering; analytic N and means rechecked.
- **Income bands, Table 1 updates and figure (Morgan):** Claude drafted the income-band code, the "All adults" row, the n labels on the figure, and first drafts of the interpretation. **Checks:** boundary values fell in the right bands; band counts added to the analytic sample; refused and don't know counts matched the CDC codebook. **What I changed:** I edited Claude's suggested wording for plain language and clarity before adding it.
- **Methods note (Jade):** Claude compared the methods note with the analysis and suggested a clearer layout. **Checks:** numbers in the note matched the rendered output and `data/README.md`.

### M3: Project update

- **Survey-weighted report draft:** Copilot helped set up the survey design (`WTMEC2YR`, `SDMVSTRA`, `SDMVPSU`) and adapt Table 1 to weighted estimates. **Checks:** the design was checked against the NHANES and `survey` package documentation; the analytic sample stayed at 4,831; weighted shares added to 100%. The TA's M3 feedback confirmed the design was set up correctly.
- **Dashboard:** AI adapted the report code into a dashboard with one editable control, and drafted its captions and limitation text. **Checks:** the dashboard table and figure matched the report, including after changing the control.
- **Project update and reproducibility note:** AI helped organize the project update and draft the reproducibility note, and helped identify a missing package (`survey`) as the cause of a failed render. **Checks:** we ran the render ourselves and rechecked the finding against the report.
- **Feedback request and final check (Morgan):** Claude flagged overstated wording, drafted a revised interpretation, figure caption and missingness limitation, and drafted the feedback request. **Checks:** a fresh Codespace render; each number in the interpretation matched Table 1. **What I changed:** I edited Claude's suggested wording for plain language and clarity before adding it.

### M4: Peer review

M4 was replaced by a one-on-one review with the instructor, so no M4 files were produced.

### Final report and dashboard

- **Applying the instructor's feedback (Yoon):** [Yoon to confirm whether AI was used, and if so, what it helped with and how it was checked.]
- **Final edits (Morgan):** Claude drafted the one-line change that starts the figures' y-axis at 2 in the report, dashboard and slides, in response to the TA's M3 feedback. It also suggested rewording four sentences in the report to add table and figure references and remove trend wording. **Checks:** we re-rendered all three files; the figures keep every data point and match Table 2; the captions state that the axis starts at 2; the references resolve as Table 1, Table 2 and Figure 1. **What I changed:** I edited Claude's suggested wording for plain language and clarity before adding it.

### Presentation (M5)

- **First version of the slides (Yoon):** AI was not used.
- **Slide revision (Morgan):** Claude reviewed the deck against the presentation brief, suggested reducing it from 9 to 7 slides, and drafted revised slide wording. It also helped replace the saved table and figure images with R code reused from `report/report.qmd`; the three AI-assisted code changes and their checks are in `milestones/m5-presentation/submission/ai-use-note.md`. **Checks:** the slide tables and figure match Tables 1 and 2 in the report; the CASRAI scoring guide was read to confirm it supports the scoring rules the slides cite. **What I changed:** I edited Claude's suggested wording for plain language and clarity before adding it.
- **Source and limitations note and checklist (Jade):** AI organized the brief's required items into the note and checklist. **Checks:** the numbers matched the slides and the report.

### Final portfolio

- **README, data provenance and stewardship document, and reproducibility note (Humnah):** - **README, data provenance and stewardship document, and reproducibility note (Humnah):** ChatGPT assisted with drafting and organizing the documentation, R verification code, Git commands, Quarto rendering and troubleshooting. It also helped review the rendered outputs and compare the documentation against course requirements, instructor feedback and the worked examples. **Checks:** I independently recalculated missingness counts, the analytical sample size and survey-weighted PHQ-9 estimates in R. I checked the documented methods against the project code and NHANES documentation and successfully rendered the report, dashboard and slides in a fresh Codespace on December 8, 2026, using commit `8d2cacb`. **What I changed:** I refined the documentation to accurately reflect the analytical methods, data stewardship considerations, verification results and remaining limitations.
- **Portfolio files (Morgan):** Claude reviewed the briefs, the Week 11 pages, the worked examples and our repository, and listed gaps against the briefs. It drafted this note, `final-risk-list.md`, `final-portfolio-checklist.md` and `repository-access-note.md`. **Checks:** each item was checked against the repository and the rendered files; the commit hash and repository access were checked on GitHub [confirm on submission day]. **What I changed:** I edited Claude's suggested wording for plain language and clarity before adding it.

## Checks completed by the group

- Key numbers agree across the report, dashboard and slides: 6,337 adults; 831 missing income ratio; 838 missing PHQ-9; 4,831 in the analysis; weighted means from 5.6 to 2.9; overall SD 4.7.
- The report, dashboard and slides render from source in a fresh Codespace. [Add date after the final test.]
- Citations resolve, and each one supports the claim it is attached to.
- AI-assisted wording was reviewed for causal or overstated claims.

## Data and privacy

The project uses NHANES public-use files only. The report, dashboard and slides show aggregate, survey-weighted results, not individual records.

All final decisions were made and approved by the group: the numbers, citations, code, interpretations and what to share.
