# UltraTerm Subagent Protocol

Give every file one writer. Verify every handoff. Coordinate parallel AI agents with a single plain-text skill under 9.3 KB.

**It needs no runtime and works with any agent that can start other agents and read a skill.**

[Website](https://paretocybernetics.com/projects/usap/) · [Read the skill](SKILL.md) · [Guide](docs/guide.md) · [Releases](https://github.com/michael-berardi/ultraterm-subagent-protocol/releases) · [Changelog](CHANGELOG.md)

## Why USAP

Parallel agents can overwrite each other's files and report work they never did. USAP sets the rules against both:

- **One writer per file.** Parallel reads are free; parallel writes need separate files.
- **Done means verified.** The main agent inspects every changed file and runs the checks.
- **Delegate only when it pays.** Small or tightly linked work stays with the main agent.
- **The right model for each part.** Each part goes to the cheapest model that can do it reliably.
- **A clear brief.** Every helper gets its target, its change, its limits and what counts as finished.

## Install

On macOS and Linux:

```sh
curl -fsSL https://github.com/michael-berardi/ultraterm-subagent-protocol/releases/latest/download/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://github.com/michael-berardi/ultraterm-subagent-protocol/releases/latest/download/install.ps1 | iex
```

This puts the skill in `~/.config/agents/skills`. If your agent keeps skills elsewhere, see [other ways to install](docs/guide.md#install). Run the same line again to update.

## First use

Say this at the start of a larger task:

```text
Use the UltraTerm Subagent Protocol for this task.
```

The agent first decides whether delegating will get a correct result sooner. If so, it splits the work, briefs each helper and checks what comes back. The guide shows [a full example briefing](docs/guide.md#quick-start).

## What you can do

- Run independent parts at once, sized to what your machine and provider can carry.
- Chain parts, such as an author and then a reviewer, where your agent app supports it.
- Give writers separate git worktrees where your agent app supports them. Nothing is pushed automatically.
- Set time and turn limits, and resume only the unfinished tasks after a failure.
- Map the rules onto [UltraTerm](references/ultraterm.md) or [OMP](references/omp.md).

## Limits

- USAP is text. It guides the agent but cannot enforce rules at run time.
- It does not sandbox helpers. A helper with shell access can reach other files. See [Security](SECURITY.md).
- Worktrees, chaining and failover depend on the app running your agent.

## Privacy

- The skill is plain text. It makes no network calls and has no telemetry.
- The optional `update.py` checks for updates anonymously, at most daily (`USAP_NO_UPDATE_CHECK=1` disables it).
- Stored locally: only the skill folder and update cache. Your agent still sends prompts to its model provider.
- To remove it, delete the skill folder and cache. Full details: [PRIVACY.md](PRIVACY.md).

## License

[MIT](LICENSE). See [Updates](docs/updates.md) and [Contributing](CONTRIBUTING.md). USAP is part of [Pareto Cybernetics](https://paretocybernetics.com/projects/usap/).
