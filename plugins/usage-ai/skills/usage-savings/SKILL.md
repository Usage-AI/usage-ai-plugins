---
name: usage-savings
description: Reading Usage AI savings the way the Usage AI dashboard does. Use for: how much did we save, last cycle, lifetime, trend, month over month.
---

Resolve tool names through the connected Usage AI server; a host may prefix their names. Use only the tools the server makes available to you. Follow the usage-analyst rules for every figure. Installing this skill grants no access.

# Reading Usage AI savings

Use for: how much did we save, last cycle, lifetime, trend, month over month.

## How to read the fields

- **Gross savings** (`gross_savings`): what the commitments Usage AI manages saved against on-demand prices in a billing month, before the Usage AI fee. It can be negative when commitments cost more than they saved.
- **Net savings** (`net_savings`, `customer_net_savings`): what the customer kept after the service fee, credits applied and any commitment loss adjustment. Quote it as returned.
- **Last cycle** (`savings_summary → last_cycle`): the latest published billing month. The Overview "Last cycle savings" tile is `last_cycle.gross_savings`; `last_cycle.savings` is a different measure no tile shows.
- **Lifetime** (`savings_summary → lifetime.lifetime_savings`): gross savings over every published cycle since `first_month_with_data`. It already contains the last cycle.
- **Trend** (`savings_trend`): the Overview chart, one series per cloud, at most seven months. For a month's own figures, `billing_history` is the reference; if the two differ, quote `billing_history` and mention the gap.
- **Provisional months** (`basis` `provisional` or `existing`): not final. Say so next to every figure from them.

## Adding and averaging

- Quote `billing_history → derived.range` for a total over several months: it adds only months with data and names `months_missing`. With a missing month there is no complete total.
- Quote `billing_history → derived.month_over_month` for a change between months, or `savings_summary → last_cycle.*_month_over_month_change_percentage` for the latest cycle. Never compute a percentage yourself.
- Never add gross to net, lifetime to last cycle, trend values to their own series, or recommendation estimates to savings.
- A multi-cloud lifetime figure counts a cloud with a negative lifetime total as zero, so it can be higher than the sum of the clouds' own lifetime figures. Quote it; do not re-add the clouds.

## Wording

- Say "gross savings" or "net savings", never just "savings" when both exist. Say "saved against on-demand prices".
- Say "provisional" for a month that is not final; never call it the invoice.
- Avoid "you will save", "guaranteed", "profit", or any reason for a change the records do not state.

## Example (invented figures)

"In October 2026 (final), across AWS and Google Cloud, gross savings were $1,000.00 and net savings $800.00. That is 25.0% more gross savings than September (`derived.month_over_month`). November is provisional and will change."
