# Exam Periods and Personal Spending Habits (DSA210)

**Interactive Dashboard:** [Open Live Dashboard](https://alicandervisaslan.github.io/DSA210-Project/)

[![Interactive Dashboard Preview](figures/dashboard_preview.png)](https://alicandervisaslan.github.io/DSA210-Project/)

This project looks at how Sabanci University exam weeks affect my daily card spending, food and coffee orders, and food delivery habits. It merges my anonymized Is Bankasi POS transactions with my exam schedule across Spring 2026 and Fall 2026.

## Key Findings

- Across 195 active semester days, average daily spending is 1,342.9 TL (median 1,115.7 TL) during exam windows (0 to 7 days before an exam) vs. 965.3 TL (median 796.6 TL) on normal days, a 39% increase (Mann-Whitney U, p = 0.0013).
- Daily food and coffee order count rises from 1.58 to 2.23 orders/day (p = 0.0008, r = 0.271), so the increase is not just driven by inflation.
- During exam windows, Food Delivery (+98 TL/day) and Campus Food & Coffee (+98 TL/day) both rise, while Dining & Cafes is the only category that drops (144 to 80 TL/day).
- Late-night transactions (22:00-04:59) barely change (13.3% vs. 15.1%, p = 0.5883). The main time-of-day jump is around 10:00 AM (3.8% to 8.7%).
- Exact daily TL spend is noisy to predict (Random Forest CV MAE = 646.7 TL vs. 652.1 TL median baseline), while Logistic Regression predicts food delivery days at 0.626 ROC-AUC (up from 0.597 without exam features).

![Spending by Exam Period](figures/02_spending_by_exam_period.png)

## Data and Privacy

Two personal datasets are merged on `date`:

| Dataset | Scope | Size |
| :--- | :--- | :--- |
| Bank POS Transactions | Outgoing card transactions (Feb 16 - Dec 15, 2026) | 664 semester txns / 224,860 TL (957 total with summer) |
| Exam Schedule | Sabanci University midterms and finals (Spring + Fall 2026) | 22 exams across 20 unique exam days (2 double-exam days) |
| Active Semester Calendar | Spring 2026 (115d) + Fall 2026 (80d), excluding summer break | 195 days (97 exam-window, 98 non-exam) |

Raw bank statements are excluded via `.gitignore` and never committed. Personal identifiers, balances, transfers, and raw merchant names were removed before saving the CSV files in `data/`.

## Exploratory Analysis

Splitting the semester into five periods shows spending peaking in the 1-3 days before an exam and dropping back right after:

| Period | Days | Mean Spend (TL) | Median Spend (TL) | Delivery Day Rate |
| :--- | ---: | ---: | ---: | ---: |
| Normal Semester | 90 | 961.5 | 796.6 | 36.7% |
| Pre-Exam (4-7d) | 34 | 1,161.2 | 1,050.6 | 47.1% |
| Pre-Exam (1-3d) | 43 | 1,473.7 | 1,095.0 | 53.5% |
| Exam Day | 20 | 1,370.2 | 1,266.3 | 45.0% |
| Post-Exam (1-2d) | 8 | 1,008.8 | 841.2 | 25.0% |

![Category Breakdown Exam vs Normal](figures/03_category_breakdown_exam_vs_normal.png)

Checking behind the category averages shows that the median "Other" transaction barely changes (340.0 TL in exam windows vs. 322.4 TL on normal days), so its higher mean is mostly driven by a few irregular one-off purchases (fuel, travel, and online retail) rather than exam stress.


## Hypothesis Testing

Since daily spending is right-skewed with zero-spend days, I used Mann-Whitney U, Kruskal-Wallis, and Chi-square/Fisher tests at alpha = 0.05. Six of nine tests are significant:

| ID | Metric | Test | Statistic | p-value | Effect Size | Significant |
| :--- | :--- | :--- | :--- | ---: | :--- | :--- |
| H1a | Daily `total_spend` (Exam Win vs. Non-Exam) | Mann-Whitney U | U = 6018.5 | 0.0013 | r = 0.266 | Yes |
| H1b | Daily `total_spend` (Pre-Exam 1-3d vs. Normal) | Mann-Whitney U | U = 2538.0 | 0.0037 | r = 0.312 | Yes |
| H2a | Daily `food_coffee_spend` (TL) | Mann-Whitney U | U = 5838.0 | 0.0058 | r = 0.228 | Yes |
| H2b | Daily `food_coffee_txns` (count) | Mann-Whitney U | U = 6040.0 | 0.0008 | r = 0.271 | Yes |
| H2c | Daily `food_coffee_share` | Mann-Whitney U | U = 4636.5 | 0.7667 | r = -0.025 | No |
| H3 | Delivery day rate (`ordered_delivery`) | Chi-square | chi2 = 3.24 | 0.0719 | OR = 1.76 | No |
| H4 | Late-night txn share (22:00-04:59) | Chi-square | chi2 = 0.29 | 0.5883 | OR = 1.16 | No |
| H5a | `total_spend` across 5 periods | Kruskal-Wallis | H = 12.90 | 0.0118 | eps2 = 0.047 | Yes |
| H5b | `food_coffee_spend` across 5 periods | Kruskal-Wallis | H = 9.79 | 0.0441 | eps2 = 0.030 | Yes |

Food and coffee share (H2c) stays flat because non-food spending increases at the same time. Delivery day rate (H3) has higher odds in exam windows (OR = 1.76) but misses the 0.05 cutoff.

![Hypothesis Test Summary](figures/06_hypothesis_test_summary.png)

## Machine Learning

Using only features known before the day starts (exam proximity, calendar/day-of-week, and lagged 7-day spending within each semester), I evaluated two tasks across the 195 active days:

1. Regression (`total_spend`): 5-fold CV and an 80/20 chronological holdout. Random Forest gets the lowest CV MAE (646.7 TL vs. 652.1 TL median baseline, R2 = -0.013), as irregular non-food purchases make single-day totals noisy.
2. Classification (`ordered_delivery`): 5-fold Stratified CV. Logistic Regression reaches 0.626 ROC-AUC (60.0% accuracy, 0.494 F1) vs. 0.500 for the dummy baseline, with Random Forest at 0.614 ROC-AUC.
3. Ablation check: adding the 9 exam-proximity features improves delivery ROC-AUC for both Logistic Regression (0.597 to 0.626) and Random Forest (0.587 to 0.614), and lowers Random Forest MAE (658.5 to 646.7 TL).

![ML Model Comparison](figures/08_ml_model_comparison.png)

![ML Feature Importance](figures/09_ml_feature_importance.png)

## Limitations

- Single-student observational data shows association rather than causation.
- Fall 2026 ends on Dec 15 (before Fall finals) and has a higher baseline delivery rate (56.2% vs. 33.0% in Spring), with most Fall midterms clustered in November-December. A semester-split check is in `03_hypothesis_testing.ipynb` (`figures/07_spring_vs_fall_check.png`).
- `Post-Exam (1-2d)` only has 8 days, and 195 total days limits model complexity (shallow trees and L2 regularization were used to avoid overfitting).

## Repository Structure

```text
DSA210-Project/
├── data/
│   ├── academic_calendar_daily.csv
│   ├── daily_spending_merged.csv
│   ├── exams_schedule.csv
│   └── transactions_anonymized.csv
├── docs/
│   └── index.html
├── figures/
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda_and_visuals.ipynb
│   ├── 03_hypothesis_testing.ipynb
│   └── 04_ml_modeling.ipynb
└── README.md