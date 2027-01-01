# qbe Warranty Cost Index

What it costs to repair a vehicle today, compared with a year ago and with the month a 3, 4 or 5 year vehicle warranty contract was sold. Canada and the United States, monthly, from public consumer price data.

- Page and method: https://qbe.ai/index
- Open data catalogue: https://qbe.ai/data
- Publisher: qbe.ai, Montréal. Author: Sam Cherhabil, P.Eng.
- Issue 1: data from January 2016 to November 2026, published 2027-01-01.
- Earlier issue: issue 0, data to October 2026 (Canada 130.5, United States 144.5), built 2026-12-04. Every earlier month stays in the CSV.

qbe.ai is predictive financial intelligence for vehicle warranty insurers. It is an independent company, not affiliated with QBE Insurance Group.

## Latest values (issue 1, November 2026)

| Country | Index (2019 = 100) | Year over year | Since a 3 year contract was sold | Since 4 years | Since 5 years | All-items CPI, 5 years |
|---|---|---|---|---|---|---|
| Canada | 130.5 | +2.7% | +9.3% | +15.4% | +23.5% | +17.4% |
| United States | 144.2 | +3.9% | +13.1% | +17.0% | +30.6% | +20.9% |

A contract priced on repair costs at the time of sale pays its claims at today's costs. The "since" columns are that gap.

## Files

| File | What |
|---|---|
| `data/qbe_warranty_cost_index.csv` | 262 rows: 2 countries x 131 months |
| `data/qbe_warranty_cost_index.json` | the same rows, with source and licence fields |
| `CITATION.cff` | how to cite |
| `LICENSE` | Creative Commons Attribution 4.0 (CC BY 4.0) |

The same files are served at https://qbe.ai/index/qbe_warranty_cost_index.csv and https://qbe.ai/index/qbe_warranty_cost_index.json.

## Columns

| Column | Meaning |
|---|---|
| `country` | CA or US |
| `month` | YYYY-MM |
| `index` | repair cost index, 2019 average = 100 |
| `yoy_pct` | change against the same month a year earlier, % |
| `since_3y_pct`, `since_4y_pct`, `since_5y_pct` | change since the month a 3, 4 or 5 year contract was sold, % |
| `all_items_yoy_pct`, `all_items_5y_pct` | the same change for all-items CPI, % |
| `services_cpi` | repair services series, as published by the agency |
| `parts_cpi` | parts series, as published by the agency |
| `all_items_cpi` | all-items CPI, as published by the agency |

## Method

For each country and month t:

    Index(t) = 100 x [ 0.5 x Services(t) / Services(2019 average) + 0.5 x Parts(t) / Parts(2019 average) ]

- Base: 2019 average = 100.
- Weights: 50% services, 50% parts. A fixed, declared convention, so both countries are built the same way. The CSV carries both components so anyone can reweight.
- `yoy_pct` = Index(t) / Index(t-12) - 1. `since_Ny_pct` = Index(t) / Index(t-12N) - 1. Rounded to one decimal.

## Sources (monthly, not seasonally adjusted)

Canada: Statistics Canada, Consumer Price Index, table 18-10-0004-01, geography Canada, 2002 = 100. https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810000401
- Services: "Passenger vehicle maintenance and repair services", vector v41691139
- Parts: "Passenger vehicle parts, accessories and supplies", vector v41691138
- Comparison: "All-items", vector v41690973

United States: US Bureau of Labor Statistics, CPI for All Urban Consumers, US city average, 1982-84 = 100.
- Services: "Motor vehicle maintenance and repair", CUUR0000SETD, https://data.bls.gov/timeseries/CUUR0000SETD
- Parts: "Motor vehicle parts and equipment", CUUR0000SETC, https://data.bls.gov/timeseries/CUUR0000SETC
- Comparison: "All items", CUUR0000SA0, https://data.bls.gov/timeseries/CUUR0000SA0

## Known limits (state them when quoting)

- Consumer prices, not insurer claim costs. These are what households pay at shops and parts counters. They show the direction and size of repair inflation, not any insurer's own claim cost.
- Canada moves quarterly. Statistics Canada changes these two components with January, April, July and October data; the months in between repeat the last value.
- US October 2025 is missing. BLS did not publish October 2025 CPI, so October 2026 has no year-over-year value. November 2026 has one: +3.9%.
- The agencies can revise values. The index is rebuilt in full at each release.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). You may copy, quote, chart and republish these figures for any purpose if you name the source as "qbe Warranty Cost Index, qbe.ai" and link to https://qbe.ai/index.

The underlying series belong to their publishers and keep their own terms: Statistics Canada, table 18-10-0004-01 (Statistics Canada Open Licence); US Bureau of Labor Statistics CPI-U series (public domain).

## Cite this

Sam Cherhabil, P.Eng., qbe.ai, "qbe Warranty Cost Index", issue 1, November 2026 data, built from Statistics Canada table 18-10-0004-01 and US BLS CPI-U series CUUR0000SETD and CUUR0000SETC. https://qbe.ai/index

## Contact

hello@qbe.ai · https://qbe.ai
