# Agent-Skills für Claude Code, Codex, Cursor und OpenCode

Die Sammlung beschreibt wiederkehrende Abläufe der Softwareentwicklung als Skills für Coding-Agenten, zum Beispiel Commits, Pull Requests, Reviews und Releases.

## why

Ein Coding-Agent kennt die Abläufe eines Projekts nicht von selbst. Wie ein Commit aussehen soll oder wie ein Release abläuft, steht deshalb oft in jedem Repository in einer eigenen Anleitung. Mit der Zeit unterscheiden sich diese Anleitungen.

Ein Skill ist ein Ordner mit einer Anleitung im Textformat, ergänzt um Vorlagen und Skripte. Der Agent liest ihn, wenn die Aufgabe dazu passt. So gilt derselbe Ablauf in allen Projekten, in denen der Skill installiert ist.

## quickstart

```bash
npx skills add TitusKirch/skills --skill tldr
```

Wähle deinen Agenten aus und bitte ihn danach, seine letzte Antwort zusammenzufassen. Der Skill tldr gibt ihm dafür eine feste Gliederung vor.

## features

- **Commits und Releases** — Der Agent teilt Änderungen in einzelne Commits auf, öffnet Pull Requests und veröffentlicht Releases. Er richtet sich dabei nach den Konventionen des Repositorys.
- **Issues bearbeiten lassen** — Ein Agent setzt ein freigegebenes Issue um, ein zweiter prüft das Ergebnis unabhängig davon. Das geht einzeln oder für eine ganze Warteschlange.
- **Pflege** — Skills aktualisieren Abhängigkeiten, räumen alte Branches auf und werten Sicherheitsmeldungen von GitHub aus.
- **Dokumentation** — Der Agent schreibt READMEs, Dokumentationsseiten und Architekturentscheidungen nach einer festen Struktur.
- **Einstellungen je Repository** — In einer Konfigurationsdatei legst du zum Beispiel Sprache, Ziel-Branch und Issue-Tracker fest. Ohne Datei gelten Standardwerte.

## scope

Die Skills folgen meinen eigenen Konventionen. Der Aufbau von READMEs und Dokumentation ist vorgegeben und lässt sich nur begrenzt einstellen. Wenn du anders arbeitest, kannst du einzelne Skills kopieren und anpassen.

## install

```pnpm
pnpm dlx skills add TitusKirch/skills
```

```npm
npx skills add TitusKirch/skills
```

```yarn
yarn dlx skills add TitusKirch/skills
```

```bun
bunx skills add TitusKirch/skills
```

Bei der Installation wählst du den Agenten und die gewünschten Skills aus. Viele davon brauchen zusätzlich tituskirch-skills-core mit gemeinsamen Skripten.
