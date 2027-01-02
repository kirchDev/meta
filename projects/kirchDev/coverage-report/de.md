# Coverage am Pull Request, aus den Reports der eigenen CI

Die GitHub Action coverage-report liest die Coverage-Dateien deiner Tests und zeigt Gesamt-, Patch- und Delta-Coverage in einem Kommentar am Pull Request.

## why

In einem Repository mit JavaScript und PHP entstehen zwei Coverage-Reports in verschiedenen Formaten. Die fertigen Actions, die vor der Entwicklung getestet wurden, lesen jeweils nur eine Formatfamilie. Keine davon berechnet, wie gut die geänderten Zeilen getestet sind.

coverage-report führt mehrere Reports zu einer Zahl zusammen und gleicht sie mit dem Diff des Pull Requests ab. Die Auswertung läuft im eigenen Workflow, ein externer Dienst ist nicht beteiligt.

## quickstart

```yaml
- uses: kirchDev/coverage-report@<version>
  with:
    reports: |
      coverage/lcov.info
      coverage.xml
    min-patch: '80'
```

Der Schritt fasst beide Reports zusammen. Er schlägt fehl, wenn weniger als 80 Prozent der geänderten Zeilen getestet sind.

## features

- **Vier Formate** — Die Action liest lcov, Cobertura, Clover und Istanbul. Das Format erkennt sie am Inhalt der Datei.
- **Mehrere Test-Suites** — Reports aus verschiedenen Sprachen ergeben eine gemeinsame Zahl. Eine Zeile, die zwei Suites abdecken, zählt einmal.
- **Patch-Coverage** — Ausgewertet werden nur Zeilen, die der Pull Request hinzufügt oder ändert.
- **Vergleich mit dem Zielbranch** — Der letzte Stand liegt in einem eigenen Branch des Repositories. Daraus berechnet die Action die Veränderung.
- **Kommentar und Check Run** — Der Kommentar wird bei jedem Lauf aktualisiert. Den Check Run kannst du in den Branch-Regeln als Pflichtprüfung eintragen.
- **Mindestwerte** — Für die Gesamt- und die Patch-Coverage lässt sich je eine Untergrenze festlegen. Ohne Untergrenze bleibt der Check neutral.

## scope

Die Coverage-Dateien erzeugt weiterhin deine Test-Suite. Eine Weboberfläche oder Auswertungen über mehrere Repositories, wie Codecov sie bietet, gibt es nicht.

## install

Die Action braucht keine Installation, aber diese Berechtigungen im Workflow. Setze im Schnellstart für <version> ein Release-Tag ein.

```yaml
permissions:
  contents: write # Branch mit dem Vergleichswert
  pull-requests: write # Kommentar
  checks: write # Check Run
```

Für die Auswertung auf dem eigenen Rechner gibt es dieselben Funktionen ohne den GitHub-Teil als Kommandozeilenwerkzeug.

```pnpm
pnpm add -D @kirchdev/coverage-report
```

```npm
npm install -D @kirchdev/coverage-report
```

```yarn
yarn add -D @kirchdev/coverage-report
```

```bun
bun add -D @kirchdev/coverage-report
```
