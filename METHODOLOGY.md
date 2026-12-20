# Methodology: weather-driven solar production distributions for the Australian NEM

This document describes the construction of per-plant, per-state, and fleet-wide
distributions of solar production capability across the NEM. The method reconstructs what every utility-scale solar
plant could have produced in every 10-minute interval since 2016 or its
commissioning date, separated from the two influences: **economic curtailment** (the plant
choosing or being instructed not to generate because of prices or network
constraints) and **plant failures/outages**.

## Data inputs

| input | source | role |
|---|---|---|
| Dispatch data, 5-minute: SCADA output, dispatch target (clearedmw), availability, unconstrained intermittent generation forecast (uigf) | AEMO MMSDM | plant behavior and the operator's capability estimates |
| Regional reference price, 5-minute | AEMO MMSDM | economic context |
| Bid bands (prices and volumes) | AEMO MMSDM | economic attribution analysis |
| Satellite-derived irradiance (GHI, direct normal, diffuse), 10-minute, ~5 km pixels | commercial satellite reanalysis | independent weather measurement |
| Equipment registry (mounting type per plant: single-axis tracking / fixed tilt) | nemstats.com.au harvest | geometry classification |



## Step 1 — Base output series

Dispatch SCADA (`initialmw`) is instantaneous output measured at the *start* of
each 5-minute interval. The output over interval T is therefore the reading at
T+5min; the production series is end-aligned by a one-interval shift. All market
timestamps are NEM market time.

## Step 2 — Per-plant capability model (plane-of-array physics)

For each plant, the plane-of-array (POA) irradiance on the actual panel surface
is computed from satellite irradiance and sun position, using geometry appropriate to the plant's registry class:

- **single-axis trackers**: horizontal north-south axis, rotation with
  backtracking (standard pvlib model)
- **fixed-tilt plants**: fixed north-facing plane; tilt angle selected per plant
  from {15, 20, 25, 30} degrees by minimizing seasonal disagreement in the
  plant's own production envelope (correct geometry makes summer and winter
  capability curves coincide)

The plant's empirical capability curve - maximum sustained output as a function
of POA irradiance — is then fit per plant as the 98th percentile of observed
output per POA bin, separately per season (summer/shoulder/winter), using only
clean intervals (positive prices, no curtailment instruction, no outage). 

Because the curve is both fit on and applied with the same satellite irradiance
input, systematic satellite or geometry errors partially cancel. The curve is
the plant-specific transfer function from weather to maximum possible output.

## Step 3 — Curtailment detection and removal



The detection uses two independent sources of production possibility:

- **the operator's capability estimate** (the `availability` field, and after
  August 2023 its published refinement `uigf`): a real-time number the market
  operator maintains for every plant, estimating what it could generate right
  now given the weather. It is weather-following in every era of the dataset
  back to 2016.
- **the satellite capability model** of Step 2, fully independent of market data

An interval is classified as *curtailment* when two conditions hold together:

1. the dispatch target is materially below the operator's capability estimate
   (`clearedmw < estimate − 2 MW`) — an instruction to reduce exists;
2. output is materially below the operator's capability estimate — production
   was in fact suppressed.

A third check then separates the two possible reasons for a suppressed interval:

- **output tracks the dispatch target** (within the plant's compliance band) —
  the plant followed the instruction: this is curtailment, and the suppressed
  potential is recovered;
- **output falls below even the instructed level** — the plant could not follow:
  this is a failure candidate, and the interval is kept as observed.

The compliance bands are calibrated per plant from the distribution of
output-minus-target deviations: negative-side-only (underdelivery), proportional
to dispatch level, with separate widths for steady-state and ramping intervals.

Where curtailment is detected, the potential production is recovered by
substitution: `series = max(output, operator estimate)`. The max-guard reflects
that the operator's estimate occasionally underestimates
real-time capability, so it is used as evidence of possibility.

This step generates the first of the two production series per plant:

- **weather+failures series**: output as observed, except curtailment intervals
  where potential is recovered. Economic and network curtailment are removed;
  plant failures, outages and genuine bad weather remain.

## Step 4 — Outage detection and the capability series

During plant outages the operator's capability estimate collapses together with
output (the estimate tracks the plant state), so the operator estimate alone
cannot distinguish an outage from curtailment. Independent observation comes
from the satellite: a day is flagged outage-suspect when output energy and
operator-estimate energy are both near zero while satellite irradiance confirms
a bright day (clearsky ratio > 0.55).

The second series per plant:

- **capability series**: the best estimate of what the plant could have produced
  given the weather alone — the operator's capability estimate in normal
  operation (max-guarded by observed output), reconstructed from the satellite
  capability model on outage-suspect days. Failures and curtailment are both
  absent; this is the pure meteorological resource distribution.

## Step 5 — Aggregation and distribution fitting

Daily production is expressed as **capacity factor**: `CF = daily energy / (nameplate × 24h)`
— a dimensionless quantity bounded near 0.55 for solar
(night hours are always zero). For state and country-wide pooling, the same
ratio is applied at aggregate level each day:
`CF = Σ(energy of plants reporting that day) / (Σ(their nameplate capacities) × 24h)`
(the reporting set grows over time as plants commission, so a fixed total
capacity would corrupt the normalization).

Parametric distributions are fit per entity and per calendar month
(seasonality-controlled), comparing beta, Weibull, gamma, lognormal and normal
families by AIC. The beta family dominates:

- fleet-aggregate daily distributions: excellent fits (92% of fits pass the
  Kolmogorov-Smirnov test at p>0.05)
- state aggregates: 85%
- individual plants: 55% — plant-level summer months are structurally
  mixture-shaped (a clear-day population distinct from a cloudy-day population),
  which no single two-parameter family represents fully;

Pooled all-month fits per site (seasonality ignored) are provided as a
reference (`month=0` in the tables) but are not recommended for use: merging
winter and summer populations into one sample blends seasonal distributions into a single population.

## Known limitations

- 10-minute satellite pixels cannot time-resolve sub-interval cloud passage
- Plant-level distribution fits are mixture-shaped in summer 
- Partial outages (output reduced but nonzero with the operator's capability
  estimate following it down) pass through the capability series uncorrected;
  only full bright-day outages are reconstructed

