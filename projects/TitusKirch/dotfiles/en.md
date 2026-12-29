# My shell on the workstation and laptop

I use chezmoi to keep Zsh, the Starship prompt and my command-line tools in sync across both machines. Settings that belong to one device stay local.

## why

An alias I add at my desk is missing when I reach for it on the laptop. With these dotfiles I can commit the change once and review it on the other machine before applying it.

## quickstart

```bash
chezmoi init TitusKirch
chezmoi diff
```

On a fresh setup with chezmoi installed, the diff shows which files would change in the home directory.

## features

- **Prompt** — Starship shows the host, path, Git status, active Node or PHP version and the duration of the last command.
- **Tools** — mise manages Node, pnpm, fzf, zoxide and the kirchDev CLIs among other tools.
- **Local settings** — Zsh reads machine-specific values from ~/.config/shell/local.sh. That file stays outside the repository.

## scope

These are my personal settings. Running chezmoi apply replaces files including ~/.zshrc and ~/.zprofile. If you only want the prompt or a few aliases, you can copy those files individually.
