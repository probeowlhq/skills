---
name: status-page
description: "Make a public ProbeOwl status page from the monitors that are to be shown. Use when the user asks for a status page, or wants customers to see whether the service is up."
license: MIT
---

Set up a public ProbeOwl status page for my customers.

1. Call `me`: `usage` says how many status pages are left. If none are, tell me: then the monitors can only go on a page I already have.
2. Call `list_status_pages` and `list_monitors`.
3. Ask me which monitors are customer-facing. Never put a monitor on the page that I didn't name: the page shows its name and uptime to anyone.
4. Call `create_status_page` with a `title`, a `slug` and the `monitor_ids` I named. If I'd rather add them to a page I already have, call `update_status_page` with that page's current `monitor_ids` (from `list_status_pages`) plus the new ones: it replaces the page's list with exactly what you pass.
5. Give me the page's `public_url`, and pass on any `warnings` in the result.

## If you don't have ProbeOwl's tools

The steps above use the tools of ProbeOwl's hosted MCP server; `me` is one of them. If you don't have them, ask the user whether to connect it. They sign in in their own browser: never ask for their password.

- If this skill came with the ProbeOwl plugin, the server is there and waits for the user to sign in. In Claude Code they type `/mcp` and choose it.
- Claude Code without the plugin: `claude mcp add --transport http --scope user probeowl-uptime https://mcp.probeowl.com/v1`, then `claude mcp login probeowl-uptime`. The tools are there in the next session.
- Any other program: the user adds `https://mcp.probeowl.com/v1` (Streamable HTTP) to its MCP servers. This page shows them how: https://probeowl.com/docs/mcp/?ref=skill

No account yet? The page where they sign in makes one too: free, no card.

Without the tools you can neither see nor change anything in ProbeOwl: say so, and don't guess.
