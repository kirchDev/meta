# Vorlage für neue Repositories, unabhängig von der Sprache

scaffold richtet in einem neuen Repository Linting, Commit-Hooks, CI, Sicherheitsprüfungen und Releases ein. Der Projektcode kann in PHP, Go, Rust, Vue oder einer anderen Sprache geschrieben sein.

## why

Jedes neue Repository braucht am Anfang dieselbe Grundausstattung. Wer sie von Hand zusammenstellt, landet mit der Zeit bei unterschiedlichen Prüfungen und Einstellungen in jedem Projekt.

scaffold ist ein Template-Repository auf GitHub. Neue Projekte starten damit auf demselben Stand, und du kannst direkt mit dem eigentlichen Code beginnen.

## quickstart

```bash
gh repo create my-new-repo --template TitusKirch/scaffold
```

Alternativ klickst du auf GitHub auf „Use this template“. Das README listet auf, welche Platzhalter du danach ersetzt.

## features

- **Linting und Formatierung** — oxlint und oxfmt laufen über einen gemeinsamen Befehl, lokal und in der CI.
- **Commit-Hooks** — lefthook prüft geänderte Dateien vor dem Commit, commitlint die Commit-Nachricht nach Conventional Commits.
- **Zentrale Workflows** — Die GitHub-Workflows für CI, CodeQL und Releases rufen gemeinsame Vorlagen auf. Korrekturen daran kommen als Pull Request von Dependabot an.
- **Abhängigkeiten** — Dependabot fasst kleinere Updates in einem Pull Request zusammen. Neue Hauptversionen kommen einzeln.
- **Releases** — bumpthis ermittelt Version und Changelog aus den Commits und bereitet das Release als Pull Request vor.
- **Coding-Agenten** — Enthalten sind eine AGENTS.md und Berechtigungen für Claude Code und Codex, die riskante Befehle sperren.

## scope

scaffold enthält keinen Anwendungscode und gibt kein Framework vor. Änderungen an der Vorlage selbst kommen in bestehenden Repositories nicht automatisch an. Du übernimmst sie dort bei Bedarf selbst.
