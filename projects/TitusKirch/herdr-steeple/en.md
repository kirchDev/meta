# Keep track of machines and coding agents in Herdr

Steeple shows you which agents are waiting for an answer, how busy your connected machines are and whether your Claude and Codex quotas will last until the next reset.

## why

When agents run in separate terminals, a question can sit unanswered until you switch back to that tab. Steeple collects questions and permission requests in one inbox where you can answer them directly.

## quickstart

```bash
herdr-app do layout.switch --name steeple
```

After installation, this switches Herdr to Steeple. Press Ctrl+Shift+L to switch back to your previous layout.

## features

- **Inbox** — See questions from subagents and the first few lines of results from completed tasks.
- **Resource usage** — Check CPU, memory and disk usage on each Linux machine. The last hour is available immediately, and sysstat extends the history to 30 days.
- **Forecast** — See whether you will hit a limit before the next reset at your current rate of use.

## scope

On WSL the readings cover the Linux environment. To display your Claude quota, click Show limits once to set up the Claude Code status line.

## install

With Herdr installed, copy the layout and extensions into its configuration directory.

```bash
git clone https://github.com/TitusKirch/herdr-steeple
cp -r herdr-steeple/layouts herdr-steeple/mods ~/.config/herdr-app/
```
