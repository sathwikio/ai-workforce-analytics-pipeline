# Job Displacement Tracker

A small Databricks / PySpark medallion-architecture (Bronze → Silver → Gold) notebook project
that summarizes AI usage-exposure metrics from the Anthropic Economic Index labor-market
impact datasets. Those datasets are derived from O*NET task and occupation data.

> **Scope note:** This repository contains the notebooks only. It does not include the input
> CSVs, a Tableau workbook, or a live dashboard. The Gold tables can be exported to CSV and
> uploaded to Tableau Public manually.

## What is in this repository

| Path | Purpose |
| --- | --- |
| `job_exposure/01_ingestion_job_exposure.ipynb` | Load `job_exposure.csv` into a Bronze Delta table |
| `job_exposure/02_silver_job_exposure.ipynb` | Clean and trim occupation exposure records into a Silver table |
| `job_exposure/03_gold_job_exposure.ipynb` | Aggregate mean `observed_exposure` by 2-digit SOC major group |
| `task_penetration/01_ingestion_task_penetration.ipynb` | Load `task_penetration.csv` into a Bronze Delta table |
| `task_penetration/02_silver_task_penetration.ipynb` | Clean task text and keep penetration values in `[0, 1]` |
| `task_penetration/03_gold_task_penetration.ipynb` | Regex-categorize tasks, compute action-verb averages, and export three Gold tables to CSV |
| `docs/DATA_SOURCES.md` | Dataset provenance, versions, checksums, and license/attribution |
| `docs/SETUP.md` | Reproducible Databricks setup and run order |

## What the pipelines actually compute

- **`job_exposure`**: reads `occ_code`, `title`, `observed_exposure`; drops duplicates and null
  rows and trims text. The Gold table (`gold_industry_exposure`) averages `observed_exposure`
  by the first two characters of `occ_code` (the SOC major group). It does **not** calculate
  per-occupation exposure scores or skill-level trends.
- **`task_penetration`**: reads `task`, `penetration`; drops duplicates and null rows, keeps
  `penetration` between 0 and 1, and lowercases/trims task text. The Gold layer then:
  - buckets task text with a regex into `Cognitive/Analytical`, `Physical/Manual`, or `Other`
    and reports average penetration and task counts (`gold_task_category_penetration`);
  - computes average penetration per first-word action verb for verbs with at least 20 tasks
    (`gold_action_verbs`);
  - exports `gold_industry_exposure`, `gold_task_category_penetration`, and `gold_action_verbs`
    to CSV folders under the configured volume for optional manual upload to Tableau Public.

## Data and attribution

The input CSVs are **not** redistributed in this repository. Download them from the Anthropic
Economic Index dataset on Hugging Face:

- Dataset: <https://huggingface.co/datasets/Anthropic/EconomicIndex>
- Release used by these notebooks: `labor_market_impacts/2026_03/`
  (`job_exposure.csv`: 756 rows; `task_penetration.csv`: 17,998 rows)
- Dataset card license: MIT. The data incorporates O*NET 20.1 and 27.2 information by the
  U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under
  CC BY 4.0. O*NET® is a trademark of USDOL/ETA. USDOL/ETA has not approved, endorsed, or
  tested these modifications.

See [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md) for exact URLs, SHA-256 checksums, column
schemas, and the full attribution text. Note that the dataset publisher also released a
`2026_12` update with revised scores; pin `2026_03` to reproduce the original notebooks.

## Quick start

Full step-by-step instructions are in [docs/SETUP.md](docs/SETUP.md). In short:

1. Create a Databricks catalog and the `bronze`, `silver`, `gold` schemas plus a volume
   (defaults: catalog `workspace`, volume `practice` — the same names the notebooks originally
   hard-coded).
2. Download `job_exposure.csv` and `task_penetration.csv` from the pinned `2026_03` release and
   upload them to `/Volumes/<catalog>/<bronze_schema>/<volume>/`.
3. Open the notebooks in Databricks and run them in order:
   `job_exposure/01` → `02` → `03`, then `task_penetration/01` → `02` → `03`.
4. Each notebook starts with a parameter cell that creates widgets for `catalog`,
   `bronze_schema`, `silver_schema`, `gold_schema`, and `volume`. Change the widget values to
   use different names; the defaults preserve the original layout.

## Requirements

- A Databricks workspace with Unity Catalog and a cluster running Databricks Runtime 15.4 LTS
  or newer (PySpark ≥ 3.5, Python 3.11).
- `requirements.txt` lists the Python dependency used by the notebooks (`pyspark>=3.5.0`).
- Tableau Public is optional and used only for manual CSV upload.

## License

The repository code is licensed under the MIT License; see [LICENSE](LICENSE). The input data
is subject to the Anthropic Economic Index dataset terms and O*NET CC BY 4.0 attribution as
described in [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md).
