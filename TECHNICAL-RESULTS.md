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

---

## Methods

- **Data cleaning & preprocessing** — handled missing values, encoded categorical variables, and processed start/stop (person-period) intervals.
- **Exploratory Data Analysis (EDA)** — distributions, trends, and correlations.
- **Modeling** — Random Forest, Logistic Regression, and Neural Network classifiers.
- **Validation** — cross-validation with accuracy, precision, recall, and AUC.
- **Reporting** — visualizations with Matplotlib, Seaborn, and Plotly.

---


## Interpretation & Limitations

- Recurrence rates represent descriptive comparisons between treatment groups.
- Recurrent events may include multiple events from the same patient.
- Predictive model performance does not establish causal treatment effects.
- The observed treatment-group differences should not independently be interpreted as evidence of a placebo effect.
- Results should be interpreted in the context of the original clinical trial designs and dataset limitations.


---

## Reproducibility

- The numbers above are recomputed from the raw data files in this repository.
- Data loading, cleaning, EDA, and modeling steps live in `placebo_effect.ipynb`.
- If the datasets change, these descriptive figures must be recomputed; model performance should be read from the notebook outputs.

---

*Mihaela Koseva — Applied Machine Learning & Data Analysis*
