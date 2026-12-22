# Data checks

Table: `chrome-ux-report.materialized.device_summary`

| # | Check | Answer | Evidence | Date |
|---|---|---|---|---|
| 1 | Month column names and types | date (DATE), yyyymm (INTEGER), yyyymmdd (STRING) | Schema tab | 2026-12-22 |
| 2 | Does `rank` exist? | ... | Schema tab | 2026-12-22 |
| 3 | Type of `fast_lcp` and `device` | ... | Schema tab | 2026-12-22 |
| 4 | Partitioning and clustering | ... | Details tab | 2026-12-22 |
| 5 | Table size and row count | ... | Details tab | 2026-12-22 |
| 6 | Values of `device` | (to check: query 02) | | |
| 7 | First month with non-null `fast_lcp` | (to check: query 02) | | |
| 8 | Decimals in `fast_lcp` | (to check: query 03) | | |

## Consequences
- Always filter on `date` (the partition column); filtering on `yyyymm` may scan the whole table.
- ...
