# After you connect

What happens once a cloud is connected, and when each thing first appears. Timings are typical, not guaranteed; they depend on your cloud provider delivering data.

Two account types behave differently:

- **Paid accounts:** your organization has an agreement with Usage AI.
- **Evaluation accounts:** not yet on a paid plan. You still get recommendations, but some analyses run less often or not at all, and nothing is billed.

## AWS

| What | When it first appears |
|---|---|
| First recommendations for EC2, RDS, Redshift, OpenSearch and ElastiCache | Minutes after you click **Visit AWS Dashboard** on the finish page. The finish page says most metrics appear within 10–25 minutes |
| Neptune, DocumentDB and Timestream recommendations, and the Database Savings Plan recommendation | After the next scheduled analysis: overnight for paid accounts; for evaluation accounts the next day at first, then on the weekly evaluation schedule |
| EBS, rightsizing and DynamoDB analysis | Paid accounts only, after the next overnight run |
| Commitment utilization and coverage | Paid accounts: after the next morning run, always two days behind because AWS Cost Explorer data lags. Evaluation accounts: coverage and utilization charts during roughly the first 75 days after an account is connected, also two days behind |
| New member accounts in your AWS Organization | Paid accounts: the next overnight run. Evaluation accounts: ask support |

Notes:

- Savings Plan recommendations for an EC2 instance appear only once the instance has run for a minimum number of days (or is part of an Auto Scaling group's steady capacity). A new workload is not recommended on day one.
- Recommendation risk scores use about 30 days of CloudWatch history. A newly connected account can show higher risk until that history exists.
- If Cost Explorer hourly granularity was just enabled, AWS needs about 24 hours for current-month data.
- The first run happens before your existing Reserved Instances and Savings Plans are fully loaded. Recommendations can change after the first overnight run; the later ones account for what you already own.

## Google Cloud

| What | When it first appears |
|---|---|
| Compute Engine, GKE, Memorystore and Managed Kafka inventory, and first compute recommendations | The first run starts as soon as you finish |
| Billing history, existing commitments and their utilization | Once Google has delivered the Detailed export. Usage AI loads up to 90 days of history that your export contains. A newly enabled export can take up to 5 days. If you finish between 02:30 and 07:00 UTC, this part starts at 07:00 UTC |
| Per-resource commitment recommendations (spend-based, resource-based, BigQuery slots) | After the billing history loads. A resource needs about 7 days of steady usage before it is recommended |
| Cloud SQL recommendations | Paid accounts, after the next overnight run |
| Ongoing updates | Every night. Evaluation accounts with a billing export get commitment data and recommendations nightly too |

The finish page and **Settings → Integrations** show the first-run status ("loading your Google Cloud billing history…", "ready", "waiting for export").

Without a Detailed billing export, Usage AI cannot measure commitment utilization and savings automatically; the dashboard shows "Utilization and billing are manual for this account." Add the export to fix that.

## Recommendations

Recommendations are estimates of what a commitment would save. They are not realized savings, and an empty list on day one does not mean there is nothing to save.

## Billing

- Usage AI's fee is a share of the savings from commitments that **Usage AI buys for you**, as set in your agreement. Commitments you bought yourself are not billed. Evaluation accounts are not billed.
- **Invoiced customers** receive an invoice per calendar month.
- **AWS Marketplace customers** are billed by AWS through your Marketplace subscription, on a cycle from the 25th of one month to the 24th of the next.
- Becoming a paid account is arranged with Usage AI; it is not a dashboard setting.
- For Google Cloud, savings are measured from your Detailed billing export.

Ask your Usage AI contact for anything specific to your agreement.
