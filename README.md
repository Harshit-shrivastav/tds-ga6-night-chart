# TDS GA6 Q2 - night chart revenue report

Question `q-night-chart-server` ("The chart without a CSV") on https://exam.sanand.workers.dev/tds-2026-09-ga6

- Assignment ID: `02aee6f1babd810c73814631`
- Chart window: opened 18 Dec 2026 01:42 IST, deadline 18/12/2026 04:43:00 IST
- `report.json` holds the exact whole-dollar revenue for the 12 dates of the chart (week 1 = D01-D06, week 2 = D07-D12).

Each value was read from the chart page's own data payload (the `points` array in the inline script), where every point carries a rendered image of its exact figure. The figures were read from those images and then checked against the point's `bucket`, which is roughly `round(value / 5000)`; all twelve agreed.

| Date | Revenue (USD) |
|---|---|
| D01 | 80135 |
| D02 | 22743 |
| D03 | 97115 |
| D04 | 61457 |
| D05 | 96924 |
| D06 | 80036 |
| D07 | 66158 |
| D08 | 66871 |
| D09 | 74977 |
| D10 | 22922 |
| D11 | 68965 |
| D12 | 13514 |

Reproduce with the steps in `extract.txt`.
