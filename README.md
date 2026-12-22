# Do websites game Google's Core Web Vitals threshold?

**Status:** week 1 — setup, data checks and pre-registration. No results yet.

## Question

In 2020 Google announced that a site's Core Web Vitals rating would affect search ranking, and rolled this out in 2021–22. A site is rated "good" on LCP (Largest Contentful Paint) when at least 75% of its page loads show their main content within 2.5 seconds, i.e. `fast_lcp` ≥ 0.75.

I test whether, after the announcement, websites **pile up just above 0.75 and thin out just below it**, compared with the months before. A spike would mean owners improved their sites just enough to pass; no spike would mean the line didn't change their behaviour. Either answer will be reported.

## Approach (planned)

1. **Data:** monthly CrUX data per website and device (phone, desktop), from 2019 to the latest month.
2. **Extraction:** SQL in BigQuery counts websites in small `fast_lcp` bins (0.001 wide), per month and device. Only these small counts are downloaded.
3. **Estimation:** bunching estimation (Kleven 2016). Fit a smooth curve to the counts away from 0.75, then measure the excess just above the line and the missing mass just below it, month by month, with bootstrap confidence intervals.
4. **Checks:** compare before and after Google's dates; compare phone (rolled out 2021) with desktop (2022); placebo lines at 0.70 and 0.80; a balanced panel of websites present in every month.

## Pre-registration

All analysis choices (bin width, curve, excluded window, primary estimate, placebos) are written in [`docs/decisions.md`](docs/decisions.md) and pushed **before** any histogram of `fast_lcp` near 0.75 is viewed. The git history shows the order.

## Repository

| Path | Contents |
|---|---|
| `docs/data_checks.md` | Facts verified about the data, with evidence and dates |
| `docs/decisions.md` | Pre-registration (in progress) |
| `sql/` | Every query, numbered and re-runnable (planned) |
| `data/derived/` | Small CSV outputs of the queries; no raw data (planned) |
| `src/bunching/` | Estimator and tests (planned) |

## Data

This project uses the [Chrome UX Report (CrUX)](https://developer.chrome.com/docs/crux) by Google, via the public BigQuery dataset `chrome-ux-report`, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Main table: `chrome-ux-report.materialized.device_summary`.

## Licence

Code: MIT. Data: CC BY 4.0 (Chrome UX Report).
