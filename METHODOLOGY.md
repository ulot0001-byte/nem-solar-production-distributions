# Methodology: weather-driven solar production distributions for the Australian NEM

This document describes how I built the distributions of solar production
capability for the NEM. For every utility-scale solar plant I reconstruct what
it could have produced in every 10-minute interval since 2016 or its
commissioning date. Raw production data mixes two things that are not weather:
economic curtailment (the plant is instructed, or chooses, not to generate
because of prices or network constraints) and plant failures or outages. The
method separates both.

## Data inputs

| input | source | role |
|---|---|---|
| Dispatch data, 5-minute: SCADA output, dispatch target (clearedmw), availability, unconstrained intermittent generation forecast (uigf) | AEMO MMSDM | plant behavior and the operator's capability estimates |
| Regional reference price, 5-minute | AEMO MMSDM | economic context |
| Bid bands (prices and volumes) | AEMO MMSDM | economic attribution analysis |
| Satellite-derived irradiance (GHI, direct normal, diffuse), 10-minute, ~5 km pixels | commercial satellite reanalysis | independent weather measurement |
| Equipment registry (mounting type per plant: single-axis tracking / fixed tilt) | nemstats.com.au harvest | geometry classification |

## Step 1: Base output series

Dispatch SCADA (`initialmw`) is instantaneous output measured at the start of
each 5-minute interval. So the output over interval T is the reading at
T+5min. I shift the series by one interval to fix this. All timestamps are NEM
market time.

## Step 2: Per-plant capability model (plane-of-array physics)

For each plant I compute the plane-of-array (POA) irradiance on the panel
surface from satellite irradiance and sun position. The geometry follows the
plant's registry class:

- single-axis trackers: horizontal north-south axis, rotation with
  backtracking (standard pvlib model)
- fixed-tilt plants: fixed north-facing plane. I select the tilt per plant
  from {15, 20, 25, 30} degrees by minimizing seasonal disagreement in the
  plant's own production envelope. Correct geometry makes summer and winter
  capability curves coincide.

Then I fit the plant's capability curve: maximum sustained output as a
function of POA irradiance. I take the 98th percentile of observed output per
POA bin, separately per season (summer, shoulder, winter), and only on clean
intervals (positive prices, no curtailment instruction, no outage).

The curve is fit on satellite irradiance and applied with the same satellite
irradiance, so systematic errors partially cancel. This curve is the transfer
function from weather to maximum possible output for each plant.

## Step 3: Curtailment detection and removal

I use two independent sources of production possibility:

- the operator's capability estimate (the `availability` field, and after
  August 2023 its published refinement `uigf`). This is a real-time number the
  market operator keeps for every plant. It estimates what the plant could
  generate right now given the weather. It is weather-following in every era
  back to 2016.
- the satellite capability model from Step 2. It is fully independent of
  market data.

I call an interval curtailment when two conditions hold together:

1. the dispatch target is materially below the operator's capability estimate
   (`clearedmw < estimate − 2 MW`). An instruction to reduce exists.
2. output is materially below the operator's capability estimate. Production
   was in fact suppressed.

A third check then separates the two possible reasons for a suppressed
interval:

- output tracks the dispatch target (within the plant's compliance band). The
  plant followed the instruction. This is curtailment, and I recover the
  suppressed potential.
- output falls below even the instructed level. The plant could not follow.
  This is a failure candidate, and I keep the interval as observed.

The compliance bands are calibrated per plant from the distribution of
output-minus-target deviations. They are negative-side-only (underdelivery),
proportional to dispatch level, with separate widths for steady-state and
ramping intervals.

Where curtailment is detected I recover the potential production by
substitution: `series = max(output, operator estimate)`. The max-guard
reflects that the operator's estimate sometimes underestimates real-time
capability, so I use it as evidence of possibility.

This step produces the first of the two production series per plant:

- weather+failures series: output as observed, except curtailment intervals
  where potential is recovered. Economic and network curtailment are removed.
  Plant failures, outages and bad weather remain.

## Step 4: Outage detection and the capability series

During plant outages the operator's capability estimate collapses together
with output (the estimate tracks the plant state). So the operator estimate
alone cannot distinguish an outage from curtailment. The satellite arbitrates:
I flag a day as outage-suspect when output energy and operator-estimate energy
are both near zero while satellite irradiance confirms a bright day (clearsky
ratio > 0.55).

The second series per plant:

- capability series: the best estimate of what the plant could have produced
  given the weather alone. In normal operation it is the operator's capability
  estimate (max-guarded by observed output). On outage-suspect days I
  reconstruct it from the satellite capability model. Failures and curtailment
  are both absent. This is the pure meteorological resource distribution.

## Step 5: Aggregation and distribution fitting

Daily production is expressed as capacity factor:
`CF = daily energy / (nameplate × 24h)`. This is a dimensionless number
bounded near 0.55 for solar (nights are always zero). For state and
country-wide pooling I apply the same ratio at aggregate level each day:
`CF = Σ(energy of plants reporting that day) / (Σ(their nameplate capacities) × 24h)`.
The reporting set grows over time as plants commission, so a fixed total
capacity would corrupt the normalization.

I fit parametric distributions per entity and per calendar month (this
controls seasonality). I compare beta, Weibull, gamma, lognormal and normal
families by AIC. The beta family dominates:

- fleet-aggregate daily distributions: excellent fits (92% of fits pass the
  Kolmogorov-Smirnov test at p > 0.05)
- state aggregates: 85%
- individual plants: 55%. Plant-level summer months are mixture-shaped (a
  clear-day population and a cloudy-day population). No single two-parameter
  family represents them fully.

Pooled all-month fits per site (seasonality ignored) are in the tables as a
reference (`month=0`) but I do not recommend them: merging winter and summer
populations into one sample blends seasonal distributions into a single
population.

## Known limitations

- 10-minute satellite pixels cannot time-resolve sub-interval cloud passage
- plant-level distribution fits are mixture-shaped in summer
- partial outages (output reduced but nonzero, with the operator's capability
  estimate following it down) pass through the capability series uncorrected.
  Only full bright-day outages are reconstructed
