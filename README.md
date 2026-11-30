Here is a clean, recruiter-ready README.md tailored to the exact code, metrics,
and results from your notebook.

On GitHub, open your nba-player-efficiency-eda repo → click the pencil icon (✏️)
on README.md → replace everything with this → click Commit changes:

# NBA Player Scoring & Efficiency EDA (2025–26 Season)

An Exploratory Data Analysis (EDA) of **2025–26 NBA per-game player statistics** built in Google Colab using **Python (Pandas, Matplotlib)**. This project cleans raw NBA stats, calculates player scoring and playmaking efficiency metrics, and visualizes key performance trends across 350 rotation players.

---

## Tools Used
- **Language & Libraries:** Python, Pandas, Matplotlib
- **Environment:** Google Colab
- **Data Source:** Basketball-Reference (`nba_2026_stats.csv` — 2025–26 NBA Per-Game Stats)

---

## Data Cleaning & Preprocessing
Starting from raw season exports, the dataset was cleaned through the following steps:
1. **Column Selection:** Retained 10 core performance columns (`Player`, `Pos`, `G`, `MP`, `FGA`, `FTA`, `TRB`, `AST`, `TOV`, `PTS`).
2. **Summary Row Removal:** Filtered out the non-player `League Average` footer row.
3. **Deduplication:** Removed duplicate team-split rows for traded players (`drop_duplicates(subset=['Player'])`), resulting in **582 unique players**.
4. **Missing Values:** Removed incomplete rows using `dropna()`.
5. **Rotation Filtering:** Filtered to regular rotation players (`G >= 20`, `MP >= 15`, `TOV > 0`), leaving **350 players** for fair efficiency comparisons.

---

## Engineered Efficiency Metrics
- **Points per Minute (`PTS_per_Min`):** `PTS / MP` — measures scoring output relative to time on the court.
- **Assist-to-Turnover Ratio (`AST_TOV_Ratio`):** `AST / TOV` — evaluates ball-handling and playmaking efficiency.
- **True Shooting % (`TS_Pct`):** `(PTS / (2 * (FGA + 0.44 * FTA))) * 100` — measures overall shooting efficiency across 2-pointers, 3-pointers, and free throws.

---

## Visualizations & Key Insights
All charts can be viewed directly inside [`NBA_Player_Efficiency_EDA.ipynb`](./NBA_Player_Efficiency_EDA.ipynb):

1. **Top 10 NBA Scorers (Horizontal Bar Chart):**
   - **Luka Dončić (33.5 PPG)** leads the league in scoring volume, followed by **Shai Gilgeous-Alexander (31.1 PPG)**, **Anthony Edwards (28.8 PPG)**, **Jaylen Brown (28.7 PPG)**, and **Tyrese Maxey (28.3 PPG)**.
   - Among top scorers, **Shai Gilgeous-Alexander** stands out with elite two-way efficiency (**66.6% True Shooting** and a **3.00 Assist-to-Turnover ratio**).
2. **Minutes Played vs. Points Per Game (Scatter Plot):**
   - Shows a strong positive correlation between playing time (`MP`) and scoring volume (`PTS`), while highlighting high-efficiency outliers who score above expectation per minute.
3. **Average True Shooting % by Position (Bar Chart):**
   - Compares scoring efficiency across the five standard positions (`PG`, `SG`, `SF`, `PF`, `C`), highlighting positional differences in shot selection and efficiency.

---

## Repository Structure
- `NBA_Player_Efficiency_EDA.ipynb` — Complete Google Colab notebook with code, tables, and charts
- `nba_2026_stats.csv` — 2025–26 NBA per-game player statistics dataset
- `README.md` — Project documentation and key findings

(Tip: Glance at your Chart 3 in Colab—if Centers C had the tallest bar, you can
add - **Centers (C)** led all positions in average True Shooting % due to
higher-percentage shots near the rim. right under bullet #3!)
