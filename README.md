# Data Cleaning & Analysis (SQL + Python)

**Owner:** Collins Okechukwu Okoro  
**Last Updated:** 2025-10-01

## Overview
End-to-end analytics project demonstrating data cleaning with Python (pandas), exploratory analysis, and SQL queries for business questions. Results are summarized with simple visualizations.

## Dataset
- Placeholder: Replace `data/RAW_dataset.csv` with your chosen dataset (e.g., Netflix Titles, World Population, Global Superstore subset).
- Data source link: _add the public URL here_.

## Tech Stack
- Python: pandas, numpy, matplotlib
- SQL: SQLite or PostgreSQL (scripts in `/sql_queries`)
- Optional: Power BI for visuals (screens in `/images`)

## Project Steps
1. **Data Intake** — load CSV(s) from `/data`.
2. **Cleaning** — handle missing values, types, and duplicates.
3. **Exploration** — descriptive stats, correlations.
4. **SQL Analysis** — answer business questions with joins, groups, windows.
5. **Visualization** — charts to communicate insights.
6. **Insights** — bullet list of key takeaways.

## Repo Structure
```
data-cleaning-sql-python/
├─ data/                  # raw/processed data files
├─ notebooks/
│  └─ 01_cleaning_eda.ipynb  # start here
├─ sql_queries/
│  ├─ schema.sql
│  └─ analysis_queries.sql
├─ images/
│  └─ sample_charts.png
├─ LICENSE
├─ .gitignore
└─ README.md
```

## How to Run
```bash
# 1) create and activate a virtual environment (optional)
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2) install deps
pip install pandas numpy matplotlib jupyter ipykernel sqlalchemy

# 3) start notebook
jupyter notebook notebooks/01_cleaning_eda.ipynb
```

## Results (to be filled after analysis)
- [ ] Top 3 insights
- [ ] 1–2 charts saved in `/images`
- [ ] 3–5 SQL answers to real questions

## License
MIT
