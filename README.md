# Are Toxic Comments Rewarded?

**Toxicity and likes in YouTube comments on Swiss media videos about politics and society**

Data Analytics HS 2026 · ZHAW · Group 13 · Ivana Simic, Michèle Kiener

---

## Research questions

| | Question | Hypothesis |
|---|---|---|
| **RQ1** | Do toxic comments receive more likes than factual ones? | H1: Toxicity has a positive effect on likes. |
| **RQ2** | Does the effect differ between topics (migration, climate, gender equality; sport as control group)? | H2: Strongest for polarising topics, near zero for sport. |
| **RQ3** | Is the effect stronger before close popular votes (yes share 45–55 %)? | H3: Stronger when the vote is close. |

## Main findings

- **Toxicity is penalised, not rewarded:** in all topics and channel types, toxic comments receive fewer likes. Negative binomial regression (controlling for timing, comment length and video views): a maximally toxic comment receives about **60–80 % fewer likes** in opinion media and 50–60 % fewer in established media (significant for migration and climate) → **H1 rejected**.
- **No significant differences between topics** compared to sport → **H2 not supported**. The penalty is stronger in opinion media (p = 0.050).
- **No significant difference between close and clear votes** (also with continuous closeness) → **H3 not supported** (only 23 votes).
- **Validation:** the toxicity model is conservative (precision 0.69, recall 0.37 vs. our consensus labels), i.e. it underestimates toxicity.

## Data

| Source | Collected via | Content |
|---|---|---|
| YouTube Data API v3 | own API requests (Python `requests`) | 7 Swiss media channels, 14,378 videos since 2023, 84,529 top-level comments |
| opendata.swiss (FSO) | JSON files per voting day | 33 federal popular votes 2023–2026 (yes share, also per canton) |
| Canton boundaries | GeoJSON ([click_that_hood](https://github.com/codeforgermany/click_that_hood)) | 26 cantons, for the maps in notebook 09 |

After cleaning, integration and sampling: **36,659 comments** from 828 videos (integration log in notebook 04). Usernames are not stored.

## Methods

Data collection (API) → integration (keyword + time-window matching of videos to votes) → SQLite database → language filter → toxicity score with a pre-trained German model (`ml6team/distilbert-base-german-cased-toxic-comments`) → EDA → negative binomial regression with interactions (clustered standard errors), OLS baseline, train/test evaluation → Chi² test, two-way ANOVA, Spearman correlation → k-means clustering → manual validation of the toxicity model (300 comments, two coders, Cohen's κ) → maps of the cantonal results of close votes (geopandas).

## Repository structure

```
notebooks/
  01_collect_youtube.ipynb     channel check, video list, topic assignment
  02_collect_votes.ipynb       vote results, matching videos ↔ votes
  03_collect_comments.ipynb    comment collection
  04_database.ipynb            cleaning, integration log, SQLite database
  05_toxicity.ipynb            language filter, toxicity scores
  06_eda.ipynb                 exploratory data analysis
  07_models.ipynb              regression, statistical tests, k-means
  08_validation.ipynb          validation of the toxicity model
  09_geodata.ipynb             cantonal vote results and maps (geodata)
figures/                       all figures used in the presentation
ai_log.md                      documentation of AI usage
requirements.txt               Python packages
```

`data/` and `db/` are **not** in this repository because they contain comment texts (privacy). They are included in the ZIP file submitted on Moodle.

## How to run

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows (Git Bash: source .venv/Scripts/activate)
pip install -r requirements.txt
```

Create a file `.env` in the project folder with your own key:

```
YOUTUBE_API_KEY=your-key
```

Run the notebooks in order (01 → 09). Note: scoring the toxicity in notebook 05 takes about 75 minutes on a laptop.

## AI usage

AI (Claude) was used for code, explanations and documentation. Details, advantages and limitations: see [`ai_log.md`](ai_log.md).
