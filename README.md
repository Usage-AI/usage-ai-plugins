# Usage AI plugins

Cloud cost optimization with Usage AI: see your cloud savings, bills, commitments and recommendations across AWS, Azure and Google Cloud. Approve recommendations and connect clouds only after you confirm each change. This repository packages the Usage AI remote MCP server and its skills for Claude Code, Codex and Kiro.

Install the plugin where your AI tool supports plugins: its skills load on their own when you ask about savings, bills, commitments or recommendations, and teach the assistant how to read each figure. Adding only the server URL also works; every result then carries its own reading notes.

## Claude Code

```bash
claude plugin marketplace add Usage-AI/usage-ai-plugins
claude plugin install usage-ai@usage-ai
```

Then run `/mcp`, pick `usage-ai` and choose Authenticate. Without the plugin: `claude mcp add --transport http usage-ai https://mcp.usage.ai/mcp`.

## Codex

```bash
codex plugin marketplace add Usage-AI/usage-ai-plugins
codex plugin add usage-ai@usage-ai
```

Without the plugin: `codex mcp add usage-ai --url https://mcp.usage.ai/mcp`, then `codex mcp login usage-ai`.

## Kiro

Install the Power in `powers/usage-ai` (see its README).

## Other AI tools

In a tool that supports remote MCP servers with OAuth, add `https://mcp.usage.ai/mcp` and leave any OAuth client fields empty. Sign in to Usage AI in the window that opens and approve the connection.

## Layout

- `plugins/usage-ai`: Claude Code and Codex plugin
- `powers/usage-ai`: Kiro Power
- `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`: marketplace catalogs

## What each package does

It adds one remote MCP server, `https://mcp.usage.ai/mcp`, and the skills in its `skills/` folder. It runs no local code, scripts or hooks, and it contains no credentials or client IDs. On first use your AI tool identifies itself to the server and opens a browser window: you sign in with your Usage AI account and approve the connection on the Usage AI consent page. After that the tool sends Usage AI tool calls to that server and receives your organization's savings, billing, credit, commitment and recommendation figures. Each package itself sends nothing anywhere else; your AI tool passes your prompts and the tool results to its own model provider under that provider's terms.

Reading is the default. Approving recommendations, changing Autopilot and connecting cloud accounts need the Manage access you choose on the consent page and your Usage AI role, and each change is previewed and applied only after your explicit yes. The tools never buy anything, never move money and never ask for cloud credentials. Access tokens last 15 minutes and are refreshed automatically. A connection ends 30 days after you approve it, or after 7 days without a successful tool call, whichever comes first. Remove it at any time on the AI connections page (https://cloudopt.usage.ai/v2/settings/ai-connections); uninstalling a package alone does not revoke it. Your organization needs AI connections enabled in Usage AI.

Privacy policy: https://legal.usage.ai/privacy  
Terms of service: https://legal.usage.ai/terms  
Support: support@usage.ai

The skills are generated from the Usage AI MCP gateway; open an issue rather than editing them here.
