# Source and Limitations Note

- **Data source and citation:** NHANES August 2021–August 2023 public-use files from CDC/NCHS: the depression screener (`DPQ_L`) and demographics (`DEMO_L`), linked by `SEQN`. Citation: Centers for Disease Control and Prevention, National Center for Health Statistics. National Health and Nutrition Examination Survey (2026). https://wwwn.cdc.gov/nchs/nhanes/. PHQ-9 totals were scored using a published scoring guide (CASRAI Editorial Board 2026, https://casrai.org/guides/phq-9).

- **Key inclusion and exclusion choices:** We included adults aged 18 or older (6,337 adults). Of these, 831 were missing a family income-to-poverty ratio and 838 did not have a usable PHQ-9 total, with some adults missing both. We kept the 4,831 adults who had both variables. PHQ-9 totals with one or two missing items were prorated; totals with three or more missing items, or a missing item 9, were left missing.

- **Descriptive, predictive, or causal:** The results are descriptive. They use survey weights (`WTMEC2YR`) and design variables (`SDMVSTRA`, `SDMVPSU`) to describe an association between income and depression symptom scores. They do not show that income causes depression symptoms.

- **Privacy or stewardship caution:** The slides show only aggregate, survey-weighted estimates, not individual records. NHANES public-use data must not be used to try to identify any participant.

- **Limitation to state aloud:** The data are cross-sectional, so we cannot tell whether lower income leads to more depression symptoms or whether depression affects income.