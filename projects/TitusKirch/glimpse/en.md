# Desktop client for Git with support for WSL

glimpse shows the branches, history and diffs of a repository and covers everyday work with Git. The application uses the Git installed on your machine.

## why

Some Git interfaces ship their own Git implementation. Hooks, signing or credentials can behave differently there than in the terminal. On Windows, repositories also often live in WSL and should be handled with the Git of that distribution.

glimpse calls the installed Git and reads its output. Your configuration, hooks and credentials apply unchanged. glimpse does not store any credentials.

## features

- **WSL** — For a repository under \\wsl$, glimpse automatically uses the Git of the matching distribution, and for Windows paths the Git of Windows.
- **Graph and history** — The graph shows all branches. You can search commits by message or changed content, and glimpse verifies their signatures.
- **Diffs** — View changes side by side, unified or in the whole file, with syntax highlighting and for images too. Blame and the history of single files are also available.
- **Staging and conflicts** — You can stage whole files, hunks or single lines. You resolve conflicts region by region in a three-way editor.
- **Changelists** — Pending changes can be split into named groups and committed one group at a time.
- **Rebase and recovery** — glimpse supports interactive rebase, bisect, worktrees and submodules. The reflog lets you bring back lost states.
- **Command line** — Most functions are also available as commands with JSON output, for example for scripts and coding agents.

## scope

glimpse is a client for Git, not for GitHub or GitLab. It only talks to the server through Git commands such as fetch, pull and push. You still handle pull requests and issues in the browser.

## install

Download the file for your system and install it. After that, glimpse installs new versions through the built-in updater. The Windows version is not signed yet, so SmartScreen may show a warning on first launch.
