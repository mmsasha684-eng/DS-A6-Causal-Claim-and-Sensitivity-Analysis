# DS-A6: Causal Claim and Sensitivity Analysis

## Project Overview
This project examines the relationship between
weekly study time and final mathematics grades.

## Dataset
- Source: UCI Student Performance Dataset
- File: student-mat.csv
- Sample size: 395 students
- Control group: 303 students
- Treatment group: 92 students
- Random seed: 42

## Methods
- Average Treatment Effect (ATE)
- Directed Acyclic Graph (DAG)
- Regression analysis
- Sensitivity analysis
- Heterogeneity and fairness analysis
- Responsible decision-making

## Main Results

| Model | Estimate | P-value |
|---|---:|---:|
| Unadjusted | 1.230 | 0.030 |
| Adjusted | 0.743 | 0.182 |

The results show an association but do not
establish a causal effect.

## Reproducibility
The project includes a Python notebook,
PDF report, dataset, figures, analysis
results, and software requirements.

## AI Disclosure
ChatGPT was used for learning, coding,
debugging, and writing assistance.
The student actively participated in
data analysis and result verification.

## Author
Murun Bat-Orgil

## Version
v1.0.0 (planned) - December 2026
