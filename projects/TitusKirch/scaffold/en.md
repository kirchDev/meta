# Template for new repositories, independent of the language

scaffold sets up linting, commit hooks, CI, security checks and releases in a new repository. The project code can be written in PHP, Go, Rust, Vue or any other language.

## why

Every new repository needs the same basic setup at the start. If you assemble it by hand, you end up with different checks and settings in every project over time.

scaffold is a template repository on GitHub. New projects start from the same state with it, and you can begin with the actual code right away.

## quickstart

```bash
gh repo create my-new-repo --template TitusKirch/scaffold
```

Or click "Use this template" on GitHub. The README lists the placeholders to replace afterwards.

## features

- **Linting and formatting** — oxlint and oxfmt run through one shared command, locally and in CI.
- **Commit hooks** — lefthook checks changed files before the commit, and commitlint checks the commit message against Conventional Commits.
- **Central workflows** — The GitHub workflows for CI, CodeQL and releases call shared templates. Fixes to them arrive as a pull request from Dependabot.
- **Dependencies** — Dependabot groups smaller updates into one pull request. New major versions arrive separately.
- **Releases** — bumpthis derives the version and changelog from the commits and prepares the release as a pull request.
- **Coding agents** — An AGENTS.md is included, along with permissions for Claude Code and Codex that block risky commands.

## scope

scaffold contains no application code and does not prescribe a framework. Changes to the template itself do not reach existing repositories automatically. You bring them in yourself when needed.
