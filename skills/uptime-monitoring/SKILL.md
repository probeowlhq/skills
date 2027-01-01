---
name: uptime-monitoring
description: "Set up uptime monitoring for this project with ProbeOwl: its websites, its APIs and its cron jobs, with an alert when one breaks. Use when the user wants to hear when their site or a scheduled job stops working, or asks for uptime or SSL certificate monitoring."
license: MIT
---

Set up ProbeOwl uptime monitoring for the project in this workspace.

1. Call `me` first: `mcp` says what this token can do, `usage` how many monitors are left, `alerts` who new monitors alert.
2. Read the project to learn what runs where. Never open .env files (any .env*) or other files that hold secrets, keys or credentials: config, README, deploy and CI files are enough.
3. Find the deployed URLs: the production site, the API and a health route if there is one. Skip localhost, preview deployments and editor or sandbox links: ProbeOwl checks from the public internet.
   - Does the app take payments with Stripe? Then also the route that takes Stripe's webhooks: `http_method` POST, `request_body` {}, and as `expected_status_code` the client error its code refuses an unsigned message with. If it refuses none, create no monitor for it and tell the user: anybody can say there that they paid. If it answers one with a server error, create none either and tell them that it should be a client error.
   - Does it keep data about people in Supabase? Then ask its tables that hold it the way a stranger would, with the publishable key and no login (the key is in the scripts of the deployed page; if you don't find it, ask the user): GET `/rest/v1/<table>?select=id&limit=1` at its Supabase address, with the headers `apikey: <key>` and `Accept: application/vnd.pgrst.object+json`. If a row comes back, anybody can read that table: create no monitor for it and tell the user first. It is closed if the answer says that permission is denied, or finds no rows in a table that has some. Watch the closed one that matters most, with these `custom_headers` and the code of that answer as `expected_status_code`. If permission is denied, add `keyword` "permission denied": a dead key gets the same code. Any other answer, about the key or a name, tells you nothing yet.
4. Find the scheduled jobs: Vercel crons or schedules (vercel.json), Cloudflare cron triggers (wrangler.jsonc, wrangler.toml), GitHub Actions schedule: triggers, Supabase pg_cron, cron services on Railway and Render (railway.json, railway.toml, render.yaml), the hosting platform's scheduler and schedulers inside the app.
5. Call `list_monitors` before you create anything, so nothing is added twice.
6. Call `create_monitor` once per public URL. Call `create_heartbeat` once per scheduled job, with its `cron_schedule` copied from the job, and its `cron_timezone` when it doesn't run on UTC. On a Vercel cron, mind `heartbeat_grace_seconds`: Vercel Hobby crons fire anywhere inside the hour: set 5400 or more. A job that can end well and still do nothing (no mail sent) gets `count_at_least`.
7. Wire each heartbeat, so that the job reports at its very end:
   - Crontab: `line_with_log` takes the place of the line that starts the job. It never goes inside the job's own script. It also sends the end of the job's log, so that a failed run shows its error. Say so, also that cron stops mailing that output if it does today, and if that isn't wanted, put `curl_snippet` right after the job instead. A log the job already has stays: >> stays >>.
   - systemd, Kubernetes, Railway, Render, CI: they act on the exit code. Keep the job's own, send the ping with the options `curl_snippet` has, then exit with the job's code. Many slim images have no curl: there the job's code pings.
   - GitHub Actions: a last step of its own that also runs when the job failed, but not when somebody cancelled it. After a failure it calls `heartbeat_url` + fail/, because $? knows nothing there of the steps before. Give that step continue-on-error: true, so that a ping that doesn't get through never fails the run. Mind `heartbeat_grace_seconds`: GitHub Actions is hours late: 72000 for a daily job.
   - Supabase: a job that is all SQL pings as its last statement, with pg_net. See first that pg_net is on and the address is in Vault: an error in the ping undoes the job's work. If it calls an Edge Function, the function pings, because the SQL ends well either way.
   - In code: wait for the work, then call `heartbeat_url`. Where the error is caught, call `heartbeat_url` + fail/ and pass the error on as before. Give the call a minute to answer, or less where the platform stops the function sooner, and don't let it break the job. In Python send a User-Agent of your own: some firewalls turn the default one away.
   Its ping URL is a secret: it goes into an environment variable or a secret store, never into the repository. A job that cron itself starts usually sees no such variable: there it reads a file. Change the project's files yourself. Ask the user before you change anything that runs now, like a crontab, a server or a database, or give them the line.
8. Make sure an outage reaches someone. If `me` -> `alerts.default_channel_ids` is empty, tell the user. If they want Slack, Discord or similar, ask first, then call `create_alert_channel` and `test_alert_channel`.
9. Call `check_now` on each new monitor that isn't a heartbeat. A few seconds later `list_checks` has a row with the `request_id` it gave you: that is the result.
10. If a create fails because the monitor cap is reached, stop and ask the user. Never delete their monitors to make room.
11. Report each item as verified (a check passed), set up but unverified (for example a heartbeat awaiting its first ping), or blocked, with the reason.
12. Tell the user that after a deploy they can ask you what it broke: `check_after_deploy` compares the pages with before.

## If you don't have ProbeOwl's tools

The steps above use the tools of ProbeOwl's hosted MCP server; `me` is one of them. If you don't have them, ask the user whether to connect it. They sign in in their own browser: never ask for their password.

- If this skill came with the ProbeOwl plugin, the server is there and waits for the user to sign in. In Claude Code they type `/mcp` and choose it.
- Claude Code without the plugin: `claude mcp add --transport http --scope user probeowl-uptime https://mcp.probeowl.com/v1`, then `claude mcp login probeowl-uptime`. The tools are there in the next session.
- Any other program: the user adds `https://mcp.probeowl.com/v1` (Streamable HTTP) to its MCP servers. This page shows them how: https://probeowl.com/docs/mcp/?ref=skill

No account yet? The page where they sign in makes one too: free, no card.

Without the tools you can neither see nor change anything in ProbeOwl: say so, and don't guess.
