# Project Labs (Team 32)

How accurate are Polymarket prices? We take resolved Yes/No markets in four categories (Politics, Sports, Tech, Crypto), record each market's price 7, 3 and 1 day before its deadline, and compare the prices with what happened.

## Layout

| Path | What it is |
| --- | --- |
| `politics/`, `sports/`, `tech/`, `crypto/` | one folder per category: the notebook that builds the dataset, the dataset (CSV) and `raw/` (the downloaded API replies) |
| `main.ipynb` | calibration charts for each category and all together, and the Brier score table |
| `models.ipynb` | regressions, random forests and monotonic gradient boosting against the raw price |

## Datasets

| Category | Markets | Resolved Yes |
| --- | --- | --- |
| Politics | 2,438 | 361 (14.8%) |
| Sports | 5,000 | 1,829 (36.6%) |
| Tech | 306 | 27 (8.8%) |
| Crypto | 262 | 15 (5.7%) |

Columns:

| Column | Meaning |
| --- | --- |
| `slug` | market ID on Polymarket |
| `category` | Politics, Sports, Tech or Crypto |
| `volume` | dollars traded over the market's whole life |
| `close_date` | the day the market closed |
| `price_7d`, `price_3d`, `price_1d` | Yes price 7, 3 and 1 day before the deadline |
| `outcome` | 1 if it resolved Yes, 0 if No |

## Rules

The four category notebooks run the same code; only `CATEGORY` changes. Each notebook has a decision log with the counts dropped at every step.

- Deadlines from 1 January 2025 to 12 November 2026
- Each event belongs to one category, in the order Crypto, Tech (including AI), Politics, Sports
- The event has at least $5,000 traded
- One random Yes/No market per event; the filters are applied after the pick and a failed market is never replaced
- One random market per repeated question (`seriesSlug`), except in Sports
- Prices are taken 7, 3 and 1 day before the deadline and must be at most 24 hours old; markets that closed before the 1-day point are dropped
- The picked market has at least $500 traded
- Sports is a random sample of 5,000; the other categories keep every market that passes

Prices come from Polymarket's Data API (`data-api.polymarket.com/v2/prices-history`); events and outcomes come from the Gamma API.

## Running

Needs Python with `pandas`, `numpy`, `requests`, `matplotlib`, `statsmodels` and `scikit-learn`.

- Category notebooks: run from inside their own folder. They reuse what's in `raw/` and only download what's missing, then save the CSV next to the notebook.
- `main.ipynb` and `models.ipynb`: run from the repo root
