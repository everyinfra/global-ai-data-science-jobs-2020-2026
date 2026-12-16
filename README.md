# Global AI & Data Science Job Market Salaries & Skills Dataset (2020–2026)

> Six-year global AI/ML/Data Science job salaries, remote ratios, experience levels, and required skills — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-274,666-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`274,666` total rows, `1.5 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/global-ai-data-science-jobs-2020-2026/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `skills_demand.parquet` | 224,605 | 0.66 MB | [Download Parquet](https://github.com/everyinfra/global-ai-data-science-jobs-2020-2026/rel |
| `ai_jobs.parquet` | 50,000 | 0.85 MB | [Download Parquet](https://github.com/everyinfra/global-ai-data-science-jobs-2020-2026/rel |
| `country_ai_trends.parquet` | 42 | 0.00 MB | [Download Parquet](https://github.com/everyinfra/global-ai-data-science-jobs-2020-2026/rel |
| `data_dictionary.parquet` | 13 | 0.00 MB | [Download Parquet](https://github.com/everyinfra/global-ai-data-science-jobs-2020-2026/rel |
| `job_title_mapping.parquet` | 6 | 0.00 MB | [Download Parquet](https://github.com/everyinfra/global-ai-data-science-jobs-2020-2026/rel |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `skills_demand.parquet` | 224,605 | 0.66 MB | job_id, skill, skill_category, skill_level |
| `ai_jobs.parquet` | 50,000 | 0.85 MB | job_id, job_title, company_type, industry, country |
| `country_ai_trends.parquet` | 42 | 0.00 MB | country, year, total_ai_jobs, avg_salary_usd, remote_percentage |
| `data_dictionary.parquet` | 13 | 0.00 MB | file, column, description |
| `job_title_mapping.parquet` | 6 | 0.00 MB | job_title, standardized_title, role_category |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/global-ai-data-science-jobs-2020-2026/releases/download/v2026.12/skills_demand.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("skills_demand.parquet")
```

## Schema Preview (`skills_demand.parquet`)

| Column | Parquet Type |
| --- | --- |
| `job_id` | `VARCHAR` |
| `skill` | `VARCHAR` |
| `skill_category` | `VARCHAR` |
| `skill_level` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Collect live job postings, salaries, and hiring trends across LinkedIn, Indeed & Glassdoor via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-aijobs-a&utm_source=github&utm_medium=dataset&utm_campaign=global-ai-data-science-jobs-2020-2026
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset mann14/global-ai-and-data-science-job-market-20202026 and original public platform records) and enriched with reproducible refresh tooling._
