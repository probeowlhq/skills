---
name: cron-monitoring
description: "Have each scheduled job report to ProbeOwl, so that the user hears when one fails, does nothing or never starts. For crontab, systemd, GitHub Actions, Vercel, Cloudflare, Supabase, Railway, Render and Kubernetes. Use when the user wants to hear about it when a backup, an import or another cron job fails or doesn't run, or asks for cron or heartbeat monitoring."
license: MIT
---

Make sure I hear about it when a scheduled job of this project fails, does nothing or never starts.

1. Call `me`: `usage` says how many monitors are left, `alerts` who hears about them. Call `list_monitors` too, so nothing is added twice.
2. Find the jobs: crontabs and systemd timers, GitHub Actions schedule: triggers, Vercel crons (vercel.json), Cloudflare cron triggers (wrangler.jsonc, wrangler.toml), Supabase pg_cron, Kubernetes CronJobs, cron services on Railway and Render (railway.json, railway.toml, render.yaml) and schedulers inside the app. Never open .env files (any .env*) or other files that hold secrets.
3. Show me the list: what each job does, when it runs, by which clock, and what a good run leaves behind, for example a backup file or a number of mails. If there are more than fit, ask me which ones matter. Never delete a monitor to make room.
4. Call `create_heartbeat` once per job, with its `cron_schedule`, and with its `cron_timezone` when it doesn't run on UTC. `heartbeat_grace_seconds` has to be longer than the job takes. On a Vercel cron: Vercel Hobby crons fire anywhere inside the hour: set 5400 or more. A job that can end well and still do nothing gets `count_at_least`, and its ping URL ends with ?count= and the number.
5. Let each job report at its very end, after its work:
   - Crontab: `line_with_log` takes the place of the line that starts the job. It never goes inside the job's own script. It also sends the end of the job's log, so that a failed run shows its error. Say so, also that cron stops mailing that output if it does today, and if that isn't wanted, put `curl_snippet` right after the job instead. A log the job already has stays: >> stays >>.
   - systemd, Kubernetes, Railway, Render, CI: they act on the exit code. Keep the job's own, send the ping with the options `curl_snippet` has, then exit with the job's code. Many slim images have no curl: there the job's code pings.
   - GitHub Actions: a last step of its own that also runs when the job failed, but not when somebody cancelled it. After a failure it calls `heartbeat_url` + fail/, because $? knows nothing there of the steps before. Give that step continue-on-error: true, so that a ping that doesn't get through never fails the run. Mind `heartbeat_grace_seconds`: GitHub Actions is hours late: 72000 for a daily job.
   - Supabase: a job that is all SQL pings as its last statement, with pg_net. See first that pg_net is on and the address is in Vault: an error in the ping undoes the job's work. If it calls an Edge Function, the function pings, because the SQL ends well either way.
   - In code: wait for the work, then call `heartbeat_url`. Where the error is caught, call `heartbeat_url` + fail/ and pass the error on as before. Give the call a minute to answer, or less where the platform stops the function sooner, and don't let it break the job. In Python send a User-Agent of your own: some firewalls turn the default one away.
6. The ping URL is a secret: it goes into an environment variable or a secret store, never into the repository. A job that cron itself starts usually sees no such variable: there it reads a file. Change this project's files yourself. Ask me before you change anything that runs now, like a crontab, a server or a database.
7. If `me` -> `alerts.default_channel_ids` is empty, nobody would hear about it: tell me. If they want Slack, Discord or similar, ask first, then call `create_alert_channel` and `test_alert_channel`.
8. Ask me before you start a job by hand: it may send mails or change data. About a minute after its first ping `list_monitors` shows its `status` as up.
9. At the end say of each job whether its ping has arrived, or when the first one is due (`next_expected_ping_at`). Until then it can't alert: say that too.

## If you don't have ProbeOwl's tools

The steps above use the tools of ProbeOwl's hosted MCP server; `me` is one of them. If you don't have them, ask the user whether to connect it. They sign in in their own browser: never ask for their password.

- If this skill came with the ProbeOwl plugin, the server is there and waits for the user to sign in. In Claude Code they type `/mcp` and choose it.
- Claude Code without the plugin: `claude mcp add --transport http --scope user probeowl-uptime https://mcp.probeowl.com/v1`, then `claude mcp login probeowl-uptime`. The tools are there in the next session.
- Any other program: the user adds `https://mcp.probeowl.com/v1` (Streamable HTTP) to its MCP servers. This page shows them how: https://probeowl.com/docs/mcp/?ref=skill

No account yet? The page where they sign in makes one too: free, no card.

Without the tools you can neither see nor change anything in ProbeOwl: say so, and don't guess.
