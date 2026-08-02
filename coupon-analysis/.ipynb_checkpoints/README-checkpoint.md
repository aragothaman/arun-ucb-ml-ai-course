# Will the Customer Accept the Coupon?

Exploratory data analysis of the [UCI "In-Vehicle Coupon Recommendation"](https://archive.ics.uci.edu/dataset/603/in+vehicle+coupon+recommendation) dataset, collected via an Amazon Mechanical Turk survey of driving scenarios. Each row describes a driving context (destination, weather, time, passenger, etc.) and a coupon offered mid-trip; the target `Y` indicates whether the driver said they'd accept it.

## Data

- `data/coupons.csv` — 12,684 survey responses, 26 columns
- Coupon types: `Bar`, `Coffee House`, `Carry out & Take away`, `Restaurant(<20)`, `Restaurant(20-50)`
- Dropped `car` (almost entirely missing) and `toCoupon_GEQ5min` (constant, no signal) during cleaning

## Approach

For each coupon type, the analysis compares the acceptance rate (`Y`) of a targeted cohort — defined by rider habits (e.g. bar/coffee visit frequency), demographics, or context (passenger, destination, time, expiration) — against the baseline or the complementary group.

## Findings: Bar coupons

Baseline acceptance rate for bar coupons: **41.0%** (n = 2,017)

| Cohort | Acceptance | Comparison |
|---|---|---|
| Visits a bar >3x/month | 76.9% | vs. 37.1% for ≤3x/month |
| Bar >1x/month **and** age > 25 | 69.5% | vs. 33.4% otherwise |
| Bar >1x/month, passengers not a kid, occupation not farming/fishing/forestry | 71.8% | vs. 37.7% otherwise |
| (Bar >1x/month, passengers not a kid, not widowed) **or** (bar >1x/month, age < 30) **or** (cheap restaurant >4x/month, income < 50K) | 57.2% | vs. 33.1% otherwise |

**Hypothesis:** existing bar-going frequency is the single biggest driver of bar-coupon acceptance — going from ≤3x/month to >3x/month roughly doubles the acceptance rate. Every cohort above shows a large lift over baseline, and the effect compounds with contextual factors like age, occupation, and who's in the car.

## Findings: Coffee House coupons (independent investigation)

Baseline acceptance rate for coffee coupons: **49.9%** (n = 3,996 — the largest single coupon category, ~31.5% of all rows)

| CoffeeHouse visits/month | Acceptance | N |
|---|---|---|
| never | 18.9% | 927 |
| less1 | 48.2% | 1,075 |
| 1~3 | 64.8% | 1,042 |
| 4~8 | 68.6% | 538 |
| gt8 | 65.8% | 342 |

**Strongest driver by far: existing coffee-shop habit** — a ~50-point swing from "never" to "4~8/month," dwarfing every other variable.

Other meaningful effects:
- **Expiration**: 1-day window (58.4%) vs. 2-hour window (43.2%) — a coffee run isn't usually spontaneous; people need more lead time than for a bar/restaurant coupon.
- **Destination**: "No Urgent Place" (58.1%) vs. "Home" (36.2%) vs. "Work" (44.6%) — not being in a rush matters a lot.
- **Time of day**: peaks at 10AM (64.1%), falls to 41.3% by 6PM — a morning-coffee-run pattern.
- **Passenger**: with Friend(s) (59.7%) or Partner (57.0%) vs. Alone (43.8%) — more likely to detour for coffee when not solo.
- **Weaker/noisy**: income, marital status, has_children, weather, and direction_same show only mild (~5–10 point) spread and don't look like reliable drivers.

Stacking the three strongest signals (visits ≥1~3/month, 1-day expiration, "No Urgent Place" destination) yields an 80.3% acceptance cohort (n=482), versus 4.6% for the inverse profile (never visits, 2-hour expiration, going home) — roughly a 17x spread.

## Overall conclusion

Across both coupon types, **prior behavioral frequency** (how often the rider already visits that kind of venue) is the dominant predictor of coupon acceptance, with contextual factors — time pressure (expiration, destination urgency), time of day, and who's riding along — providing meaningful secondary lift. Coupons are far more effective when targeted at riders who already have the relevant habit and are in a low-urgency context, rather than sent indiscriminately.

## Running the analysis

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter lab prompt.ipynb
```

Please refer to prompt.ipynb for the actual code behind the analysis.