---
name: usage-commitments-and-utilization
description: Reading commitments and utilization the way the Usage AI dashboard does. Use for: what commitments do we have, how well are they used, what expires soon.
---

Resolve tool names through the connected Usage AI server; a host may prefix their names. Use only the tools the server makes available to you. Follow the usage-analyst rules for every figure. Installing this skill grants no access.

# Reading commitments and utilization

Use for: what commitments do we have, how well are they used, what expires soon.

## How to read the fields

- **Inventory** (`commitment_list`): one row per active commitment. `derived.rows[]` gives each row's `whole_hourly_rate` (the whole commitment per hour), `discount_percentage` off the on-demand rate and `expires` ("12d", "Today", "Expired"), as the Active Commitments page shows them.
- **One commitment** (`commitment_details`): the detail panel, with the same `derived.rows`.
- **AWS utilization** (`commitment_list → utilizationPercent`): one commitment's last 31 days. For the whole estate use `coverage_utilization` (`average_utilization_percentage`, latest closed cycle) or `commitment_portfolio`.
- **Google Cloud utilization** (`commitment_utilization`): the 30 days ending yesterday; `portfolio.utilization_percentage` is weighted by fee.
- **Expiring** (`commitment_expiry`): `total_count`, `totals.monthly_value` and `derived.annual_value` (annual value up for renewal). `totals.excluded_from_value_count` commitments are counted but have no dollar value.

## Adding and averaging

- Never average row utilization; quote the weighted portfolio or cycle figure.
- Never add amounts of different units (dollars, vCPU, GB, slots), and never value a commitment sized in resource units.
- When `derived.value_covers_every_commitment` is false, say the value leaves some commitments out.
- One page of inventory is not the whole estate: follow `next_cursor` (at most three pages) or say the list is partial.
- Measured savings over a rolling window are never added to billing-month savings.

## Wording

- Say "utilization over the last 30 days" with the window; say "unknown" for a null figure, never 0%.
- Say "annual value up for renewal", not "savings at risk", unless quoting the Overview card.

## Example (invented figures)

"Four commitments expire in the next 90 days, worth $1,200.00 a month ($14,400.00 a year up for renewal); one more is sized in vCPUs and has no dollar value."
