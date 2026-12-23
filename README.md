# UltraTerm Subagent Protocol

The UltraTerm Subagent Protocol, or USAP, teaches your AI agent when to hand work to other agents and how to check what comes back.

[Website](https://paretocybernetics.com/projects/usap/) · [Read the skill](SKILL.md) · [Guide](docs/guide.md) · [Releases](https://github.com/michael-berardi/ultraterm-subagent-protocol/releases) · [Changelog](CHANGELOG.md)

Several agents can finish a job sooner, but they can also overwrite each other's files or report work they did not do. USAP is a short set of written rules against both. It works with any agent that can start other agents and read a skill.

## How it works

1. **Decide.** The main agent hands work over only if that gets a correct result sooner.
2. **Split.** Each helper gets its own part. A part that needs another one waits for it.
3. **Choose.** Each part goes to the cheapest model that can do it reliably.
4. **Brief.** Each helper is told what to change, which files are its own and how to know it is done.
5. **Check.** The main agent looks at every change and runs the tests. "Done" from a helper is not proof.

The main agent stays responsible for the plan and the final answer.

## Install

On macOS and Linux:

```sh
curl -fsSL https://github.com/michael-berardi/ultraterm-subagent-protocol/releases/latest/download/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://github.com/michael-berardi/ultraterm-subagent-protocol/releases/latest/download/install.ps1 | iex
```

This puts the skill in `~/.config/agents/skills`. If your agent keeps its skills somewhere else, see [other ways to install](docs/guide.md#install). Run the same line again to update.

## First use

Say this at the start of a larger task:

```text
Use the UltraTerm Subagent Protocol for this task.
```

The guide has an [example of a good briefing](docs/guide.md#quick-start).

## Good to know

USAP is text. It guides the agent but cannot force it to follow the rules, and it does not lock a helper out of other files. [Security](SECURITY.md)

## Privacy

- The skill is plain text. It makes no network calls and has no telemetry.
- The optional `update.py` can look for a new version, anonymous and at most daily.
- Set `USAP_NO_UPDATE_CHECK=1` to turn that off.
- Stored locally: the skill folder and, with the updater, a small file, a log and one backup.
- Your agent still sends prompts to its model provider. To remove it: [PRIVACY.md](PRIVACY.md)

## License

[MIT](LICENSE). See [Updates](docs/updates.md) and [Contributing](CONTRIBUTING.md). USAP is part of [Pareto Cybernetics](https://paretocybernetics.com/projects/usap/).
