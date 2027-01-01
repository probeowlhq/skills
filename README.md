# ProbeOwl for coding agents

Uptime monitoring, deploy checks and status pages for websites, APIs, cron jobs, SSL certificates, ports and DNS.

With this, your coding agent sets the monitoring up from your project, says what is down and what to look at first, and tells you what a deploy broke. It is the address of ProbeOwl's hosted MCP server and these skills:

- `uptime-monitoring`: Set up uptime monitoring for this project with ProbeOwl: its websites, its APIs and its cron jobs, with an alert when one breaks.
- `cron-monitoring`: Have each scheduled job report to ProbeOwl, so that the user hears when one fails, does nothing or never starts. For crontab, systemd, GitHub Actions, Vercel, Cloudflare, Supabase, Railway, Render and Kubernetes.
- `whats-broken`: Say what is down, since when, and what to look at first, from ProbeOwl's checks.
- `check-my-deploy`: Compare the live pages with how ProbeOwl saw them before a deploy, and fix what got worse: a page hidden from search engines, a lost title or security header, a secret key in a script.
- `status-page`: Make a public ProbeOwl status page from the monitors that are to be shown.

## Ask it

- Is everything up?
- Watch my site and my nightly backup, and email me when one fails.
- I just deployed. Did it break anything?
- Make a status page for my customers.

## Install

In Claude Code:

```text
/plugin install probeowl-uptime --marketplace probeowlhq/skills
```

Then type `/mcp`, choose `probeowl-uptime` and sign in. It opens your browser: there is no key to copy.

In Grok Build (Cursor), Codex and other agents, this brings the skills:

```sh
npx skills add probeowlhq/skills
```

The tools they use come from the MCP server `https://mcp.probeowl.com/v1`. Add that address in your agent's settings and sign in. How it goes in each one: https://probeowl.com/docs/mcp/?ref=github

You need a ProbeOwl account. It is free and asks for no card: https://probeowl.com/?ref=github

None yet? Your agent sets one up with you: https://probeowl.com/agent-setup.md?ref=github

## What it sends

The files in here are text, there is no program among them. Your agent talks to `https://mcp.probeowl.com/v1` and sends what it writes into a tool: the addresses to watch, their names and settings, where alerts go, the schedules of your jobs. ProbeOwl then checks those addresses from its own server.

To watch a scheduled job, your agent adds a line or a few lines of code to it. From then on the job tells ProbeOwl how each run went, and it can send the end of its log too. Of a failed run ProbeOwl keeps that text, encrypted, for up to 30 days. Of a good run it keeps none.

When you sign in, you choose whether your agent may only read or also change things. You can disconnect it in your account at any time. Privacy: https://probeowl.com/privacy?ref=github

## License

MIT, for the files in here. ProbeOwl itself is a hosted service with its own terms: https://probeowl.com/terms?ref=github
