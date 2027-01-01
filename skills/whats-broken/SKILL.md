---
name: whats-broken
description: "Say what is down, since when, and what to look at first, from ProbeOwl's checks. Use when the user got an alert, thinks their site, API or cron job is down, or asks whether everything is up."
license: MIT
---

Tell me what is broken right now, from what ProbeOwl observed.

1. Call `list_monitors` (failing ones come first) and pick out every monitor whose `status` is down or degraded. One reading unknown has no verdict yet (a new monitor whose first check is on its way or failed once), and awaiting_first_ping is a cron job that has never pinged: list those apart, as waiting for a verdict, never as broken.
2. Call `list_incidents` with `status` open.
3. Call `get_incident_evidence` on each of them: what failed, since when, and what to look at first.
4. Report what was observed. ProbeOwl checks from outside, from one region, so it sees the symptom and never the cause: don't state a cause.
5. Propose the next checks, with the command the evidence gives to reproduce the failure.
6. Ask me before you queue a fresh check on any monitor.

If nothing is down and no incident is open, say so plainly.

## If you don't have ProbeOwl's tools

The steps above use the tools of ProbeOwl's hosted MCP server; `me` is one of them. If you don't have them, ask the user whether to connect it. They sign in in their own browser: never ask for their password.

- If this skill came with the ProbeOwl plugin, the server is there and waits for the user to sign in. In Claude Code they type `/mcp` and choose it.
- Claude Code without the plugin: `claude mcp add --transport http --scope user probeowl-uptime https://mcp.probeowl.com/v1`, then `claude mcp login probeowl-uptime`. The tools are there in the next session.
- Any other program: the user adds `https://mcp.probeowl.com/v1` (Streamable HTTP) to its MCP servers. This page shows them how: https://probeowl.com/docs/mcp/?ref=skill

No account yet? The page where they sign in makes one too: free, no card.

Without the tools you can neither see nor change anything in ProbeOwl: say so, and don't guess.
