# Die .gitignore aus Vorlagen pflegen und aktuell halten

gitignore-sync schreibt die passenden Einträge für Node, Rust, VS Code und viele andere Stacks in einen markierten Bereich der .gitignore. Deine eigenen Regeln stehen darunter und bleiben erhalten.

## why

Eine .gitignore entsteht oft aus einer kopierten Vorlage und wird danach von Hand ergänzt. Ändert sich die Vorlage später, kommt davon nichts im Repository an. Nach einiger Zeit ist auch nicht mehr zu erkennen, welche Zeilen aus der Vorlage stammen und welche jemand aus dem Team hinzugefügt hat.

gitignore-sync trennt beides. Im markierten Bereich steht, welche Stacks das Repository verwendet, und daraus erzeugt das Werkzeug die Einträge. Nach einem Update bringt ein Befehl den Bereich auf den neuen Stand.

## quickstart

```bash
gitignore-sync init   # Stacks erkennen und Bereich anlegen
gitignore-sync sync   # Bereich aktualisieren
gitignore-sync check  # in der CI prüfen
```

Nur init sucht nach Stacks und fragt vor dem Schreiben nach. Kommt später eine package.json hinzu, ändert sich die .gitignore dadurch nicht.

## features

- **Über 300 Stacks** — Die Vorlagen für Sprachen, Frameworks, Editoren und Betriebssysteme sind im Programm enthalten. Die meisten davon stammen aus github/gitignore.
- **Eigene Zeilen bleiben erhalten** — Steht eine eigene Regel versehentlich im markierten Bereich, verschiebt sync sie darunter. Entfernt werden nur Zeilen, die der Bereich bereits exakt so enthält, und doppelte Einträge.
- **Hinweise auf Widersprüche** — gitignore-sync meldet unterschiedliche Schreibweisen wie .idea und .idea/ sowie Regeln, die eine Ausnahme unwirksam machen. Die Entscheidung überlässt es dir.
- **Prüfung in der CI** — check beendet sich mit einem Fehlercode, wenn der markierte Bereich nicht mehr aktuell ist. Dafür gibt es auch eine GitHub Action.

## scope

gitignore-sync bearbeitet nur die .gitignore. Dateien, die Git bereits versioniert, bleiben auch mit einem passenden Eintrag versioniert. Eigene Vorlagen lassen sich nicht einbinden. Eigene Regeln gehören unter den markierten Bereich.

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

gitignore-sync läuft unter Linux und macOS. Eine Windows-Version gibt es nicht. Das Installationsskript prüft die Signatur des Downloads und braucht dafür minisign oder gh.
