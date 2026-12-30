# Placebo Effect — Metrics & Results (Technical Supplement)



## Datasets



### 1) `bladder1.csv` — bladder tumor recurrence trial

- **118 patients**, **294 person-period records**
- **3 treatment arms**; recurrence = patient with at least one `status = 1` interval:

| Treatment     | Patients | Recurred | Recurrence rate |
|---------------|---------:|---------:|----------------:|
| Placebo       |       48 |       29 |         60.4%   |
| Pyridoxine    |       32 |       15 |         46.9%   |
| Thiotepa      |       38 |       18 |         47.4%   |

- Patients with **≥1 recurrence**: 62
- Recurrence events (`status = 1` rows): 189
- Death events (`status = 2` rows): 2
- Max follow-up (`stop`): 64 (months)



### 2) `asthma-prevention-trial.txt` — recurrent-event / survival data

- **232 subjects**, **1,037 person-period records**
- Treatment indicator `trt.w`:
  - `0` → 119 subjects
  - `1` → 113 subjects
- All 232 subjects have at least one event (`st.w = 1`; `fevent = 1`)
- Max follow-up (`stop.w`): 681 (days)

| Group      | Children | Attacks | Attacks per child | Attacks per year of observation |
|------------|---------:|--------:|------------------:|--------------------------------:|
| Placebo    |      119 |     483 |              4.06 |                            2.88 |
| Medication |      113 |     336 |              2.97 |                            2.12 |

---

## Methods

- **Data cleaning & preprocessing** — selected columns, labelled the treatments, and processed start/stop (person-period) intervals.
- **Exploratory Data Analysis (EDA)** — distributions, trends, and correlations.
- **Patient-level comparison** — patients with a recurrence and attacks per child in every treatment group.
- **Statistical tests** — Fisher's exact test (bladder cancer): placebo and pyridoxine p = 0.26, placebo and thiotepa p = 0.28; permutation test with 10,000 rounds (asthma): attacks per child p = 0.036, attacks per year p = 0.045.
- **Reporting** — visualizations with Matplotlib and Seaborn.

---


## Interpretation & Limitations

- Recurrence rates represent descriptive comparisons between treatment groups.
- Recurrent events may include multiple events from the same patient.
- The bladder cancer groups are small, so the difference in recurrence rates may be due to chance.
- `status = 0` (censored) means the end of the observation, not a cured patient.
- The observed treatment-group differences should not independently be interpreted as evidence of a placebo effect.
- Results should be interpreted in the context of the original clinical trial designs and dataset limitations.


---

## Reproducibility

- The numbers above are recomputed from the raw data files in this repository.
- Data loading, cleaning, EDA, and statistical tests live in `placebo_effect.ipynb`.
- If the datasets change, these descriptive figures must be recomputed.

---

*Mihaela Koseva — Data Analysis*
