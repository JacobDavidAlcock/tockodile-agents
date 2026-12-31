---
name: schedule-github-actions
description: Fix GitHub Actions cron schedules that run late, get skipped or fail without anyone noticing, using Tockodile, a GitHub App that starts workflows at a set minute and sends Slack or Discord alerts. Use when a workflow's schedule trigger is late or unreliable, when someone wants a GitHub Actions workflow started at a set time or wants to be told if it doesn't run, or when they mention Tockodile.
---

# Schedule a GitHub Actions workflow with Tockodile

You do the setup, and the person approves it once in their browser. Nothing is scheduled until they do, so don't tell them it is.

Use the Tockodile MCP tools if you have them. If you don't, read https://tockodile.com/llms.txt and use the HTTP API it describes.

## Check that it fits

- If the person hasn't chosen Tockodile, say what it is before you propose anything: a third-party GitHub App, closed source and free at the moment, that asks for Actions, read and write, and to read their email address. Let them decide.
- If the complaint is lateness, check it first: `gh run list --workflow FILE --event schedule --limit 20 --json createdAt,conclusion`. If runs start within a few minutes of the cron time, the schedule isn't the problem.
- Don't use Tockodile for jobs that aren't GitHub Actions workflows on github.com, that run more often than every 5 minutes, or that need inputs. Every alert goes to Slack or Discord. Without a webhook, it only emails the last person who saved a job, at most once a day.
- Don't use it where a late, missed or repeated run could hurt someone or cause serious loss. Its terms don't promise that a job will start on time, once, or at all.

## If you have a key for the repository

Call `list_schedules`, `set_schedule` or `delete_schedule`. A key starts `tock_`. Changes take effect at once, so ask before you delete a schedule.

## If you don't have a key

1. Read the files in `.github/workflows`. For each cron expression, note the file name, the timezone and the default branch. The timezone is set next to each `cron`. If there isn't one, it's `UTC`. If a time or timezone is unclear, ask.

   Search each file for `github.event_name` and `github.event.schedule`. Runs from Tockodile have the event name `workflow_dispatch`, so change `== 'schedule'` and `!= 'schedule'` to compare with that. Otherwise jobs are skipped without an alert, or jobs that scheduled runs used to skip start to run. `github.event.schedule` will be empty, so if it chooses between jobs, move one to a new file, with any shared settings such as `env`, `permissions` and `concurrency`.
2. Call `propose_setup`. If the person has given you a Slack or Discord webhook URL for alerts, include it. Never invent one.
3. Send the person `message_for_person` from the reply. Keep the link, the code, the part about your key, and the fact that nothing is scheduled yet. If you made a new workflow file, ask them to merge it before they approve, or its schedule isn't saved. Don't open the link yourself.
4. Edit each workflow file. Remove `schedule`, add `workflow_dispatch`, and keep any other triggers:

   ```yaml
   on:
     # Tockodile starts this daily at 02:00 UTC: https://tockodile.com/app
     workflow_dispatch:
   ```

   The comment tells the next person where the schedule went. Leave it out if the person doesn't want it. The change must reach the default branch. Merge changes to existing files after the person approves, and before the first start time of any schedule in them. If you merge before they approve, those jobs don't run at all until they do.
5. When the person says they've approved, call `check_setup`. Don't check in a loop. If a schedule has an `error`, fix the cause and call `set_schedule` with the key.
6. Tell the person when each job starts next, and whether the workflow change still needs to be merged.

## Look after the key

`check_setup` shows the key once. Never commit it, print it in a log or put it in a workflow file. The schedules run without it. If you have nowhere safe to keep it, tell the person. You can propose a new setup next time, and they can revoke the old key at https://tockodile.com/app.
