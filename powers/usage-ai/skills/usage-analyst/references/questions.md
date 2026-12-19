# Answering common Usage AI questions

Each answer starts with its scope (clouds, month or window, accounts) and ends with anything missing, partial or not available. Recipe numbers (C1 to C16) refer to the Usage AI calculation recipes. When a tool is not available to you, say which figure you cannot provide and name the dashboard page that shows it.

## Which clouds and accounts?

When you are unsure which clouds or accounts the organization has, call `org_context` first. It lists, per cloud, whether it is connected, its Integrations status, its accounts (AWS accounts with their `internal_id`, Azure subscriptions, Google Cloud projects; `accounts_truncated` when more than 200), whether a Google Cloud billing export is recorded, the tools you can call for that cloud (`available_tools`) and, when you can read reporting periods, the latest published month (`default_month`). Only pass clouds a tool lists for that cloud. A connection limited to selected AWS accounts sees only those accounts.

## Which month?

When the user names no month, call `reporting_periods` with the clouds in scope and use its `default_month`, the latest published month. Use surface `billing` before `billing_history` or `monthly_credits`, and surface `overview` before `savings_summary`, `savings_trend` or `coverage_utilization`. It lists only the 12 newest months: for an older month, call the tool anyway. Only a `reporting_period_unavailable` error means the month is not published.

## Ordinary questions in one call

When these tools are listed, they answer the three most common questions in one call. Each returns the whole result of every tool it reads under `components`, unchanged, and `findings`: what those results show, each with its `kind` (`measured_change`, `data_gap` or `threshold`), a statement that quotes the returned value, its `evidence` (paths into `components`), its `limitation` and a `follow_up` tool. Quote the findings and the component figures; a finding never says why something changed, so never add a cause the records do not show.

- "How did we do last month?": `review_savings` (default the latest published month): `savings_summary`, `billing_history` for the month and the month before, and `commitment_breakdown`. Quote the month-over-month change from `billing_history`'s `derived.month_over_month`.
- "Why is my Usage AI bill this amount?": `explain_bill` (default the latest published billing month): `billing_history`, `monthly_credits` and `fee_roi` for the same month. Explain it in the order below.
- "How are our commitments doing?": `review_commitments` with one `cloud` (default `aws`): `commitment_portfolio`, `commitment_expiry` (next 90 days) and `commitment_trend` (last 3 months of coverage).

When `completeness` is `partial`, a part could not be read: it stays in `components` as its error, so name what is missing. `publication_changed` means the figures were republished while reading: call the tool again. When these tools are not listed, use the single tools below.

## How much did we save this month, by cloud?

`billing_history` for the month, with `clouds` left out unless the user named clouds (C1). Show a row per cloud and a total row, with gross savings, fee before credits, credits applied and net savings. Lead with net savings if the user asks what they kept, gross savings if they ask what the commitments saved, and say which one you are quoting.

## Why is my Usage AI bill this amount?

1. `billing_history` for the month, with `clouds` left out: `organization_totals.usageai_fees` is the UsageAI Invoice, the amount due after credits (C2).
2. Explain it in this order: gross savings, the fee before credits on those savings, then credits applied.
3. `monthly_credits` for the same month and clouds shows which services and commitment types the fee and credits came from, with each row's fee rate (C4, C5).
4. If the user is comparing with a payment, say that the dashboard shows the Usage AI amount for the month. If they pay through a cloud marketplace, the marketplace bills on its own schedule, so dates and amounts on that invoice can differ.

Do not speculate about causes the records do not show, such as usage changes or purchases.

## Reconcile fees and credits

C3: one table per cloud plus a total, the net identity check, the cloud sum check and, if asked, the service row check. Report every difference above $0.01 exactly as found.

## How did this month compare with last month?

C6. For the latest closed cycle use `savings_summary`; for other months use `billing_history` over both months. Compare like with like: same field, same clouds. For more months use C7.

## How much have we saved in total?

`savings_summary` (C8): lifetime savings since `first_month_with_data`, and separately the last closed cycle. Do not add them.

## What is our coverage and utilization?

`coverage_utilization` for the latest published month, once with `metric` `coverage` and once with `utilization` (C9). AWS only, latest closed cycle only. For one AWS commitment's utilization use `commitment_list` (C10).

For Google Cloud, use `commitment_utilization` (C16): the Active Commitments page's last 30 days ending yesterday, one row per commitment as on the page, and whole-organization figures for the window in `portfolio` (the page's tiles cover only its open tab and filters, so they can differ). Name the window from `scope.window`. Never add these figures to billing-cycle savings or to the AWS figures. For one Google Cloud commitment's days, call `commitment_utilization_daily` with its `commitment_id`; when `series_basis` is `product`, say the days are its product's figures, not the commitment's own.

For a coverage trend over time, `commitment_trend` with one `cloud` (`aws` or `gcp`; Azure has none), the page's tab as `commitment_type` (`savingsplan` or, on AWS, `reservation`) and its service pill as `service`. It defaults to monthly points over the last 3 months; pass `start_date` and `end_date` for a window shorter than 12 months, at most 18 months back and ending at least 2 days ago. Quote the points as they are, name the window from `scope.window`, and never average them into one coverage.

For one commitment as the Active Commitments detail panel shows it, `commitment_details` with its `cloud`, `kind` and the `id` (or `savingsPlanId` for a savings plan) that `commitment_list` returned. For Google Cloud it adds the panel's daily chart in `gcp_utilization`. A null AWS `utilizationPercent` is unknown, not 0%; `not_found` means no such commitment in this connection's scope.

For where commitment-eligible AWS usage sits, `eligible_spend_query` with one `commitment_type` (`reservation` or `savingsplan`) and `group_by` of one or two of `service`, `region`, `instance_family`, `instance_type`, `platform` and, for reservations only, `account`. It returns on-demand, covered and total hours and dollars per day or month over the coverage trend's window. Reservation dollars are on-demand equivalent (`cost_basis`), so quote hours first; always quote `unpriced_hours_share` and `pricing_as_of` with a dollar figure, never add the reservation and Savings Plan views, and never call it the AWS bill. A connection limited to selected AWS accounts can read reservations only.

For the Active Commitments tiles of one cloud and tab, `commitment_portfolio` with `cloud`, `kind` and `row_scope` (`all`, `customer` or `usage`): commitment cost, portfolio utilization and its change in percentage points, and realized savings over the last 30 days. When `utilization_info` has the UTILIZATION_BASIS_MIXED code, say the figure blends Savings Plan dollars and reservation hours.

## Which commitment types saved the most, and what did our fee return?

For a published month (default the latest), `commitment_breakdown` gives gross savings per commitment type, as the Savings overview donut, and `fee_roi` gives per service the gross savings, fee paid, credits and what the customer kept, with `all_clouds` as the invoice-month receipt across every cloud. Quote `returned_per_paid_fee_dollar` as returned; never recompute it. `credits_lifetime` gives the Credits earned tile, cumulative to `cutoff_date`; never add it to lifetime savings.

## What expires soon?

`commitment_expiry` with the window the user asked for (30, 60, 90 or 180 days; 90 when unspecified), every commitment kind (the default) and `clouds` left out unless the user named clouds (C11). Give the count, the monthly and annual value up for renewal, and the count that has no dollar value. For the individual commitments, use the rows returned and C10 for days left. For the full inventory use `commitment_list`, at most three pages, and say when more pages remain. Its AWS rows are the commitments active now, as on the Active Commitments page; Azure and Google Cloud rows are every commitment that page lists.

## Which recommendations should we act on?

1. `recommendation_list` for the summary by cloud, service and commitment type (C12): `totals` for every cloud, `cloud_totals` per cloud. Pending savings are what is still open. Name each row by its `label`, as the dashboard does.
2. For individual recommendations, `recommendation_items` for each category with open savings (a summary row's `id` is its `category_id`), `statuses` `["Pending Approval"]`, ranked by `annual_savings` (C13). Azure rows appear in the summary only; there are no Azure items to list. `recommendation_details` gives one recommendation in full.
3. Present them as estimates, largest first, with term, payment option and hourly commitment where returned.
4. Read tools never change anything. Approve recommendations only with recommendation_decision_preview and recommendation_decision_confirm, when they are listed: preview first, show every item and the assistant_notice, and confirm only after the user's explicit yes in this conversation. Only whole-organization connections can decide. Approved recommendations go through Usage AI's purchase process and coverage ramps up accordingly; the assistant never buys anything or says whether anything was bought. Rejecting a Google Cloud recommendation is permanent. It is possible here only where the user's client shows Usage AI's own confirmation form, and the confirm then asks the user there; elsewhere the tools refuse it with confirmation_unavailable and the user rejects it on the Recommendations page of the Usage AI dashboard. When the recommendation decision tools are not listed, the user makes every decision on the Recommendations page of the Usage AI dashboard. Rule 9 of the guardrails has the full steps.

## Which resources should we rightsize?

1. For AWS, start with `rightsizing_summary`: `total_recommendations` and `estimated_annual_savings` for every AWS tab together, and one row per tab in `services` (C15). `view` follows the Rightsizing page's **Show** menu: `all` (the default: Recommended and Applied), `recommended`, `applied`, `completed` (changes Usage AI confirmed), `snoozed` and `dismissed`.
2. For a tab's recommendations, `rightsizing_items` with that `service` and the same `view`, largest estimated monthly savings first. Give for each the resource, `current_type`, `recommended`, `confidence` and the monthly and annual estimate. Applied items were marked as applied and Usage AI has not yet confirmed the change. Read at most three pages; if `next_cursor` remains, say the list is incomplete.
3. `rightsizing_details` with the `recommendation_id` and `service` gives one recommendation in full, including `observed_utilization`.
4. Google Cloud rightsizing is read with `recommendation_items` for `gcp/compute_engine/rightsizing` or `gcp/cloud_sql/rightsizing`, and may not be available for this organization; if the read is denied, say it is not available here. Rank those items by `monthly_savings` and total them with C14.
5. Rightsizing estimates are separate from commitment recommendations and from realized savings; never add them together.
6. The customer makes the change in their own cloud account. On the Rightsizing page they can then use **Mark as applied**, **Snooze** (30, 60 or 90 days), **Dismiss**, or **Move back to recommendations**. You cannot change anything. Rightsizing analysis runs for paid accounts, after the next overnight run, so an empty list for a new or evaluation account does not mean nothing can be rightsized.

## Are our cloud connections working?

`integration_health`, with `clouds` left out for every connected cloud. For each account give its `status`, `reason`, `hint` and `last_checked_at`, then any access check whose `status` is not `ok`. An `UNKNOWN` account or an `unknown` check has not been confirmed: never call it healthy. When `available` is false, health is unknown right now; say so instead of reporting the connections as fine. To fix an access problem, point the user to the hint and the Integrations page in the dashboard.

## What do we spend on Google Cloud?

`gcp_spend_query` returns spend on the GCP services Usage AI tracks for commitments, not the whole bill: gross cost, each credit (negative) and net cost per Google billing day or invoice month, grouped by one or two of `billing_account`, `project`, `service`, `region`, `sku_class`, `consumption_model` and `resource`, with the query's `total`. Say it excludes tax and adjustments, quote gross and net by name, and treat dates after `complete_through` as not final. `export_unavailable` means the organization has no usable Detailed billing export: point the user to Integrations and never report zero. A Standard export's billing account cannot be broken down by `resource` (see the warnings).

## Things to say when data is missing

- A month with an error or no data: "No published figure for <month>." Never zero.
- A month with `basis` `provisional`: "<month> is a provisional estimate to <period_end>; it changes until the invoice is final." With `basis` `existing`: "<month> is not final yet." Keep the label on every figure from that month.
- `completeness` `partial`: name what is missing.
- `publication_changed`: the figures were updated while you were reading; read them again before answering.
- An `info` item such as `SOURCE_STALE` or `SOURCE_ABSENT`: say the figure may be out of date, or has no source, for the cloud it names.
- `reporting_period_unavailable` or `metric_unavailable`: the figure is not available for that month or cloud through these tools.
- `access_denied` or a tool you cannot see: your connection does not include that data; the dashboard may show it to users with access.
