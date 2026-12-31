# Workora-data-analytics-task-6
# Workora Data Analytics — Task 6: Checkout A/B Testing & Hypothesis Testing

## Executive Summary & Recommendation
**Decision: Launch Variant B (One-Page Checkout)**

Between **6 October 2026 and 26 October 2026**, Zephyrlink Fibre tested a streamlined **one-page checkout (Variant B)** against the existing **multi-step checkout (Control A)** across **34,995 website visitors**. Variant B delivered a statistically significant conversion lift of **+1.13 percentage points (+10.40% relative lift)** and increased revenue per visitor by **+₹14.70 (+8.32%)**.

---

## Key Statistical Results

| Metric | Control A (Current) | Variant B (One-Page) | Difference / Lift |
| :--- | :---: | :---: | :---: |
| **Visitors** | 17,534 | 17,461 | Split check $p = 0.696$ (No SRM) |
| **Orders** | 1,902 | 2,091 | +189 incremental orders |
| **Conversion Rate** | 10.85% | 11.98% | **+1.13 pp** (+10.40% relative) |
| **Revenue per Visitor** | ₹176.69 | ₹191.39 | **+₹14.70** (+8.32%) |
| **Average Order Value** | ₹1,628.86 | ₹1,598.19 | -₹30.67 (-1.88%) |

### Hypothesis Test & Diagnostics
* **Two-Sample Z-Test:** $z = 3.3178$, $p = 0.000907$ ($\alpha = 0.05$)
* **Chi-Square Test:** $\chi^2 = 11.0079$, $\text{dof} = 1$, $p = 0.000907$
* **95% Confidence Interval (Lift):** **[+0.46 pp, +1.79 pp]**
* **Effect Size (Cohen's $h$):** $0.0355$
* **Power & Sample Size:** Required **15,791 visitors/group** for a 1.0 pp MDE at 80% power (actual: 17,534 and 17,461).
* **Novelty Check:** Lift was **+1.87 pp** ($p = 0.0328$) in the first 3 days and stabilized at **+0.99 pp** ($p = 0.0072$) across the remaining 18 days.
* **Segment Highlights:** Gains were driven by **Mobile** (+1.31 pp, $p = 0.0018$), **New Visitors** (+1.17 pp, $p = 0.0024$), and **Paid Ads** (+2.02 pp, $p = 0.0023$).

---

## Repository Contents
* **`3-decision-memo-template.pdf`** — Final executive decision memo (PDF report).
* **`3-decision-memo-template.docx`** — Editable Word version of the decision memo.
* **`4-ab-test-starter.ipynb`** — Complete Python analysis notebook (SRM check, Z-test, Chi-Square test, confidence intervals, Cohen's $h$, power analysis, novelty curve, and segment breakdowns).
* **`zephyrlink_checkout_ab_test.csv`** — Raw experiment dataset (34,995 visitor records).
* **`2-ab-test-calculator.xlsx`** — Excel statistical calculator and split check workbook.
* **`1-ab-test-guide.pdf` & `START-HERE.txt`** — Task guidelines and reference documentation.

---

## Author
* **Name:** SONALI SATISH PARAMSHETTY
* **College / Institution:** SPPU
* **Program:** Workora Data Analytics Virtual Internship — Task 6 of 7
