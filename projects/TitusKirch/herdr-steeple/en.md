# Keep track of machines and coding agents in Herdr

Steeple is a layout for Herdr, an app for coding agents. It shows which agents are waiting for an answer, how busy your machines are and whether your Claude and Codex quotas will last until the next reset.

## why

When agents run in separate terminals, a question can sit unanswered until you switch back to that tab. Steeple collects questions and permission requests in one inbox where you can answer them directly.

## quickstart

```bash
herdr-app do layout.switch --name steeple
```

After installation, this switches Herdr to Steeple. Press Ctrl+Shift+L to switch back to your previous layout.

## features

- **Inbox** — Also shows questions from subagents and the beginning of the results of completed tasks.
- **Resource usage** — Check CPU, memory and disk usage on each Linux machine. The last hour is available immediately, and sysstat extends the history to up to 30 days.
- **Forecast** — Steeple calculates whether you will hit a limit before the next reset at your current rate of use.
- **Sessions** — The history shows when you worked over the last 30 days and how much of your quota it used.

## scope

Steeple only reads CPU, memory and disk usage on Linux. On WSL the values cover the Linux environment. To display your Claude quota, click Show limits once to set up the Claude Code status line.

## install

Herdr has to be installed already. Copy the layout and extensions into its configuration directory.

```bash
git clone https://github.com/TitusKirch/herdr-steeple
cp -r herdr-steeple/layouts herdr-steeple/mods ~/.config/herdr-app/
```
