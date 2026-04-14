# Student Performance Statistical Analysis

Portfolio-ready statistical analysis project exploring student achievement patterns in mathematics and language.

## Overview

This project analyzes student performance data using a complete workflow:
- data loading with locale-specific numeric parsing,
- data cleaning and reshaping (long to wide),
- descriptive statistics and visualization,
- inferential testing (Welch t-tests, one-way ANOVA),
- post-hoc analysis (Tukey HSD),
- reproducible reporting in notebook and PDF formats.

The goal is to demonstrate practical statistical reasoning and clear communication of evidence from real tabular data.

## Dataset

- **File:** `Scores.csv`
- **Format:** long-format records (student, subject, score)
- **Delimiter:** semicolon (`;`)
- **Decimal style:** mixed with comma decimal values (for example `80,5`)

After preprocessing and reshaping, the analysis uses a student-level dataset with separate math and language score columns.

## Methods Used

- Data cleaning and validation
- Long-to-wide transformation
- Descriptive statistics (mean, median, standard deviation, quartiles)
- Boxplot-based exploratory comparison
- Welch two-sample t-test (gender differences)
- One-way ANOVA (parental education groups)
- Tukey HSD post-hoc comparisons

## Tools and Libraries

- Python
- Jupyter Notebook
- NumPy
- pandas
- seaborn
- matplotlib
- SciPy
- statsmodels

## Key Findings (High Level)

- Language mean score is higher than mathematics mean score in the sample.
- Gender differences are statistically significant in both subjects.
- Parental education groups show significant mean differences.
- Tukey HSD indicates that the high-school parental-education group drives several significant contrasts.

## Repository Structure

- `README.md` - project overview and usage instructions
- `Analysis.ipynb` - full reproducible analysis notebook
- `Scores.csv` - input dataset
- `report.md` - written technical report source
- `report.pdf` - compiled portfolio report
- `requirements.txt` - Python dependencies

## How to Run

1. Create and activate a virtual environment (recommended).
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter:

```bash
jupyter notebook
```

4. Open `Analysis.ipynb` and run all cells in order.

## Optional: Rebuild the PDF Report

If Pandoc + XeLaTeX are installed:

```bash
pandoc report.md -o report.pdf --from "markdown+tex_math_single_backslash" --pdf-engine=xelatex
```

## Notes

- Analysis results are preserved from the original notebook workflow.
- Project wording is intentionally neutral and portfolio-focused.
