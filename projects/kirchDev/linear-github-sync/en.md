# An addition to the sync between Linear and GitHub

linear-github-sync transfers information that the built-in sync between Linear and GitHub leaves out, such as the priority of an issue. The service runs as a Cloudflare Worker.

## why

Linear can sync issues and labels with GitHub. In Linear, however, the priority is a field of its own that has no counterpart on GitHub. If several repositories sync with the same Linear team, you also cannot see there which repository an issue comes from.

The Worker adds this information as labels. It checks an issue on every change in Linear and writes only what differs on one of the two sides.

## features

- **Priority** — The priority set in Linear appears on GitHub as a label. If a new GitHub issue already has such a label, Linear takes over the value.
- **Origin** — Synced issues get a label in Linear with the name of their repository.
- **Coding agent status** — Coding agents mark their progress with labels. The Worker sets the matching status in Linear and copies the label to open pull requests.
- **Triage** — When an issue is triaged on GitHub, it leaves triage in Linear as well.
- **Regular reconciliation** — The Worker processes changes immediately through a webhook. Every five minutes it catches up on events that were lost along the way.

## scope

Linear's GitHub integration still transfers the issues themselves. The Worker uses the links it creates and does not create any of its own.
