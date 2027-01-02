# Rechner und Coding-Agenten in Herdr im Blick behalten

Steeple ist ein Layout für Herdr, eine App für Coding-Agenten. Es zeigt, welcher Agent auf eine Antwort wartet, wie ausgelastet deine Rechner sind und ob das Kontingent für Claude und Codex bis zum nächsten Reset reicht.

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
- **Prognose** — Steeple berechnet, ob du beim aktuellen Tempo vor dem nächsten Reset an ein Limit stößt.
- **Sitzungen** — Der Verlauf zeigt für die letzten 30 Tage, wann du gearbeitet hast und wie viel vom Kontingent dabei verbraucht wurde.

## scope

CPU, Arbeitsspeicher und Plattenplatz liest Steeple nur unter Linux aus. Unter WSL beziehen sich die Werte auf die Linux-Umgebung. Für die Anzeige des Claude-Kontingents richtest du einmalig über Show limits die Statuszeile von Claude Code ein.

## install

Herdr muss bereits installiert sein. Kopiere das Layout und die Erweiterungen in sein Konfigurationsverzeichnis.

```bash
git clone https://github.com/TitusKirch/herdr-steeple
cp -r herdr-steeple/layouts herdr-steeple/mods ~/.config/herdr-app/
```
