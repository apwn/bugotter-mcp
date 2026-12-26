# BugOtter

![BugOtter](assets/logo.png)

Monitoring for indie shippers: uptime, analytics, revenue and errors for every app you ship, in one calm list. Your coding agent can see what broke and help fix it.

This repository is packaging only. It is the plugin listing for ChatGPT, Codex, Claude, Cursor, Gemini, LobeHub and awesome-mcp. It does not contain the BugOtter application.

## What runs

Nothing runs on your machine. The plugin has no code, no scripts and no hooks. It holds:

- `mcp.json` / `.mcp.json`: the address of BugOtter's hosted MCP server, `https://bugotter.com/api/mcp` (Streamable HTTP).
- `skills/bugotter-triage`: one skill, "which of my apps need me today, then drill into the incident or error". It is plain instructions for the agent.
- Manifests (`plugin.json`, `.claude-plugin/`, `.cursor-plugin/`, `lhm.plugin.json`) and the logo.

## Where your data goes

The plugin only talks to bugotter.com. Your agent sends tool calls to `https://bugotter.com/api/mcp`, and sign-in goes through `https://bugotter.com/api/auth`. No other server is called, and no API key or token is stored in this repository.

- Privacy policy: https://bugotter.com/privacy
- Terms: https://bugotter.com/terms
- Security: https://bugotter.com/privacy#security
- Docs: https://bugotter.com/docs/mcp
- Support: hello@bugotter.com

## Sign-in

The first time your agent connects, you sign in to BugOtter in the browser (OAuth 2.1 with PKCE; the client registers itself). The connection is read-only unless you also allow changes on the consent screen, and you can limit it to some of your apps. You can disconnect any agent under Settings → Agent access.

A BugOtter account is required. Every plan includes MCP, and there's a 14-day free trial with no card. The plugin itself is free; BugOtter's plans are billed by BugOtter.

Optional, for clients without OAuth: create an agent token under Settings → Agent access and send it as `Authorization: Bearer bo_…`. The usual sign-in path doesn't need one.

## What it can do

Read issues, errors, uptime, traffic, revenue, deploys, setup, plan and usage, alerts, connections, the status page and more. With write permission, and only after you confirm each change: resolve or snooze issues, post status updates, add checks, and similar. Payment keys, passwords and tokens never come back over MCP. With write access, your agent can read an app's own setup keys if you ask it to.

Try: "Which of my apps need attention today?"

## License

MIT
