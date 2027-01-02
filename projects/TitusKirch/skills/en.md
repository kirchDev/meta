# Agent skills for Claude Code, Codex, Cursor and OpenCode

The collection describes recurring software development workflows as skills for coding agents, for example commits, pull requests, reviews and releases.

## why

A coding agent does not know a project's workflows by itself. What a commit should look like or how a release runs is therefore often written down in separate instructions in every repository. Over time these instructions diverge.

A skill is a folder with instructions in text form, plus templates and scripts. The agent reads it when the task calls for it. This way the same workflow applies in every project where the skill is installed.

## quickstart

```bash
npx skills add TitusKirch/skills --skill tldr
```

Choose your agent, then ask it to summarise its last answer. The tldr skill gives it a fixed outline for that.

## features

- **Commits and releases** — The agent splits changes into separate commits, opens pull requests and publishes releases. It follows the conventions of the repository.
- **Working on issues** — One agent implements an approved issue, and a second one reviews the result independently. This works for a single issue or a whole queue.
- **Maintenance** — Skills update dependencies, clean up old branches and evaluate GitHub security alerts.
- **Documentation** — The agent writes READMEs, documentation pages and architecture decisions in a fixed structure.
- **Settings per repository** — A configuration file sets, for example, the language, target branch and issue tracker. Without a file, defaults apply.

## scope

The skills follow my own conventions. The structure of READMEs and documentation is prescribed and can only be configured to a limited extent. If you work differently, you can copy and adapt individual skills.

## install

```pnpm
pnpm dlx skills add TitusKirch/skills
```

```npm
npx skills add TitusKirch/skills
```

```yarn
yarn dlx skills add TitusKirch/skills
```

```bun
bunx skills add TitusKirch/skills
```

During installation you choose the agent and the skills you want. Many of them also need tituskirch-skills-core, which holds shared scripts.
