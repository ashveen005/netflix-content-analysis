# Netflix Content Analysis

Exploratory analysis of 8,807 Netflix movies and TV shows using Python, pandas, NumPy, Matplotlib, and Seaborn.

## Questions explored

- How is the catalogue split between movies and TV shows?
- Which countries are associated with the most titles?
- How did content additions change over time?
- What data-quality issues need cleaning before analysis?

## Key findings

- Movies account for **69.62%** of titles (6,131), while TV shows account for **30.38%** (2,676).
- The United States leads in represented titles, followed by India and the United Kingdom.
- Content additions increased substantially during the late 2010s.
- The director field has the most missing values, at about 30% of records.
- Three movie durations were incorrectly stored in the rating column and were corrected during cleaning.

## Data cleaning

- Replaced missing categorical values with `Unknown` where appropriate.
- Corrected three duration values that had been stored as ratings.
- Converted `date_added` to datetime.
- Extracted year and month added.
- Separated movie duration in minutes from TV-show seasons.

## Limitations

The dataset is historical, ending in 2021, and the final year is incomplete. It describes catalogue availability, not viewing behaviour or audience popularity.

## How to run

1. Download the Netflix Movies and TV Shows dataset from Kaggle.
2. Save `netflix_titles.csv` as `data/raw/netflix_titles.csv`.
3. Open `netflix_content_analysis.ipynb` in Jupyter Notebook.
4. Run the cells from top to bottom.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
