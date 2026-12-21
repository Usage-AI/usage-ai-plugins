# Usage AI for Claude Code and Codex

Usage AI reduces cloud costs for finance, engineering and FinOps teams. It is a cloud cost optimization and commitment management service that buys and manages cloud commitments across AWS, Microsoft Azure and Google Cloud (GCP): AWS Savings Plans and Reserved Instances, Azure reservations and Google Cloud committed use discounts. Usage AI shares the savings. This plugin brings your Usage AI account into your AI assistant, so you can see what you save on your cloud bills and find where to save more.

Ask about your own Usage AI account and get the figures the Usage AI dashboard shows: gross and net savings after fees for the last billing cycle and over time, each month's bill with the service fee, credits and net savings, the commitment inventory (AWS Savings Plans and Reserved Instances, Google Cloud committed use discounts, Azure reservations) with upcoming expiry, AWS commitment utilization and coverage, and commitment and rightsizing recommendations with their estimated savings. For Usage AI customers and their finance, engineering and FinOps teams.

Within what your Usage AI role allows in the dashboard, you can also approve recommendations, turn Autopilot on or off for a product, and, as an organization admin, connect AWS, Google Cloud and Azure accounts. Every change is previewed first and applied only after your explicit yes. Approving a recommendation sends it into Usage AI's purchase process; the connector itself never buys anything, never moves money and never asks for cloud credentials.

You choose View or Manage access per area on the Usage AI consent page, and you can remove the connection at any time on the AI connections page in the Usage AI dashboard (https://cloudopt.usage.ai/v2/settings/ai-connections). If your organization does not use AI connections yet, request access on the consent page; Usage AI approves it.

## Install

Claude Code: `/plugin install usage-ai --marketplace Usage-AI/usage-ai-plugins`, then `/mcp`, pick `usage-ai` and choose Authenticate.

Codex: `codex plugin marketplace add Usage-AI/usage-ai-plugins`, then `codex plugin add usage-ai@usage-ai`.

Skills:

- `monthly-finops-review`
- `commitment-health`
- `billing-explainer`
- `usage-analyst`
- `cloud-onboarding`
- `usage-savings`
- `usage-billing-and-invoices`
- `usage-commitments-and-utilization`
- `usage-coverage`
- `usage-recommendations`
- `usage-rightsizing`
- `usage-multi-cloud`

## What this package does

It adds one remote MCP server, `https://mcp.usage.ai/mcp`, and the skills in its `skills/` folder. It runs no local code, scripts or hooks, and it contains no credentials or client IDs. On first use your AI tool identifies itself to the server and opens a browser window: you sign in with your Usage AI account and approve the connection on the Usage AI consent page. After that the tool sends Usage AI tool calls to that server and receives your organization's savings, billing, credit, commitment and recommendation figures. The package itself sends nothing anywhere else; your AI tool passes your prompts and the tool results to its own model provider under that provider's terms.

Reading is the default. Approving recommendations, changing Autopilot and connecting cloud accounts need the Manage access you choose on the consent page and your Usage AI role, and each change is previewed and applied only after your explicit yes. The tools never buy anything, never move money and never ask for cloud credentials. Access tokens last 15 minutes and are refreshed automatically. A connection ends 30 days after you approve it, or after 7 days without a successful tool call, whichever comes first. Remove it at any time on the AI connections page (https://cloudopt.usage.ai/v2/settings/ai-connections); uninstalling the package alone does not revoke it. Your organization needs AI connections enabled in Usage AI.

Privacy policy: https://legal.usage.ai/privacy  
Terms of service: https://legal.usage.ai/terms  
Support: support@usage.ai
