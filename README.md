<p align="center">
  <a href="https://tockodile.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/logo-on-dark.svg"><img src="assets/logo-on-light.svg" width="340" alt="Tockodile"></picture></a>
</p>

<h3 align="center">Start scheduled GitHub Actions on time, and hear about it if one doesn't run.</h3>

<p align="center">
  <a href="https://tockodile.com">Website</a> ·
  <a href="https://tockodile.com/agents">Set up with an agent</a> ·
  <a href="https://tockodile.com/llms.txt">Full guide</a> ·
  <a href="https://github.com/JacobDavidAlcock/tockodile-agents/issues">Report a problem</a>
</p>

GitHub's own schedule can start hours late, or skip a run. [Tockodile](https://tockodile.com) is a GitHub App that starts your workflows at the minute you set. **This repository lets your AI agent set it up for you.**

## Get started

**Claude Code**

```
/plugin install tockodile --marketplace JacobDavidAlcock/tockodile-agents
```

**Other agents, as a skill**

```sh
npx skills add JacobDavidAlcock/tockodile-agents
```

**Any MCP client:** add `https://tockodile.com/mcp` as a Streamable HTTP server. It needs no sign-in.

Then ask your agent:

> Use Tockodile to start this repository's scheduled workflows on time.

## How it works

<table>
  <tr>
    <td align="center" valign="bottom" width="33%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/setup-on-dark.svg"><img src="assets/setup-on-light.svg" height="150" alt="A crocodile with a wind-up key in its back"></picture></td>
    <td align="center" valign="bottom" width="33%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/start-on-dark.svg"><img src="assets/start-on-light.svg" height="150" alt="A crocodile leaping up to catch a play button"></picture></td>
    <td align="center" valign="bottom" width="33%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/alert-on-dark.svg"><img src="assets/alert-on-light.svg" height="150" alt="A crocodile with a warning tag on its tail and its mouth open"></picture></td>
  </tr>
  <tr>
    <td valign="top"><b>1. Your agent proposes, you approve</b><br>It reads your workflow files and sends you a link. Nothing is scheduled until you say yes.</td>
    <td valign="top"><b>2. Jobs start on time</b><br>They still run in GitHub Actions. If GitHub is down, Tockodile keeps trying for about half an hour.</td>
    <td valign="top"><b>3. You hear about problems</b><br>Slack or Discord gets a message if a job doesn't start, gets stuck or fails.</td>
  </tr>
</table>

The change to each workflow is small ([full example](examples/nightly.yml)):

```diff
 on:
-  schedule:
-    - cron: "0 2 * * *"
+  workflow_dispatch:
```

## Before you install

- **It asks for Actions, not your files.** GitHub's Actions permission also covers logs and artifacts, which can include code. Tockodile only starts runs and checks how they went. It reads your email address too. [What it can access](https://github.com/JacobDavidAlcock/tockodile#what-it-can-access).
- **GitHub's runners can still queue.** Tockodile sends the start request on time, but can't promise when a runner picks it up.
- **It's free at the moment.** Team pricing will come later. Your own projects stay free.
- **You may not need it.** If your schedules already run on time, keep GitHub's. [When to use it](https://tockodile.com/when-to-use).

## What's open source

The skill, plugin and examples here are under the [MIT licence](LICENSE). The service itself is in [its own repository](https://github.com/JacobDavidAlcock/tockodile), under the AGPL-3.0, and you can host your own copy. The name, logo and crocodiles aren't covered by the licence.

Improvements are welcome, even to a single sentence. See [CONTRIBUTING.md](CONTRIBUTING.md).

<br>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/long-on-dark.svg"><img src="assets/long-on-light.svg" width="100%" alt="A very long crocodile with a clock for an eye"></picture>
</p>
