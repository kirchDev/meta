# One fixed folder layout for every repository you clone

forgemap puts every repository you clone at <root>/<forge>/<namespace>/<repo>, whether it comes from GitHub, GitLab, Gitea, Azure DevOps or another Git server. You can find it again by name from any directory.

## why

Without a fixed layout, a clone ends up in whichever directory you happen to be working in. With many repositories it becomes hard to see which ones you have locally, which still hold unpushed commits and which you can delete.

forgemap derives the path from the server, owner and name. This lets it search and update all repositories together and check them before deleting any.

## quickstart

```console
$ forgemap clone kirchDev/laravel-pbac
✔ Cloned kirchDev/laravel-pbac → ~/projects/comGithub/kirchDev/laravel-pbac
```

The root directory and the folder name for each server come from the configuration. It does not matter which directory you run the command in.

## features

- **Search and switch** — Run forgemap cd with part of a name to change into a repository. If several match, you get a list to choose from.
- **Different notations** — Name a repository by owner and name, by HTTPS URL or by SSH address. Even the link to a GitLab issue leads to the right repository.
- **Status and sync** — See the branch, local changes and distance to the remote for every repository. forgemap sync fetches the latest state of all of them in parallel.
- **Adopt existing folders** — If your repositories are already sorted by server and owner, forgemap import creates the configuration from them.
- **Cleanup with checks** — forgemap cleanup suggests repositories that have been idle for a year. By default it only deletes those that have no local changes, unpushed commits or stashes and still exist on the server.
- **Worktrees** — forgemap wt creates a separate working directory for a branch and switches between the existing ones.

## scope

forgemap does not replace gh or glab. It calls both to clone, create or fork repositories. There are no commands for issues, merge requests or releases. Deleting a repository with forgemap only removes the local clone.

## install

```brew
brew install kirchdev/tap/forgemap
```

```pnpm
pnpm add -g forgemap
```

```npm
npm install -g forgemap
```

```yarn
yarn global add forgemap
```

```bun
bun add -g forgemap
```

```cargo
cargo install --locked forgemap
```

Git has to be installed. You also need gh for GitHub, glab for GitLab and gt for Gitea. On Windows (x64) you can install it through npm or Cargo.

```bash
forgemap config init
forgemap shell-init --install
```

Run both commands once in the directory that should hold your repositories. The first creates the configuration, the second sets up forgemap cd and tab completion in your shell.
