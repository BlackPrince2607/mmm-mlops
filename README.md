# Sobeys MMM - Data Engineering Platform

Architecture scaffold only (no implementation code).

## Structure

- `config/` — pipeline configuration
- `geography/src/{bronze,silver,gold}/` — geography medallion layers
- `media/src/{bronze,silver,gold}/` — media medallion layers
- `tests/{unit,integration,end_to_end,validation}/` — test layout
- `utils/` — shared utilities
- `docs/` — documentation placeholders

## Technology Stack

- Python, PySpark, SQL
- Azure Databricks, ADLS, Delta Lake
