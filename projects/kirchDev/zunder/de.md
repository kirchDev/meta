# Gemeinsames Rust-Framework für die kirchDev-CLIs

zunder bündelt die Verarbeitung von Argumenten, Ausgaben und Fehlern für Rust-CLIs. Damit sollen sich forgemap, bumpthis und gitignore-sync im Terminal und in Skripten einheitlich verhalten.

## why

Für die drei Werkzeuge ist dieselbe Arbeit mehrfach angefallen. Jedes liest Konfigurationsdateien, liefert JSON für Skripte und muss sich aktualisieren können. Ändert sich etwa die Struktur einer Fehlermeldung, müssen bisher drei Implementierungen nachziehen.

Ein Befehl gibt sein Ergebnis an zunder zurück. Das Framework wählt den Ausgabekanal und den Exit-Code. So kann ein Skript unterscheiden, ob eine Prüfung etwas gefunden hat oder ob die Prüfung selbst fehlgeschlagen ist.

## quickstart

```bash
git clone --branch dev https://github.com/kirchDev/zunder.git
cd zunder
cargo run --locked --example demo -- count 'zwei Wörter'
```

Das Beispiel zählt die Wörter und gibt 2 aus. zunder liest die Argumente ein und schreibt das Ergebnis ins Terminal.

## scope

Das Beispiel liegt auf dem Entwicklungsbranch dev. Die Bibliothek gibt es auf crates.io, das Kommandozeilenwerkzeug auf npm ist noch nicht veröffentlicht.
