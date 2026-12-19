# Which Usage AI figures may be added

Where a tool returns `derived` figures, quote them: they are the totals, changes and checks the dashboard computes. Combine figures yourself only as this table allows and in one currency. Clouds of one billing month add up even when a cloud's row covers an earlier usage month, as on the Billing page; say which usage month each cloud covers.

| Figure | How it may be combined |
|---|---|
| Gross savings | Add across clouds or services of the same billing month, and across months for a range total. Never add to net savings, credits, fees or estimates. |
| Net savings | Add across clouds or services of the same billing month, and across months for a range total. Never add to gross savings or credits, and never subtract a fee from it. |
| Commitment loss adjustment | Add across clouds or services of the same billing month, and across months for a range total. It is already inside net savings. |
| Service fee | Add across clouds or services of the same billing month, and across months for a range total. A fee is a charge, never a saving. |
| Fee rate | Never add or average rates; quote each row's rate (derived fee_rate_percentage). |
| Credits applied | Add across clouds or services of the same billing month, and across months for a range total. Credits are money returned, never savings, and never a cloud-provider credit. |
| Amount charged | Add across clouds or services of the same billing month, and across months for a range total. Negative means Usage AI owes the customer. |
| UsageAI invoice | Add across months for the amount invoiced over a range. Never rebuild it from fees and credits, and never add it to savings. |
| On-demand cost | Add across clouds or services of the same billing month, and across months for a range total. It covers committed usage only, never the whole cloud bill. |
| Optimized cloud cost | Add across clouds or services of the same billing month, and across months for a range total. |
| On-demand equivalent | Add across commitments of the same window only. |
| Commitment cost | Add across commitments of the same window only. |
| Commitment savings | Never add to gross savings; it is a different measure of the same cycle. |
| Savings rate | Never add or average percentages; divide summed savings by summed on-demand equivalent. |
| Month-over-month change | Never add or average changes. |
| Lifetime savings | Never add to last-cycle or monthly savings. A multi-cloud figure counts a cloud with a negative lifetime total as zero, so it can differ from the sum of the clouds. |
| Covered spend | Never add or average percentages; covered spend ÷ eligible spend is already returned. |
| Coverage by commitment family | Never add the Savings Plan and reservation figures; they are overlapping views of one usage. |
| Average utilization | Never add or average percentages; the returned figure is already weighted by commitment cost. |
| Commitment utilization | Never add or average rows; use the weighted portfolio or cycle figure. |
| Commitment amount | Never add amounts of different units (dollars, vCPU, GB, slots). |
| Monthly value | Add dollar values only; commitments without a dollar value stay unvalued. |
| Expiring commitments | Count only; quote the returned totals. |
| Recommendation estimate | Never add to realized savings; quote the returned totals instead of re-adding rows. |
| Hourly commitment | Add only within one cloud's recommendations; the returned totals already do. |
| Rightsizing recommendation | Never add to commitment recommendations or realized savings. |
| Rightsizing status | Count only. |
| Monthly savings | Add only rows that count in totals; never to commitment estimates or realized savings. |
| Counts in totals | Rows marked false are never added. |
| Savings basis | Text, never a number. |
| Rightsizing estimate | Never add to commitment estimates or realized savings; quote as returned. |
| Annual savings | Add only rows that count in totals; never to realized savings. |
| On-demand rate | Never add rates of different resources. |
| Peak utilization | Never add or average. |
| Google Cloud commitment utilization | Never add or average rows; the portfolio figure is already weighted by fee. |
| Commitment fee | Add across commitments of the same window. |
| Measured commitment savings | Add across commitments of the same window; never to billing-month savings. |
| Term | Never add. |
| Day counts | Never add. |
| Count | Add counts of the same kind only. |
| File size | Never add. |
| Coverage trend | Never add or average the points. |
| Commitment cost | Quote as returned for its window. |
| Portfolio utilization | Never add or average. |
| Realized savings | Quote as returned for its window; never add to billing-month savings. |
| Hourly commitment | Add within one commitment type only. |
| Fee paid | Add across clouds or services of the same billing month, and across months for a range total. |
| Returned per fee dollar | Never add or average ratios. |
| Commitment-eligible hours | Never add reservation and Savings Plan figures together. |
| Commitment-eligible cost | Never add reservation and Savings Plan figures together. |
| Unpriced hours share | Never add or average. |
| Gross cost | Add within one currency only. |
| Credit | Add within one currency only; net cost already includes it. |
| Net cost | Add within one currency only; never add to Usage AI savings. |
| Unblended cost | Never add the four AWS cost views together; add within one view only. |
| Net unblended cost | Never add the four AWS cost views together. |
| Amortized cost | Never add the four AWS cost views together. |
| Net amortized cost | Never add the four AWS cost views together. |
| Credits earned | Never add to lifetime savings. |
