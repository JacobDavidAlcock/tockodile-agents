# Contributing

Small fixes are welcome: open a pull request, with no need to ask first. For anything bigger, [open an issue](https://github.com/JacobDavidAlcock/tockodile-agents/issues/new/choose) so we can agree on it before you spend time.

You can edit any file on GitHub with the pencil button. There's nothing to install or build.

| To change | Edit |
|---|---|
| What agents do | `plugins/tockodile/skills/schedule-github-actions/SKILL.md` |
| The Claude Code plugin | `plugins/tockodile/` and `.claude-plugin/` |
| Example workflows | `examples/` |

To try a change to the skill or plugin in Claude Code, from a clone of this repository:

```sh
claude plugin validate .
claude --plugin-dir plugins/tockodile
```

The skill, plugin files and `server.json` are also used on tockodile.com. After we merge your change, we copy it there. Leave `.github/shared-files.json` alone: it keeps track of that.

By contributing, you agree that your change is under the [MIT licence](LICENSE).
