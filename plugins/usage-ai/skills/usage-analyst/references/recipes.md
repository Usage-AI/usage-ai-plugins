# Usage AI calculation recipes

These are the only figures you may compute yourself from Usage AI tool results. Each recipe matches how the Usage AI dashboard computes the same figure. Anything else must come straight from a tool result. Tool fields are named as `tool → field`.

Use exact decimal arithmetic on the decimal strings the tools return. Round only the final figure: money to cents, percentages as each recipe says.

## Definitions the recipes rely on

The tool descriptions carry the full definition of every field. These are the ones the recipes use.

- **Gross savings**: what Usage AI managed commitments saved against on-demand prices in a billing month, before the Usage AI fee. It can be negative when a commitment cost more than it saved.
- **Fee before credits** (`gross_fees`): the Usage AI fee on those savings.
- **Credits applied** (`credits`): money Usage AI returned for that month when a commitment it recommended did not pay off, as credit or cashback. Always a separate line; never a cloud-provider credit or promotion.
- **Commitment loss adjustment** (`commitment_loss_adjustment`, when returned): commitment losses that were credited separately; it is subtracted so those credits do not read as extra savings.
- **Net savings** (`net_savings`): what the customer keeps: gross savings − fee before credits + credits applied − commitment loss adjustment. Quote it as returned; the formula is for checking only.
- **UsageAI Invoice** (`usageai_fees`): the amount due to Usage AI for the month after credits, as on the Billing page's UsageAI Invoice tile and the invoice.
- **Billing month**: the month a figure is published under. **Usage month**: the month of cloud usage it covers. They can differ by cloud; `reporting_periods → months[].components[]` gives each cloud's usage month.

## C1. One month's savings, by cloud and in total

1. Call `billing_history` with `start_month` = `end_month` = the month. Pass the clouds the user named in `clouds`; when they named none, leave `clouds` out to read every cloud the organization can read.
2. Per cloud, read `cloud_totals.<cloud>`: `gross_savings`, `gross_fees`, `credits`, `net_savings`.
3. For the total, read `organization_totals`. Do not add the clouds up yourself unless you are checking (C3).

This matches the dashboard Billing page, whose summary tiles always cover all clouds. Report the clouds in `scope.clouds` and `scope.clouds_source`. If the user narrowed them, or a warning says a cloud was left out because nothing is published for the month, say the total covers only the listed clouds.

## C2. Dashboard Billing tiles

From `billing_history → organization_totals` for one month, with `clouds` left out:

| Dashboard tile | Field |
|---|---|
| On-Demand Cost | `before_usageai` |
| Optimized Cloud Cost | `after_usageai` |
| Net Savings | `net_savings` |
| Credits Applied | `credits` |
| Fee Before Credits | `gross_fees` |
| UsageAI Invoice | `usageai_fees` |

Gross savings = `before_usageai` − `after_usageai`, which equals `gross_savings`.

## C3. Fee and credit reconciliation for one month

Build one table with a row per cloud and a total row, with columns gross savings, fee before credits, credits applied and net savings, all from `billing_history` (C1). Then run these checks and report each result:

1. **Net identity**, per cloud and for the total: `gross_savings − gross_fees + credits − commitment_loss_adjustment` (0 when not returned) should equal `net_savings`.
2. **Clouds add up**: each column summed over the clouds should equal `organization_totals`.
3. **Service rows add up** (optional): call `monthly_credits` for the same month and clouds. For each cloud, sum `gross_savings`, `gross_fees`, `credits` and `net_savings` over that cloud's rows and compare with `cloud_totals.<cloud>`.

A difference of more than $0.01 is a finding. Report both figures and the difference; never adjust either side to make them agree. Quote `organization_totals.usageai_fees` as the UsageAI Invoice (C2); do not rebuild it from fees and credits.

## C4. Fee rate of a service row

From one `monthly_credits` row:

- If `fee_rate` is present (a fraction from 0 to 1), the fee rate is `fee_rate × 100`, rounded to a whole percent.
- Otherwise, if `gross_savings` > 0, it is `|gross_fees| ÷ gross_savings × 100`, rounded to a whole percent.
- Otherwise the fee rate is not available.

## C5. Service table total for one cloud

The dashboard's "Savings by commitment type" table total row is the sum of `gross_savings`, `gross_fees`, `credits` and `net_savings` over the `monthly_credits` rows whose `cloud` matches. It has no fee rate. Never add these rows to the `billing_history` totals: they describe the same bill.

## C6. Month-over-month change

For the latest closed cycle, use `savings_summary → last_cycle`:

- `gross_savings_month_over_month_change_percentage` is the dashboard's month-over-month figure for "Last cycle savings". It compares `gross_savings` with `previous_cycle_gross_savings`.
- `customer_net_savings_month_over_month_change_percentage` does the same for net savings.

For any other pair of months, call `billing_history` with `start_month` = the earlier month and `end_month` = the later month (if the call fails with `reporting_period_unavailable`, read the later month alone: the earlier month is not published), then for the same field (gross or net) and the same clouds:

change % = (this month − previous month) ÷ |previous month| × 100, rounded to one decimal place.

If the two months are equal, the change is 0. Otherwise, if the previous month is missing, null or zero, there is no prior comparison; say so instead of giving a percentage. Never compare a gross figure with a net figure, or months read with different `clouds`.

## C7. Savings over several months

Use `billing_history` with the month range (at most 12 months per call). If the call fails with `reporting_period_unavailable`, a month in the range is not published; narrow the range to published months. Report each month's figure. A total over the range is the sum of the months that returned data, and you must name any month that is missing or failed; a range with a missing month has no complete total. Use `savings_trend` only for its breakdown by service, service type or commitment type, and never add its `series` to its `values`. It covers the dashboard chart's seven-month window; months before it are left out with a warning. If `savings_trend` and `billing_history` disagree for a month, give the `billing_history` figure, which matches the dashboard Billing page, and mention the gap. A trend month whose `days_with_data` is below `days_in_period` is incomplete.

## C8. Lifetime and last-cycle savings

- Lifetime savings is `savings_summary → lifetime.lifetime_savings`, cumulative since `first_month_with_data`.
- Last-cycle savings is `savings_summary → last_cycle.gross_savings` for `last_cycle.year_month`. `last_cycle.savings` is a different figure (savings summed per commitment) that no dashboard tile shows; do not quote it as last-cycle savings, and do not compare `last_cycle.customer_net_savings` with the dashboard's "Last cycle savings" tile, which is gross.

The dashboard Overview page shows one cloud at a time: call `savings_summary` with that single cloud to match it. A lifetime figure for several clouds counts a cloud whose own lifetime total is negative as zero, so it can differ from the sum of the per-cloud figures. Never add lifetime and last-cycle figures together.

## C9. Coverage and utilization

`coverage_utilization` covers AWS and the latest closed billing cycle only.

- Coverage: `blended.coverage_percentage` is the dashboard's "Covered spend" figure: the share of eligible AWS spend on managed services, not only compute, that commitments covered. It equals `blended.covered_spend ÷ blended.eligible_spend × 100`. `savings_plans.coverage_percentage` and `reservations.coverage_percentage` are the parts.
- Utilization: `average_utilization_percentage` is the dashboard's "Average utilization" of the commitments Usage AI purchased. It is weighted by commitment cost: `utilized_commitment_value ÷ (utilized_commitment_value + unused_commitment_value) × 100`.

The dashboard rounds both to a whole percent. Never average percentages across services, commitments or clouds; combine only through the spend or value figures above. Coverage and utilization for Azure are not available through these tools; Google Cloud commitment utilization is C16.

## C10. Commitment rate, discount and days left

From one `commitment_list` row:

- Hourly rate of the whole commitment = `riRate × instanceCount` (an absent `instanceCount` counts as 1) when `riRate` is present, otherwise `commitment`.
- Discount % = (`odRate` − unit rate) ÷ `odRate` × 100, where the unit rate is `riRate` when present, otherwise `commitment`. Only when `odRate` > 0.
- Days left = days from today to `endTime`, rounded up. Zero is "today"; below zero is "expired".
- `utilizationPercent` is the row's own 30-day figure (AWS only). To summarize utilization across commitments, use C9, not a simple average of rows.

## C11. Commitments expiring soon

1. Call `commitment_expiry` with the window (30, 60, 90 or 180 days; 90 by default). It reads every commitment kind by default; pass `kind` only to narrow it, and never add a narrower kind's figures to the default ones.
2. Count = `total_count`. Monthly value = `totals.monthly_value`. Annual value up for renewal = `totals.monthly_value × 12`, which is how the dashboard states it. This matches the Savings overview "Savings at risk" card for the same cloud and window; the Active Commitments "Expiring soon" tile counts only the commitments on that page's tab and can differ.
3. Always state `totals.excluded_from_value_count`: those commitments are counted but have no dollar value (for example, commitments sized in vCPUs or other resource units). Never value them yourself. When every commitment is excluded, `totals.monthly_value` is 0, which means no dollar value, not $0.

If `total_count` exceeds the rows returned, the totals still cover every commitment in the window and only the row list is partial. If `truncated` is true, only `total_count` is complete: the monthly value and excluded count cover part of the window, so say they are incomplete. Commitments that have already expired are not included.

## C12. Recommendation totals

`recommendation_list` returns the Recommendation Summary page already computed: `totals` for every returned cloud together (the page's All toggle), `cloud_totals` for each cloud (that cloud's toggle), and one row per service and commitment type. Quote them as returned; do not re-add rows or add `cloud_totals` to `totals`. Each row and total already follows the page's rules:

- Pending savings (`unapproved_savings`) = max(0, `equivalent_on_demand_spend` − `commitment_cost` − `approved_savings`).
- Total savings = `approved_savings` + pending savings.
- Commitment per hour in the totals = `commitment_cost` ÷ 8,760.

Rows of products the organization has switched off are not returned, as the page hides them. All amounts are annual estimates. A monthly figure is the annual figure ÷ 12; label it "annual estimate ÷ 12", since the dashboard shows annual figures only. Recommendation estimates are never realized savings.

## C13. Ranking individual recommendations

From `recommendation_items` for one category: rank rows by `annual_savings`, largest first. Rows with a null `annual_savings` go last and are not valued. Read at most three pages; if `next_cursor` is still present after that, say the list is incomplete. An empty page does not mean there are no recommendations.

## C14. Rightsizing totals

From `recommendation_items` for one rightsizing category (for example `aws/ec2/rightsizing`), read with `statuses` left out so it returns active and applied rows:

- Annual total = sum of `annual_savings` over the rows whose `counts_in_totals` is true; this matches the annual savings total at the top of the dashboard's Rightsizing tab for the organization's current accounts or projects. The dashboard total can be higher, because it also counts recommendations of accounts or projects no longer connected. Monthly total = the same sum of `monthly_savings`.
- Rows with `counts_in_totals` false are another recommendation for a resource already counted; list them, never add them.
- Rows with a null `monthly_savings` are not valued; say how many there are.
- Rank by `monthly_savings`, largest first, and read at most three pages as in C13; if `next_cursor` remains, the total is incomplete, so say so.

Rightsizing estimates are never realized savings and never added to commitment recommendation totals.

## C15. Rightsizing summary

`rightsizing_summary` returns the Rightsizing page header already computed for one `view`, for every AWS tab together and per tab in `services`:

- Count = `total_recommendations` (or a tab's `total`). Annual estimate = `estimated_annual_savings` (or a tab's), quoted as returned; never re-add item rows to rebuild it.
- A null estimate is unknown, not zero. When `savings_unknown_count` is above zero, say how many recommendations have no savings estimate.
- A monthly figure is `estimated_monthly_savings` when returned; never divide the annual figure yourself.

Every figure is an estimate of future savings, never realized savings, and never added to commitment recommendation totals.

## C16. Google Cloud commitment utilization

From `commitment_utilization`, for the window in `scope.window` (the 30 days ending yesterday, as on the Active Commitments page):

The `portfolio` block holds whole-organization figures for the window: every commitment measured in it, including commitments that ended during it.

- Utilization = `portfolio.utilization_percentage`: Σ(`utilization_percentage` × `fee_cost`) ÷ Σ `fee_cost`, both sums over the commitments that have a fee above zero and a measured utilization. Never average the rows' percentages.
- Realized savings = `portfolio.savings`, the sum of the rows' `savings`; savings rate = `portfolio.savings_rate`: savings ÷ Σ `covered_od_equivalent` × 100, the sum over the commitments with measured savings only.
- Commitment cost = `portfolio.spend_on_commitment`, the sum of the rows' `fee_cost`.
- When no commitment was measured for a figure, it uses the organization `totals`, and `portfolio.from_totals` says which figures did.

The Active Commitments page's tiles cover only its open tab and filters, so they can differ from the `portfolio` figures; never present `portfolio` as those tiles. Per-commitment rows match the page's rows. These savings are measured over the window, not a billing cycle: never add them to `savings_summary` or `billing_history` figures.
