# Methodology: weather-driven solar production distributions for the Australian NEM

This document describes the construction of per-plant, per-state, and fleet-wide
distributions of solar production capability across the Australian National
Electricity Market (NEM). The method reconstructs what every utility-scale solar
plant could have produced in every 10-minute interval since 2016 (or its
commissioning date), separated from the two confounding influences that obscure
the weather signal in raw production data: **economic curtailment** (the plant
choosing or being instructed not to generate because of prices or network
constraints) and **plant failures/outages**.

## Data inputs

| input | source | role |
|---|---|---|
| Dispatch data, 5-minute: SCADA output, dispatch target (clearedmw), availability, unconstrained intermittent generation forecast (uigf) | AEMO MMSDM | plant behavior and market witnesses |
| Regional reference price, 5-minute | AEMO MMSDM | economic context |
| Bid bands (prices and volumes) | AEMO MMSDM | economic attribution analysis |
| Satellite-derived irradiance (GHI, direct normal, diffuse), 10-minute, ~5 km pixels | commercial satellite reanalysis | independent weather measurement |
| Equipment registry (mounting type per plant: single-axis tracking / fixed tilt) | nemstats.com.au harvest | geometry classification |

Coverage: 101 utility solar plants (~everything in the NEM with adequate
satellite and dispatch history), 32.2 million 10-minute intervals, 2016-01 to
present per plant commissioning date.

## Step 1 — Base output series

Dispatch SCADA (`initialmw`) is instantaneous output measured at the *start* of
each 5-minute interval. The output over interval T is therefore the reading at
T+5min; the production series is end-aligned by a one-interval shift. All market
timestamps are NEM market time (UTC+10 year-round, no daylight saving).

## Step 2 — Per-plant capability model (plane-of-array physics)

For each plant, the plane-of-array (POA) irradiance on the actual panel surface
is computed from satellite irradiance and sun position, using the mounting
geometry appropriate to the plant's registry class:

- **single-axis trackers**: horizontal north-south axis, rotation with
  backtracking (standard pvlib model)
- **fixed-tilt plants**: fixed north-facing plane; tilt angle selected per plant
  from {15, 20, 25, 30} degrees by minimizing seasonal disagreement in the
  plant's own production envelope (correct geometry makes summer and winter
  capability curves coincide)

The plant's empirical capability curve — maximum sustained output as a function
of POA irradiance — is then fit per plant as the 98th percentile of observed
output per POA bin, separately per season (summer/shoulder/winter), using only
clean intervals (positive prices, no curtailment instruction, no outage). Key
per-plant parameters extracted: plateau (saturation output), knee POA
(irradiance at which saturation begins), seasonal envelopes.

Because the curve is both fit on and applied with the same satellite irradiance
input, systematic satellite or geometry errors partially cancel. The curve is
the plant-specific transfer function from weather to maximum possible output.

## Step 3 — Curtailment detection and removal

Solar plants in the NEM are frequently dispatched below what they could
physically produce — economically (negative or low prices, with withdrawal
declared through the bid band structure) or by network constraint. Raw
production data is therefore a biased measure of the weather resource, with the
bias growing over time as negative midday prices have become frequent.

The detection uses two independent witnesses of production possibility:

- **availability** (and post-2023 its published refinement, uigf): the market
  operator's running estimate of what the plant could generate, which is
  weather-following in every era of the dataset back to 2016
- **the satellite capability model** of Step 2, fully independent of market data

An interval is classified as *curtailment* when three conditions hold together:

1. the dispatch target is materially below the witness level
   (`clearedmw < witness − 2 MW`) — an instruction to reduce exists;
2. output is materially below the witness level — production was in fact
   suppressed;
3. output tracks the dispatch target within the plant's compliance band — the
   suppression is a *followed instruction*, not a failure.

The compliance bands are calibrated per plant from the distribution of
output-minus-target deviations: negative-side-only (underdelivery), proportional
to dispatch level, with separate widths for steady-state and ramping intervals.
This separation is what keeps genuine plant failures in the data: a failure is
output falling below even the instructed level, which is geometrically distinct
from compliant curtailment.

Where curtailment is detected, the potential production is recovered by
substitution: `series = max(output, witness)`. The max-guard reflects a measured
asymmetry of the witnesses: they occasionally underestimate real-time
capability, so they are used as evidence of possibility but never as a ceiling.

This step generates the first of the two production series per plant:

- **weather+failures series**: output as observed, except curtailment intervals
  where potential is recovered. Economic and network curtailment are removed;
  plant failures, outages and genuine bad weather remain. This is the series
  relevant for storage interaction analysis, because failures can compound with
  weather extremes.

## Step 4 — Outage detection and the capability series

During plant outages the market witnesses collapse together with output (the
operator forecast tracks the plant state), so witness logic alone cannot
distinguish an outage from curtailment. Independent arbitration comes from the
satellite: a day is flagged outage-suspect when output energy and witness energy
are both near zero while satellite irradiance confirms a bright day
(clearsky ratio > 0.55).

The second series per plant:

- **capability series**: the best estimate of what the plant could have produced
  given the weather alone — witness level in normal operation (max-guarded by
  observed output), reconstructed from the satellite capability model on
  outage-suspect days. Failures and curtailment are both absent; this is the
  pure meteorological resource distribution.

A per-plant sanity check cross-validates the two independent capability
estimates (market witnesses vs satellite model) across the full history;
plants with systematic disagreement are quarantined pending review.

## Step 5 — Aggregation and distribution fitting

Daily production is expressed as **capacity factor** — daily energy divided by
plant nameplate × 24h — a dimensionless quantity bounded near 0.55 for solar
(night hours are always zero). For state and fleet aggregates, the normalization
is aggregate energy over aggregate capacity per day, which is essential for
stationarity: raw aggregate energy would reflect fleet buildout history rather
than weather.

Parametric distributions are fit per entity and per calendar month
(seasonality-controlled), comparing beta, Weibull, gamma, lognormal and normal
families by AIC. The beta family dominates across the hierarchy as expected for
bounded data. Fit quality diagnostics:

- fleet-aggregate daily distributions: excellent fits (92% of fits pass the
  Kolmogorov-Smirnov test at p>0.05)
- state aggregates: 85%
- individual plants: 55% — plant-level summer months are structurally
  mixture-shaped (a clear-day population distinct from a cloudy-day population),
  which no single two-parameter family represents fully; the fitted parameters
  should be read with this in mind for tail-sensitive applications

## Validation highlights

- End-alignment verified exactly against independent SCADA archives
- Geometry classification validated behaviorally: 92/92 registry-trackers
  behaviorally prefer tracker geometry; fixed-tilt plants converge to physically
  sensible tilts (~25°)
- Curtailment-recovered energy levels sit at 93-97% of the independent satellite
  capability estimate (median), with 43% of recovered intervals occurring at
  negative prices
- Outage detection validated against a manually catalogued event list
- The market availability witness was verified weather-following back to 2016,
  enabling full-depth cleaning even though the published uigf series only begins
  in August 2023

## Known limitations

- 10-minute satellite pixels cannot time-resolve sub-interval cloud passage;
  interval-level noise integrates out at the daily aggregation used here
- Plant-level distribution fits are mixture-shaped in summer (see Step 5);
  consider mixture models for tail-sensitive plant-level use
- Partial outages (output reduced but nonzero with the witness following it
  down) pass through the capability series uncorrected; only full bright-day
  outages are reconstructed
- Five plants are quarantined from the published set pending review of
  witness-vs-satellite disagreement
- Aggregate distributions are capacity-weighted: large plants dominate the
  fleet weather signal, which is the economically correct weighting but not the
  only possible one
