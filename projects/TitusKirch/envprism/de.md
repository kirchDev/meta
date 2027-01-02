# Alle .env-Dateien eines Projekts im Terminal vergleichen

envprism zeigt die .env-Dateien eines Projekts nebeneinander in einer Tabelle. Du siehst, wo eine Variable fehlt oder abweicht, und kannst die Werte direkt dort ändern.

## why

Viele Projekte haben mehrere .env-Dateien, etwa .env, .env.example, .env.staging und .env.production. Ein normales Diff vergleicht nur zwei davon. Fehlt eine neue Variable in einer der anderen Dateien, fällt das oft erst nach dem Deployment auf.

envprism stellt jede Datei als Spalte und jede Variable als Zeile dar. So lassen sich alle Umgebungen auf einmal prüfen.

## quickstart

```bash
bunx envprism
```

Der Befehl öffnet alle .env-Dateien aus dem aktuellen Verzeichnis. Eine Konfiguration ist dafür nicht nötig.

## features

- **Markierte Unterschiede** — Symbole kennzeichnen abweichende Werte, fehlende und zusätzliche Variablen sowie Platzhalter wie CHANGEME oder TODO.
- **Bearbeiten in der Tabelle** — Du kannst Variablen ändern, hinzufügen und löschen oder einen Wert in alle Dateien übernehmen.
- **Dateien bleiben lesbar** — Beim Speichern schreibt envprism nur die geänderten Variablen neu. Kommentare, Leerzeilen, Reihenfolge und Anführungszeichen bleiben erhalten.
- **Verdeckte Geheimnisse** — Werte von Variablen, deren Name auf ein Token, Secret oder Passwort hindeutet, werden maskiert angezeigt.
- **Gruppen und Filter** — Variablen lassen sich nach Abschnitt oder Präfix gruppieren und nach Namen filtern. Auf Wunsch siehst du nur die Abweichungen.
- **Prüfung in der CI** — envprism diff gibt die Unterschiede als Text oder JSON aus. Mit --check beendet sich der Befehl bei Abweichungen mit einem Fehlercode.

## scope

envprism bearbeitet lokale .env-Dateien und ist kein Secret-Manager. Die Maskierung betrifft nur die Anzeige, in den Dateien stehen die Werte weiterhin im Klartext.

## install

```bun
bun add -g envprism
```

Vorausgesetzt wird Bun ab Version 1.3.14. Unter Node läuft envprism nicht.
