# NEM solar production capability distributions

**Start here: [METHODOLOGY.md](METHODOLOGY.md)** 

## What is in this repository

```
METHODOLOGY.md
histograms/
figures/
distributions/
```

## histograms/ — production histograms

**Per plant** (`histograms/{DUID}.png`, 101 PNGs): that plant's daily production
as histograms of three series — observed output, weather+failures, and
capability — with the seasonal cycle and year-by-year means.

**Pooled** (`histograms/pooled/`, 5 PNGs): the same three-panel layout with
plants pooled per state (`NSW1.png`, `QLD1.png`, `SA1.png`, `VIC1.png`) and
country-wide (`NEM.png`). Daily aggregate energy per series, normalized by the
aggregate capacity of the plants reporting that day.

## figures/ — fitted distributions (daily aggregation)

| file | content |
|---|---|
| `distfits-states-fleet-daily.png` | state aggregates (NSW1, QLD1, SA1, VIC1) and the NEM fleet, pooled across calendar months |
| `{NEM,NSW1,QLD1,SA1,VIC1}-distfit-monthly-grid.png` | the same five aggregates, one panel per calendar month |
| `plants/{DUID}-distfit-daily.png` | per-plant fits, one panel per calendar month (101 plants) |
| `plants-pooled/{DUID}-pooled.png` | per-plant fits with all calendar months pooled (seasonality ignored) |

## distributions/ — fitted parameters (machine-readable)

| file | content |
|---|---|
| `dist_fits_daily.csv` | every fitted distribution: entity × calendar month × family (beta/weibull/gamma/lognorm/normal), with parameters, AIC, KS p-value, sample size; `month=0` rows are all months pooled (seasonality ignored) |
| `dist_fits_daily_best.csv` | the best-AIC family per entity × month |

The quantity fitted is the daily capacity factor of the capability series.
Parameter formats are described in the CSV column `params` (JSON per row).
