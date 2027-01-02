# Know what you're releasing

bumpthis reads Conventional Commits to predict the next version, explain the bump, and publish your release.

## why

A bug fix and a new feature have landed since the last release. The version now depends on the rules for those commits and the packages they affect. With bumpthis you can check the decision locally before the next CI run.

## quickstart

```bash
bumpthis next
bumpthis explain
bumpthis changelog
```

If a fix and a feat follow the v1.3.2 tag, next proposes 1.4.0 under the default rules. The explain command points to the feature, and the changelog includes both changes.

## features

- **Preview** — Check the version and release notes in a local checkout without access to the GitHub API.
- **Monorepos** — Give packages independent versions or a shared version line. The release plan accounts for dependencies between packages.
- **Release pull request** — Review version files, lockfiles and the changelog together. After the merge, bumpthis can tag the commit and publish the release.
- **Coding agents** — Agents can inspect the version decision and planned changes through the read-only MCP server.

## install

Git is required. Choose one of the following installation commands.

```brew
brew install kirchdev/tap/bumpthis
```

```script
curl -fsSL https://raw.githubusercontent.com/kirchDev/bumpthis/main/install.sh | sh
```

```npm
npm install -g bumpthis
```

```cargo
cargo install --locked bumpthis
```

The script and Homebrew work on Linux and macOS. The script verifies where the download comes from and needs cosign and jq for that.
