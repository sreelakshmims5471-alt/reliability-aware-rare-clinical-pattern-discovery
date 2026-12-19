# Reliability-Aware Rare Clinical Pattern Discovery for 30-Day Hospital Readmission Analysis

## 1. Project Overview

This project investigates the discovery of rare clinical patterns associated with 30-day hospital readmission.

Traditional frequent pattern mining methods mainly focus on patterns that occur frequently. However, less frequent patterns may also contain useful clinical information. The challenge is that rare patterns can sometimes be unreliable because of limited observations.

This project explores a reliability-aware approach to rare clinical pattern discovery by combining pattern mining with statistical validation and stability analysis.

## 2. Objectives

- Discover rare clinical patterns related to 30-day hospital readmission.
- Compare rare patterns with conventional frequent patterns.
- Evaluate discovered patterns using statistical validation.
- Analyse pattern stability across repeated experiments.
- Compare reliability-aware results with baseline approaches.
- Investigate the predictive relevance of discovered patterns.

## 3. Dataset

The primary dataset used is the Diabetes 130-US Hospitals dataset.

It contains hospital encounter information for patients with diabetes and includes clinical and admission-related attributes.

**Target variable:** 30-day hospital readmission.

The project uses publicly available research data. Refer to the original dataset source for access and usage conditions.

## 4. Methodology

The project pipeline includes:

1. Data loading and preprocessing.
2. Feature transformation and transaction construction.
3. Frequent pattern mining.
4. Rare pattern mining.
5. Statistical validation.
6. Stability analysis through repeated runs.
7. Comparison with baseline approaches.
8. Predictive relevance evaluation.
9. Sensitivity analysis.
10. Reliability score comparison.

## 5. Experimental Outputs

The `outputs/` directory contains the generated CSV results:

| File | Description |
|---|---|
| `naive_rare_rules.csv` | Baseline rare patterns |
| `frequent_rules.csv` | Frequent pattern mining results |
| `comparison.csv` | Pattern comparison results |
| `base_paper_rules.csv` | Base-paper rule results |
| `base_paper_reliability.csv` | Reliability analysis of base-paper rules |
| `repeated_runs.csv` | Results from repeated experiments |
| `repeated_runs_summary.csv` | Summary of repeated-run analysis |
| `predictive_check.csv` | Predictive evaluation results |
| `reliable_rules_adjusted_OR.csv` | Reliability-aware rules with adjusted odds ratios |
| `sensitivity_summary.csv` | Sensitivity analysis results |
| `score_comparison.csv` | Reliability score comparison |
| `reliability_aware_rules.csv` | Final reliability-aware patterns |

## 6. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Machine Learning and Data Analytics libraries
- Association Rule Mining
- Statistical Analysis

## 7. Repository Structure

```text
reliability-aware-rare-clinical-pattern-discovery/
│
├── rare_readmission_pipeline_v6.ipynb
│
├── outputs/
│   ├── naive_rare_rules.csv
│   ├── frequent_rules.csv
│   ├── comparison.csv
│   ├── base_paper_rules.csv
│   ├── base_paper_reliability.csv
│   ├── repeated_runs.csv
│   ├── repeated_runs_summary.csv
│   ├── predictive_check.csv
│   ├── reliable_rules_adjusted_OR.csv
│   ├── sensitivity_summary.csv
│   ├── score_comparison.csv
│   └── reliability_aware_rules.csv
│
└── README.md
```

## 8. How to Run

1. Open the project notebook in Google Colab.
2. Upload or connect to the required dataset.
3. Execute the notebook cells in order.
4. Review the generated experimental results in the `outputs/` directory.

## 9. Research Scope

The project focuses on improving the reliability assessment of rare clinical patterns rather than treating every discovered rare pattern as meaningful.

The results are intended for research and analytical exploration. They are not a clinical diagnostic tool or a substitute for medical decision-making.

## 10. Author

MSc Computer Science (Data Analytics)  
Pondicherry University
