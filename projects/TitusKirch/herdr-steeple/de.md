# Rechner und Coding-Agenten in Herdr im Blick behalten

Steeple zeigt in Herdr, welcher Agent auf eine Antwort wartet, wie stark die verbundenen Rechner ausgelastet sind und ob das Kontingent für Claude und Codex bis zum nächsten Reset reicht.

## why

Wer mehrere Agenten in verschiedenen Terminals laufen lässt, sieht eine Rückfrage oft erst beim Wechsel in den betreffenden Tab. Steeple sammelt Fragen und Freigaben in einem gemeinsamen Posteingang. Dort lassen sie sich direkt beantworten.

## quickstart

```bash
herdr-app do layout.switch --name steeple
```

Nach der Installation wechselt Herdr damit zu Steeple. Mit Strg+Umschalt+L kommst du zum bisherigen Layout zurück.

## features

- **Posteingang** — Zeigt auch die Rückfragen von Unteragenten und den Anfang der Ergebnisse abgeschlossener Aufgaben.
- **Auslastung** — Für jeden Linux-Rechner siehst du CPU, Arbeitsspeicher und Plattenplatz. Der Verlauf der letzten Stunde ist sofort verfügbar, mit sysstat reicht er bis zu 30 Tage zurück.
- **Verbrauch** — Die Prognose zeigt, ob du beim aktuellen Tempo vor dem nächsten Reset an ein Limit stößt.

## scope

Unter WSL beziehen sich die Messwerte auf die Linux-Umgebung. Für die Anzeige des Claude-Kontingents richtest du einmalig über Show limits die Statuszeile von Claude Code ein.

## install

Herdr muss bereits installiert sein. Kopiere das Layout und die Erweiterungen in sein Konfigurationsverzeichnis.

```bash
git clone https://github.com/TitusKirch/herdr-steeple
cp -r herdr-steeple/layouts herdr-steeple/mods ~/.config/herdr-app/
```
