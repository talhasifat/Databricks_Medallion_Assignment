# E-commerce data quality with Databricks

How much revenue came from completed orders when payment data includes duplicates, invalid amounts and references to missing orders? This project follows two synthetic CSV files through Bronze, Silver and Gold Delta tables. The pipeline keeps rejected and duplicate records available for reconciliation.

[Input inventory](generator/output/dirty_data_inventory.json) · [Validation rules](sql/rules_matrix.sql) · [Reconciliation SQL](sql/quality_assertions.sql) · [Workspace screenshots](evidence/databricks%20assignment%20evidence) · [Assignment notes](ASSIGNMENT.md)

## What the source data contains

The [Python generator](generator/generate_synthetic_data.py) uses seed `20261119`. The checked-in inventory records **1,000,000 orders and 1,000,000 transactions** before cleaning.

| Input | Example anomaly | Count in the inventory |
| --- | --- | ---: |
| Orders | Duplicate key category for `order_id` | 18,000 |
| Orders | Invalid text in `quantity` | 9,900 |
| Transactions | Orphan `order_id` reference | 7,194 |
| Transactions | Unsupported currency | 9,345 |

These are counts of generated anomalies. A row can contain several issues. Use the reconciliation queries below to measure how many rows were accepted or rejected in a particular run.

## Trace a payment

| Stage | Processing | How to check it |
| --- | --- | --- |
| [Bronze](notebooks/bronze_ingestion.py) | Keep source fields as strings and add the file path, batch ID, ingest time and row hash. | Compare counts for a single batch with the source inventory. |
| [Silver](notebooks/silver_cleaning.py) | Normalize and cast fields, quarantine invalid rows, then rank valid rows within each key. Retain duplicates separately. | Run [quality assertions](sql/quality_assertions.sql) for orders and transactions. |
| [Gold](notebooks/gold_models.py) | Build daily sales, revenue by category and country, payment success by method and customer spending. | Compare [Gold metrics](sql/gold_metrics.sql) against the [independent revenue query](sql/cross_tool_validation.sql). |

**Reconciliation rule** · For each dataset, the Bronze count must equal the sum of accepted, quarantined and duplicate rows. Look for `exact_reconciliation = true` in both result sets.

**Revenue rule** · Join payments to accepted orders on `order_id`. Sum payment amounts only for successful USD transactions on completed orders. Apply the same date filter when comparing Databricks SQL, AI/BI and Power BI.

## Reproduce the pipeline

1. From the repository root, run `python3 generator/generate_synthetic_data.py` in a fresh checkout. It writes CSVs and a new anomaly inventory under `generator/output/`.
2. In a dedicated Databricks workspace or lab schema, run [setup_and_environment.py](notebooks/setup_and_environment.py). The defaults use catalog `workspace`, schema `ecom_poc` and volume `raw_files`. Change the notebook parameters and SQL context together if needed.
3. Upload `orders.csv` and `transactions.csv` to `/Volumes/workspace/ecom_poc/raw_files/` or the corresponding volume in your lab.
4. Run Bronze, Silver and Gold in order. Bronze replaces rows for the selected batch ID. Silver and Gold overwrite their output tables. Use a schema reserved for this exercise.
5. Run the reconciliation and revenue queries. Record the filter window and totals before comparing the [Databricks dashboard notes](dashboards/databricks_bi_notes.md) with the [Power BI notes](powerbi/powerbi_notes.md).

The [Lakeflow job definition](operations/job.json) shows the three task dependencies. Review notebook paths, compute settings and permissions before using it in another workspace. The [access plan](operations/access_plan.md) and [cleanup notes](operations/cleanup_and_trial_notes.md) cover the trial environment.

## Evidence and scope

The repository contains generator counts, notebooks, SQL and [screenshots](evidence/databricks%20assignment%20evidence). The [assignment worksheet](ASSIGNMENT.md) retains open evidence fields. A full cross-tool match and job duration still need recorded results.
