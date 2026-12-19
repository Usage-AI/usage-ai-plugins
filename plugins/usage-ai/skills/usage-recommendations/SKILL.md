---
name: usage-recommendations
description: Reading commitment recommendations the way the Usage AI dashboard does. Use for: what should we buy, how much could we save, what is pending approval.
---

Resolve tool names through the connected Usage AI server; a host may prefix their names. Use only the tools the server makes available to you. Follow the usage-analyst rules for every figure. Installing this skill grants no access.

# Reading commitment recommendations

Use for: what should we buy, how much could we save, what is pending approval.

## How to read the fields

- **Summary** (`recommendation_list`): the Recommendation Summary page, already totalled: `totals` (all clouds), `cloud_totals` (each cloud) and one row per service and commitment type.
- **Pending savings** (`unapproved_savings`) and **approved savings** (`approved_savings`): annual estimates. Total savings = approved + pending, as returned.
- **Items** (`recommendation_items`): one category's recommendations; `annual_savings` per item and `derived.rows[].monthly_estimate` (annual ÷ 12).

## Adding and averaging

- Quote `totals` and `cloud_totals`; never re-add rows or add `cloud_totals` to `totals`.
- Never add an estimate to realized savings, billing figures or rightsizing estimates.
- Rank items by `annual_savings`; items without an estimate go last and are not valued. One page is not every recommendation.

## Wording

- Say "estimated annual savings" and "estimate"; a monthly figure is "annual estimate ÷ 12", because the dashboard shows annual figures.
- Never say that savings are realized.
- Avoid "will save", "guaranteed" and "free money".

## Deciding

Approve recommendations only with recommendation_decision_preview and recommendation_decision_confirm, when they are listed: preview first, show every item and the assistant_notice, and confirm only after the user's explicit yes in this conversation. Only whole-organization connections can decide. Approved recommendations go through Usage AI's purchase process and coverage ramps up accordingly; the assistant never buys anything or says whether anything was bought. Rejecting a Google Cloud recommendation is permanent. It is possible here only where the user's client shows Usage AI's own confirmation form, and the confirm then asks the user there; elsewhere the tools refuse it with confirmation_unavailable and the user rejects it on the Recommendations page of the Usage AI dashboard. When the recommendation decision tools are not listed, the user makes every decision on the Recommendations page of the Usage AI dashboard.

## Example (invented figures)

"Recommendations pending approval are estimated to save $12,000.00 a year (about $1,000.00 a month, annual estimate ÷ 12). This is an estimate, not savings already made."
