# Swiggy Restaurant Catalog Decision Pack

This capstone analyzes a reproducible synthetic restaurant catalog extract and recommends where Swiggy's category team should invest next. The generated raw dataset is intentionally excluded from Git; create it locally by running `generate_data.py`.

## Run order

From the repository root:

```bash
pip install -r requirements.txt
python3 generate_data.py
python3 code/part_a.py
python3 code/part_b.py
python3 code/part_c.py
```

The scripts write their results to `outputs/`.

## Dataset fingerprint

The generated `data/restaurants_raw.csv` contains:

```text
rows = 1665
sum of monthly_orders = 538485
sum of price_for_two = 800700
```

## Cleaning decisions

- Exact duplicate rows are removed, keeping the first occurrence, to avoid counting the same listing twice.
- Data defects are counted before they are changed.
- City and cuisine spellings are standardized to prevent category fragmentation.
- Impossible ratings, prices, and negative order counts are replaced with medians computed from valid values on the de-duplicated table.
- Blank ratings are filled with the mean after impossible ratings have been replaced.
- Analysis is limited to the eight Tier-1 cities.
- Continuous prices are grouped into actionable price tiers.

The three medians are calculated on valid values from the de-duplicated table across all cities, before replacement. The rating mean is calculated after impossible values are replaced and before blanks are filled.

## Project contents

- `code/`: the Part A, B, and C analysis scripts.
- `outputs/`: result summaries, tables, score data, and the dataset fingerprint.
- `docs/`: the executive memo, KPI tree, data dictionary, chart specification, and findings.
- `agent/`: the grounding specification and baseline/verification records for the catalog investment assistant.

## AI help

Gemini helped verify and assemble the scripts in `code/`, regenerate and cross-check the files in `outputs/`, and prepare this README and the text files in `docs/` and `agent/`. Every number in `docs/` and `agent/` was checked against the generated `outputs/` files.
