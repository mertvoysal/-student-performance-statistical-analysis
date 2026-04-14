# Student performance (math & language)

Small end-to-end project: load a messy CSV, reshape it to one row per student, summarize and plot the scores, then run a few standard tests (Welch t-test, one-way ANOVA, Tukey HSD).

## Data

`Scores.csv` is long format (one row per student–subject). It uses `;` as separator and comma decimals in places (e.g. `80,5`).

## What’s in the repo

| File | Purpose |
|------|---------|
| `Analysis.ipynb` | Full workflow + printed test output |
| `Scores.csv` | Raw input |
| `report.md` | Write-up source (Pandoc-friendly Markdown with some LaTeX) |
| `report.pdf` | Exported report for quick reading |
| `requirements.txt` | Python deps for the notebook |

## Run it

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open `Analysis.ipynb` and run cells top to bottom.

## PDF

`report.pdf` is already in the repo. If you change `report.md` and want to rebuild the PDF locally, you need Pandoc and a LaTeX engine (e.g. XeLaTeX). Example:

```bash
pandoc report.md -o report.pdf --from "markdown+tex_math_single_backslash" --pdf-engine=xelatex
```

That’s optional; reviewers usually only skim the PDF or the notebook.
