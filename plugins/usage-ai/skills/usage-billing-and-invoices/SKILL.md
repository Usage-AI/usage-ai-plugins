---
name: usage-billing-and-invoices
description: Reading the Usage AI bill and invoices the way the Usage AI dashboard does. Use for: explain my bill, what do we owe, fees, credits, cashback, negative invoice, invoice PDF.
---

Resolve tool names through the connected Usage AI server; a host may prefix their names. Use only the tools the server makes available to you. Follow the usage-analyst rules for every figure. Installing this skill grants no access.

# Reading the Usage AI bill and invoices

Use for: explain my bill, what do we owe, fees, credits, cashback, negative invoice, invoice PDF.

## How to read the fields

From `billing_history` for one month (`organization_totals`, and `cloud_totals.<cloud>` per cloud):

- **Fee before credits** (`gross_fees`): the Usage AI service fee on the month's savings.
- **Credits applied** (`credits`): money Usage AI returned for commitments that lost money, credit and cashback together. Never a cloud-provider credit or promotion.
- **Commitment loss adjustment** (`commitment_loss_adjustment`): commitment losses credited separately, taken out of net savings so the credit does not read as extra savings.
- **UsageAI Invoice** (`usageai_fees`): the amount due to Usage AI after credits, as on the Billing page and the invoice. Negative means Usage AI owes the customer.
- **Invoice lines** (`derived.months[].invoice`): `fee_before_credits`, `credits_adjustment` (the credits as a negative line) and `amount_due` (the UsageAI Invoice as billed). `owed_to_customer` is true when the amount is negative.
- **Fee rate** of a service row: `monthly_credits → derived.months[].rows[].fee_rate_percentage`, the "% Fee" column.
- **Service rows** (`monthly_credits`): the "Savings by commitment type" table. `derived.months[].cloud_subtotals` is that table's total row per cloud.

## Adding and averaging

- Never rebuild the amount due from fees and credits, and never compute a fee from savings × a rate. Quote `amount_due`.
- Service rows and the billing summary describe the same bill: never add them together.
- `derived.months[].checks` confirms the month adds up. If its `status` is `difference`, report both figures listed in `differences` as returned; never adjust either.
- Over several months, the total amount invoiced is `derived.range.organization_totals.usageai_fees`.
- Never add or average fee rates.

## Clouds billed together

The UsageAI Invoice adds each cloud's lines as billed. Explain only the lines the tools return; never recompute a cloud's fee or credit, and never say whether a loss on one cloud was offset against another. For a question about how a loss was treated, point the user to the Billing page or their Usage AI contact.

## Timing

- A month that is `provisional` or `existing` is not the invoice yet.
- Customers who pay through a cloud marketplace are billed by the marketplace on its own schedule, so invoice dates and amounts there can differ from the dashboard.
- Only when the user asks for the invoice or savings breakdown PDF, call `billing_documents`, one month at a time, and hand over its link as returned.

## Wording

- Say "service fee", "credits applied", "amount due" and "UsageAI Invoice". Say "Usage AI owes you" for a negative invoice.
- Never call the fee a saving, the credit a cloud-provider credit, or the invoice the cloud bill.
- Never describe how fees or credits are calculated beyond the lines above.

## Example (invented figures)

"For September 2026 the fee before credits was $240.00, credits applied were $500.00 (shown as −$500.00 on the invoice), so the UsageAI Invoice is −$260.00: Usage AI owes you $260.00."
