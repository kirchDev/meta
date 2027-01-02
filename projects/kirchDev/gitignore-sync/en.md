# Maintain a .gitignore from templates and keep it current

gitignore-sync writes the right entries for Node, Rust, VS Code and many other stacks into a marked region of the .gitignore. Your own rules sit below it and are kept.

## why

A .gitignore often starts as a copied template and is then extended by hand. When the template changes later, none of that reaches the repository. After a while you also cannot tell which lines came from the template and which were added by someone on the team.

gitignore-sync separates the two. The marked region states which stacks the repository uses, and the tool generates the entries from that. After an update, one command brings the region up to date.

## quickstart

```bash
gitignore-sync init   # detect stacks and create the region
gitignore-sync sync   # update the region
gitignore-sync check  # check it in CI
```

Only init looks for stacks, and it asks before writing. Adding a package.json later does not change the .gitignore.

## features

- **More than 300 stacks** — The templates for languages, frameworks, editors and operating systems are included in the program. Most of them come from github/gitignore.
- **Your own lines are kept** — If one of your rules ends up in the marked region by mistake, sync moves it below. It only removes lines the region already contains verbatim, and duplicate entries.
- **Conflict reports** — gitignore-sync reports different spellings such as .idea and .idea/ as well as rules that disable an exception. The decision is left to you.
- **Check in CI** — check exits with an error code when the marked region is out of date. There is also a GitHub Action for it.

## scope

gitignore-sync only edits the .gitignore. Files that Git already tracks stay tracked even with a matching entry. You cannot plug in templates of your own. Your own rules belong below the marked region.

## install

```brew
brew install kirchdev/tap/gitignore-sync
```

```script
curl -fsSL https://raw.githubusercontent.com/kirchDev/gitignore-sync/main/install.sh | sh
```

```pnpm
pnpm add -g @kirchdev/gitignore-sync
```

```npm
npm install -g @kirchdev/gitignore-sync
```

```yarn
yarn global add @kirchdev/gitignore-sync
```

```bun
bun add -g @kirchdev/gitignore-sync
```

```cargo
cargo install --locked gitignore-sync
```

gitignore-sync runs on Linux and macOS. There is no Windows version. The install script verifies the signature of the download and needs minisign or gh for that.
