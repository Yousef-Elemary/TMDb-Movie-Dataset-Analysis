# 🎬 TMDb Movie Dataset Analysis

What makes a movie succeed? An exploratory analysis of **10,865 movies (1960–2015)**: genres, release years, production companies, and how budget, popularity and revenue relate.

![Budget vs revenue by genre](images/02_genre_budget_revenue.png)

## Key findings

| Question | Answer |
|---|---|
| Most popular genre | **Drama** in total (it has the most films); **Adventure, Sci-Fi, Fantasy** per film |
| Biggest budgets and revenues | **Animation** and **Adventure** (median budget ≈ $67–75M, median revenue ≈ $145–205M, 2010 dollars) |
| Most lucrative year | **2015** (≈ $24.6B inflation-adjusted); spending peaked in **2010** |
| Top studios (≥ 10 films) | **Lucasfilm, Heyday Films, Marvel** by revenue; **Marvel, Pixar** by budget |
| Budget ↔ revenue | Strong positive association (Spearman ρ = 0.66) |
| Return on investment | Median film earns **2.1×** its budget; ~28% don't earn it back; best ROI comes from cheap hits (*Mad Max*, *Halloween*) |

## What makes this analysis careful
- **Missing values handled correctly.** More than half of budget/revenue entries are `0`, which here means *unknown*. They are converted to `NaN` instead of being averaged in.
- **Inflation-adjusted money** (`budget_adj`, `revenue_adj`) for any comparison across years.
- **No double counting.** Genres and companies are exploded into separate tables, so each movie counts once in yearly totals.
- **Size-aware comparisons.** Totals *and* per-film averages/medians, plus a ≥ 10-film minimum for studios (single-film outliers are filtered out).
- **Skew-aware statistics.** Log-scale plots and Spearman correlation instead of Pearson on heavily skewed data.

## Repository structure
```
├── tmdb_analysis.ipynb     # full analysis (already executed, outputs visible on GitHub)
├── data/tmdb-movies.csv.zip
├── images/                 # charts exported from the notebook
├── requirements.txt
└── README.md
```

## Run it yourself
```bash
pip install -r requirements.txt
jupyter notebook tmdb_analysis.ipynb
```

## Tech stack
Python · pandas · NumPy · Matplotlib · Seaborn

## Limitations & next steps
About half the films have no financial data, so money results reflect mainstream releases. Popularity is a snapshot from around 2015. Next steps: model revenue (genre, runtime, release month, cast/director), add vote-average analysis, and study release-month seasonality.
