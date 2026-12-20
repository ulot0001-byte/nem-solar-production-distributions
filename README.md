# NEM solar production capability distributions

Daily production distributions for 101 utility-scale solar plants across the
Australian National Electricity Market (NEM), 2016-present, cleaned of economic
and network curtailment — measuring what plants *could* have produced given the
weather, not what the market happened to let them produce.

**[METHODOLOGY.md](METHODOLOGY.md) describes the full construction pipeline.**

## Contents

```
METHODOLOGY.md                     the pipeline, step by step
histograms/                        per-plant daily production histograms (101 plants):
                                   observed vs weather+failures vs capability series,
                                   seasonal cycle, year-by-year means
figures/
  distfits-states-fleet-daily.png  fitted distributions for state aggregates and the
                                   NEM fleet aggregate (daily resolution)
  plants/{DUID}-distfit-daily.png  per-plant fitted distributions by calendar month
distributions/
  dist_fits_daily.csv              machine-readable table of all fitted distributions:
                                   every entity x calendar month x family
                                   (beta/weibull/gamma/lognorm/normal) with parameters,
                                   AIC, Kolmogorov-Smirnov p-value, sample size
  dist_fits_daily_best.csv         the best-AIC family per entity x month
```

## The three production series

Per plant, 10-minute resolution, full history:

| series | meaning | use |
|---|---|---|
| observed | raw metered output | ground truth baseline |
| weather+failures | economics removed: output restored in curtailment intervals; plant failures and bad weather kept | storage interaction analysis — failures compound weather extremes |
| capability | pure weather resource: failures and curtailment both absent, outages reconstructed from satellite | the meteorological distribution |

The histograms in this repository display all three; the fitted distributions
are fitted on the **capability** series.

## Reading the distribution tables

Each row of `dist_fits_daily.csv` is one fitted distribution:

| column | meaning |
|---|---|
| scope | plant / state / fleet |
| entity | plant DUID, region (NSW1, QLD1, SA1, VIC1), or NEM |
| month | calendar month 1-12 (0 = pooled all-year reference) |
| dist | family: beta, weibull, gamma, lognorm, normal |
| params | JSON parameters: beta{a,b,scale}, weibull/gamma/lognorm{shape,scale}, normal{mu,sd}; support is [0, scale] for beta with loc=0 |
| aic | Akaike information criterion (lower = better; comparable within entity-month only) |
| ks_p | Kolmogorov-Smirnov test p-value; small values mean the family cannot represent the data shape |
| n | sample days behind the fit |

The quantity fitted is **daily capacity factor**: daily energy production
divided by (plant capacity x 24h), dimensionless, physically bounded near 0.5-0.55
for solar (nights are always zero). State and fleet aggregates are
capacity-weighted across constituent plants.

## Caveats worth knowing before using the parameters

- Plant-level summer months are structurally mixture-shaped (distinct clear-day
  and cloudy-day populations). Single-family fits — including the beta winners —
  misrepresent that shape; check ks_p and the figures before using plant-level
  parameters in tail-sensitive applications.
- Aggregate (state/fleet) distributions are much better behaved (unimodal,
  well-fit) because geographic diversity smooths the day-type mixture.
- Five plants with unresolved witness-vs-satellite disagreement are excluded
  (YARANSF1, WAGGNSF1, GNNDHSF1, WYASF1, WSTWYSF1).

Data sources: AEMO MMSDM market data, commercial satellite irradiance
reanalysis, nemstats.com.au equipment registry. Built with the
energy-battery-research pipeline.
