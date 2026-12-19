---
name: usage-rightsizing
description: Reading rightsizing recommendations the way the Usage AI dashboard does. Use for: which resources are too large or idle, and what changing them could save.
---

Resolve tool names through the connected Usage AI server; a host may prefix their names. Use only the tools the server makes available to you. Follow the usage-analyst rules for every figure. Installing this skill grants no access.

# Reading rightsizing recommendations

Use for: which resources are too large or idle, and what changing them could save.

## How to read the fields

- **Header** (`rightsizing_summary`): count and estimated annual and monthly savings for the chosen view, already totalled, per tab in `services`.
- **Items** (`rightsizing_items`, or `recommendation_items` with a rightsizing category): one resource per row with `monthly_savings`, `annual_savings` and `counts_in_totals`.
- `derived.page_monthly_savings` and `derived.page_annual_savings` add only this page's active and applied rows that count in totals; they are the list total only when `derived.page_is_whole_list` is true.

## Adding and averaging

- Quote `rightsizing_summary` for totals; never rebuild them from pages.
- Rows with `counts_in_totals` false are another recommendation for a resource already counted: list them, never add them.
- A null estimate is unknown; say how many rows have none (`savings_unknown_count`, `derived.unvalued_rows`).
- Never add rightsizing estimates to commitment recommendations or to realized savings.

## Wording

- The customer makes the change in their own cloud account; Usage AI changes nothing. "Applied" means marked as applied, not confirmed.
- Say "estimated monthly saving if changed"; avoid "you are wasting".

## Example (invented figures)

"Rightsizing lists 8 recommendations estimated at $400.00 a month ($4,800.00 a year); 2 have no estimate."
