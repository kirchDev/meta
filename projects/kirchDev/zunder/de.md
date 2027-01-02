# Gemeinsames Rust-Framework für die kirchDev-CLIs

zunder übernimmt in Rust-CLIs die Verarbeitung von Argumenten, Ausgaben, Fehlern und Konfigurationsdateien. forgemap, bumpthis und gitignore-sync bauen darauf auf.

## why

Die drei Werkzeuge hatten für dieselben Aufgaben jeweils eigenen Code. Jedes las Konfigurationsdateien, lieferte JSON für Skripte und konnte sich aktualisieren. Mit der Zeit unterschieden sich die Exit-Codes und das JSON-Format, und eine Korrektur musste in jedem Projekt einzeln erfolgen.

Mit zunder liegt dieser Teil an einer Stelle. Ein Befehl gibt sein Ergebnis an das Framework zurück, und zunder wählt den Ausgabekanal und den Exit-Code. So kann ein Skript unterscheiden, ob eine Prüfung etwas gefunden hat oder ob die Prüfung selbst fehlgeschlagen ist.

## quickstart

```bash
git clone --branch dev https://github.com/kirchDev/zunder.git
cd zunder
cargo run --locked -p zunder --example demo -- count 'zwei Wörter'
```

Das Beispiel zählt die Wörter und gibt 2 aus. zunder liest die Argumente ein und schreibt das Ergebnis ins Terminal.

## features

- **Einheitliche Ausgabe** — Befehle liefern lesbaren Text oder JSON in einem versionierten Format. Für Funde und Fehler gibt es getrennte Exit-Codes.
- **Konfiguration** — zunder findet und lädt Einstellungen aus TOML, YAML oder JSON und erzeugt das passende JSON-Schema.
- **MCP-Server** — Ausgewählte Befehle lassen sich als Werkzeuge für Coding-Agenten bereitstellen.
- **Updates** — zunder erkennt, wie ein Werkzeug installiert wurde, und weist auf neue Versionen hin. Eigenständig installierte Programme können sich nach einer Prüfung des Downloads selbst ersetzen.

## scope

zunder ist auf die kirchDev-Werkzeuge zugeschnitten und steht noch vor Version 1.0. Die Schnittstelle kann sich zwischen den Versionen ändern. Auf crates.io gibt es nur die Bibliothek. Das Kommandozeilenwerkzeug zum Anlegen neuer Projekte baust du aus dem Repository.

## install

```bash
cargo add zunder
cargo add clap --features derive
```

Die Befehle eines Werkzeugs beschreibst du mit clap.
