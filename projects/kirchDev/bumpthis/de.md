# Wissen, was du veröffentlichst

bumpthis liest Conventional Commits, sagt die nächste Version voraus, erklärt den Versionssprung und veröffentlicht das Release.

## why

Ein Bugfix und ein neues Feature sind seit dem letzten Release gelandet. Die Versionsnummer hängt jetzt davon ab, welche Regeln für die beiden Commits gelten und welche Pakete sie betreffen. Mit bumpthis lässt sich die Entscheidung schon vor dem nächsten CI-Lauf lokal prüfen.

## quickstart

```bash
bumpthis next
bumpthis explain
bumpthis changelog
```

Folgen auf den Tag v1.3.2 ein fix und ein feat, schlägt next mit den Standardregeln 1.4.0 vor. explain nennt das Feature als Grund, im Changelog stehen beide Änderungen.

## features

- **Vorschau** — Version und Release Notes lassen sich im lokalen Checkout ohne Zugang zur GitHub-API prüfen.
- **Monorepos** — Pakete bekommen eigene Versionen oder teilen sich eine Versionsreihe. Abhängigkeiten zwischen den Paketen fließen in die Planung ein.
- **Release-PR** — Versionsdateien, Lockdateien und Changelog lassen sich zusammen prüfen. Nach dem Merge kann bumpthis den Tag setzen und das Release veröffentlichen.
- **Für Coding-Agenten** — Über den MCP-Server können Agenten die Versionsentscheidung und die geplanten Änderungen abfragen. Die Werkzeuge lesen nur.

## install

Vorausgesetzt wird Git. Für die Installation genügt einer der folgenden Befehle.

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

Das Skript und Homebrew gibt es für Linux und macOS. Das Skript prüft die Herkunft des Downloads und braucht dafür cosign und jq.
