---
name: usage-coverage
description: Reading coverage the way the Usage AI dashboard does. Use for: how much of our spend is covered, where uncovered usage sits.
---

Resolve tool names through the connected Usage AI server; a host may prefix their names. Use only the tools the server makes available to you. Follow the usage-analyst rules for every figure. Installing this skill grants no access.

# Reading coverage

Use for: how much of our spend is covered, where uncovered usage sits.

## How to read the fields

- **Covered spend** (`coverage_utilization → blended.coverage_percentage`): the share of eligible AWS spend that commitments covered in the latest closed billing cycle, the Overview "Covered spend" tile. It equals `covered_spend ÷ eligible_spend`.
- **Savings Plan and reservation parts** (`savings_plans`, `reservations`): two views of the same usage.
- **Coverage trend** (`commitment_trend`): one cloud, one commitment type and service, daily or monthly points.
- **Eligible spend** (`eligible_spend_query`): where uncovered AWS usage sits, for one commitment type at a time; quote its `cost_basis`, unpriced share and pricing dates with any dollar figure.

## Adding and averaging

- Never add or average the Savings Plan and reservation percentages; the blended figure already combines them.
- Never add reservation and Savings Plan eligible spend; they overlap.
- Never average trend points into a period figure.
- Coverage for Azure is not available here; Google Cloud coverage only through `commitment_trend`.

## Wording

- Say "covered spend" for the blended figure and name the cycle. A coverage gap is not a saving; never state what covering it would save unless a recommendation tool returns that estimate.

## Example (invented figures)

"In the October 2026 cycle, 72% of eligible AWS spend was covered by commitments ($7,200.00 of $10,000.00)."
