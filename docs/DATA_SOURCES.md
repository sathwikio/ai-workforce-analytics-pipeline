# Data sources, provenance, and licensing

Verified 2026-12-28 against the published upstream files.

## Where the CSV inputs come from

The notebook column names and schemas match the **Anthropic Economic Index** labor-market
impacts data:

- Dataset page: <https://huggingface.co/datasets/Anthropic/EconomicIndex>
- Dataset card: <https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/README.md>
- Labor-market impacts notes:
  <https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/labor_market_impacts/README.md>

The notebooks were written in March 2026 and read the two files from the `2026_03` release:

| File | Download URL | Rows (excl. header) | SHA-256 |
| --- | --- | ---: | --- |
| `job_exposure.csv` | <https://huggingface.co/datasets/Anthropic/EconomicIndex/resolve/main/labor_market_impacts/2026_03/job_exposure.csv> | 756 | `4f0a3adf5feeb2ec5f5d02ab18cc5e851a2a4b8470bde84c0c9335017be12d68` |
| `task_penetration.csv` | <https://huggingface.co/datasets/Anthropic/EconomicIndex/resolve/main/labor_market_impacts/2026_03/task_penetration.csv> | 17,998 | `85bee872db1d55d3e9a7f4e89da5ae4a5d59aa8ec875d728fbf4b7d820984616` |

> **Version note:** On 2026-12-15 the publisher updated `labor_market_impacts` with revised
> observed-exposure scores and a new O*NET 20.1 → 27.2 task crosswalk. The current release is
> `labor_market_impacts/2026_12/` (same columns; different values). The notebooks do not depend
> on a specific release internally, but use the `2026_03` files above to reproduce the original
> March 2026 results. If you use the `2026_12` release, record that choice here.

## Expected schemas

`job_exposure.csv`:

| Column | Type | Notes |
| --- | --- | --- |
| `occ_code` | string | SOC occupation code, e.g. `11-1011` |
| `title` | string | Occupation title |
| `observed_exposure` | double | Observed AI exposure score in `[0, 1]` |

`task_penetration.csv`:

| Column | Type | Notes |
| --- | --- | --- |
| `task` | string | O*NET task statement text |
| `penetration` | double | Task-level AI usage penetration in `[0, 1]` |

The raw CSVs are **not** committed to this repository. Upload them to your Databricks volume as
described in [SETUP.md](SETUP.md).

## Licensing and required attribution

- **Anthropic Economic Index dataset:** the Hugging Face dataset card metadata declares the
  license as **MIT** (checked 2026-12-28). Cite the dataset and its release when reusing it.
- **O*NET:** the dataset incorporates information from the O*NET 20.1 and 27.2 Databases by
  the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under
  the **CC BY 4.0** license. O*NET® is a trademark of USDOL/ETA.

Required attribution language (from the upstream `labor_market_impacts/README.md`):

> This release includes information from the O*NET 20.1 and 27.2 Databases by the U.S.
> Department of Labor, Employment and Training Administration (USDOL/ETA), used under the
> CC BY 4.0 license. O*NET® is a trademark of USDOL/ETA. Anthropic has modified all or some of
> this information. USDOL/ETA has not approved, endorsed, or tested these modifications.

The MIT license in this repository covers the notebook code only; it does not relicense the
upstream data. Do not redistribute the raw CSVs without confirming the upstream terms and
including the O*NET attribution above.

## Data dictionary / methodology limits

- `observed_exposure` and `penetration` are produced by Anthropic's Economic Index
  methodology; this repository only cleans, groups, and exports them. It does not compute
  exposure or penetration scores from raw O*NET data.
- The regex task categories in `task_penetration/03_gold_task_penetration.ipynb` are simple
  keyword heuristics for grouping task text; they are not a validated classification model.
- `gold_industry_exposure` groups by the 2-digit SOC major group only. It is not an
  occupation-level or skill-level analysis.
