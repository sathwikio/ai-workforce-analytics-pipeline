# Reproducible Databricks setup

These steps reproduce the full Bronze → Silver → Gold flow on Databricks. The notebooks keep
the original default names (`catalog=workspace`, schemas `bronze`/`silver`/`gold`, volume
`practice`) but every name is a widget you can override.

## 1. Prerequisites

- A Databricks workspace with Unity Catalog enabled.
- Permission to create a catalog (or an existing catalog you can use) and schemas/volumes.
- A cluster running Databricks Runtime **15.4 LTS or newer** (PySpark ≥ 3.5, Python 3.11).
  Serverless compute with PySpark works as well.
- Outbound access from your machine to `huggingface.co` to download the two CSV files.

## 2. Create the catalog, schemas, and volume

Run the following in a Databricks SQL editor or notebook. Replace `workspace` with an existing
catalog if you do not have `CREATE CATALOG` permission.

```sql
CREATE CATALOG IF NOT EXISTS workspace;
USE CATALOG workspace;

CREATE SCHEMA IF NOT EXISTS bronze;
CREATE SCHEMA IF NOT EXISTS silver;
CREATE SCHEMA IF NOT EXISTS gold;

CREATE VOLUME IF NOT EXISTS bronze.practice;
```

This creates `/Volumes/workspace/bronze/practice/`, matching the notebooks' default
`VOLUME_PATH`.

## 3. Download and upload the input data

Download the pinned `2026_03` release files (see [DATA_SOURCES.md](DATA_SOURCES.md) for
provenance and checksums):

```sh
mkdir -p data
curl -fL -o data/job_exposure.csv \
  https://huggingface.co/datasets/Anthropic/EconomicIndex/resolve/main/labor_market_impacts/2026_03/job_exposure.csv
curl -fL -o data/task_penetration.csv \
  https://huggingface.co/datasets/Anthropic/EconomicIndex/resolve/main/labor_market_impacts/2026_03/task_penetration.csv

# Verify the pinned files (macOS/Linux)
shasum -a 256 data/job_exposure.csv data/task_penetration.csv
# expected:
# 4f0a3adf5feeb2ec5f5d02ab18cc5e851a2a4b8470bde84c0c9335017be12d68  data/job_exposure.csv
# 85bee872db1d55d3e9a7f4e89da5ae4a5d59aa8ec875d728fbf4b7d820984616  data/task_penetration.csv
```

Upload both files to `/Volumes/workspace/bronze/practice/`:

- **UI:** Catalog → `workspace` → `bronze` → `practice` → **Upload to this volume** → select
  `job_exposure.csv` and `task_penetration.csv`.
- **CLI (alternative):**

  ```sh
  databricks fs cp data/job_exposure.csv dbfs:/Volumes/workspace/bronze/practice/job_exposure.csv
  databricks fs cp data/task_penetration.csv dbfs:/Volumes/workspace/bronze/practice/task_penetration.csv
  ```

If you use different names, set the matching widget values in every notebook (step 4).

## 4. Import the notebooks and set parameters

Import this repository into Databricks (Workspace → **Add** → **Git folder**, or import the
notebooks manually). Each notebook begins with a **Pipeline parameters** cell that creates
widgets:

| Widget | Default | Used for |
| --- | --- | --- |
| `catalog` | `workspace` | Catalog qualifier for all tables |
| `bronze_schema` | `bronze` | Bronze tables and volume path |
| `silver_schema` | `silver` | Silver tables |
| `gold_schema` | `gold` | Gold tables |
| `volume` | `practice` | Volume holding input CSVs and CSV exports |

To use different names, edit the defaults in the parameter cell or change the widget values at
the top of the notebook and re-run the cell. All table references use
`` `catalog`.`schema`.`table` `` and the volume path is
`/Volumes/<catalog>/<bronze_schema>/<volume>`.

## 5. Run order

Run each notebook on a cluster with the parameter cell executed first:

1. `job_exposure/01_ingestion_job_exposure.ipynb`
   - Reads `<VOLUME_PATH>/job_exposure.csv`
   - Writes `bronze.bronze_job_exposure`
2. `job_exposure/02_silver_job_exposure.ipynb`
   - Reads `bronze.bronze_job_exposure`
   - Writes `silver.silver_job_exposure`
3. `job_exposure/03_gold_job_exposure.ipynb`
   - Reads `silver.silver_job_exposure`
   - Writes `gold.gold_industry_exposure`
4. `task_penetration/01_ingestion_task_penetration.ipynb`
   - Reads `<VOLUME_PATH>/task_penetration.csv`
   - Writes `bronze.bronze_task_penetration`
5. `task_penetration/02_silver_task_penetration.ipynb`
   - Reads `bronze.bronze_task_penetration`
   - Writes `silver.silver_task_penetration`
6. `task_penetration/03_gold_task_penetration.ipynb`
   - Reads `silver.silver_task_penetration`
   - Writes `gold.gold_task_category_penetration` and `gold.gold_action_verbs`
   - Exports three Gold tables to CSV folders under `<VOLUME_PATH>/`:
     `export_industry_exposure/`, `export_task_category/`, `export_action_verbs/`
   - Requires `gold.gold_industry_exposure` from step 3 to exist for the first export.

## 6. Outputs and optional Tableau Public upload

Gold tables live under `workspace.gold.*`. Each `export_*` folder is a Spark CSV directory
containing `_SUCCESS`, `part-*.csv`, and the header row; download the `part-*.csv` file from the
volume. No Tableau workbook or dashboard is included in this repository — uploading the CSVs to
Tableau Public and building any visualizations is a manual, optional step.

## 7. Local validation

The notebooks are Databricks notebooks; a Databricks workspace is recommended for production
use. For an end-to-end local check, they were executed in order on 2026-12-28 with PySpark
3.5.5, delta-spark 3.2.1 and OpenJDK 17 against the pinned `2026_03` CSVs (catalog/schemas
redirected to `spark_catalog.bronze/silver/gold` and a local volume path). Results:

| Output | Rows |
| --- | ---: |
| `bronze.bronze_job_exposure` | 756 |
| `silver.silver_job_exposure` | 756 |
| `gold.gold_industry_exposure` (and `export_industry_exposure` CSV) | 22 |
| `bronze.bronze_task_penetration` | 17,998 |
| `silver.silver_task_penetration` | 17,992 |
| `gold.gold_task_category_penetration` (and `export_task_category` CSV) | 3 |
| `gold.gold_action_verbs` (and `export_action_verbs` CSV) | 164 |

For a quick static syntax check outside Databricks:

```sh
python3 - <<'PY'
import ast, json, pathlib
for p in sorted(pathlib.Path('.').glob('*/*.ipynb')):
    nb = json.loads(p.read_text())
    for cell in nb['cells']:
        if cell['cell_type'] == 'code':
            ast.parse(''.join(cell['source']))
    print('syntax OK:', p)
PY
```
