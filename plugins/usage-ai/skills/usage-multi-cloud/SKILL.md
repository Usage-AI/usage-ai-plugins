---
name: usage-multi-cloud
description: Reading figures for organizations on several clouds the way the Usage AI dashboard does. Use for: any question that spans AWS, Azure and Google Cloud.
---

Resolve tool names through the connected Usage AI server; a host may prefix their names. Use only the tools the server makes available to you. Follow the usage-analyst rules for every figure. Installing this skill grants no access.

# Reading figures for organizations on several clouds

Use for: any question that spans AWS, Azure and Google Cloud.

## Which tools cover which clouds

- All clouds: `billing_history`, `monthly_credits`, `savings_summary`, `savings_trend` (one series per cloud), `recommendation_list`, `commitment_expiry`, `commitment_list`.
- AWS only: `coverage_utilization`, `eligible_spend_query`, `rightsizing_summary`, `rightsizing_items`, `rightsizing_details`. Google Cloud rightsizing, where available, comes through `recommendation_items` rightsizing categories.
- Google Cloud only: `commitment_utilization`, `commitment_utilization_daily`, `gcp_spend_query`.
- Leave `clouds` out to read every cloud the organization can read; report `scope.clouds`, `scope.clouds_source` and any cloud a warning left out.

## Billing month and usage month

A billing month adds each cloud's figures published under it. A cloud's row can cover an earlier usage month: `billing_history → derived.months[].cloud_usage_months` says which. The organization total is still the sum of the clouds for that billing month, as on the Billing page. Name each cloud's usage month when it differs.

## Adding across clouds

- Organization figures are already returned: `organization_totals`, recommendation `totals`, multi-cloud lifetime savings. Quote them; never re-add the clouds.
- Per-cloud figures of one billing month add up to the organization figure (`derived.months[].checks` confirms it).
- A multi-cloud lifetime figure floors each cloud at zero, so it can exceed the sum of per-cloud lifetime figures.
- Never add figures in different currencies. A non-USD Google Cloud billing account stays in its own currency; derived totals refuse mixed currencies and say so in `reason`.
- Never combine rolling-window figures (Google Cloud utilization, commitment portfolio) with billing-month figures.

## A cloud that lost money

When one cloud's net savings are negative, explain the published lines only: that cloud's credits applied and the organization's UsageAI Invoice as billed. Never compute a fee or credit across clouds yourself, and never say a loss was or was not offset against another cloud; the returned figures are how the month was billed. Point questions about the treatment of a loss to the Billing page or the user's Usage AI contact.

## Wording

- Name the clouds behind every total. Say "Google Cloud" and "Azure" in full.
- Say "billed in October for September usage" when a cloud's usage month is earlier.

## Example (invented figures)

"October 2026 net savings were $1,400.00 across AWS ($1,200.00, October usage) and Google Cloud ($200.00, September usage). Azure had no published figures for October."
