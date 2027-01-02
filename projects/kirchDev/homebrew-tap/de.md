# kirchDev-Werkzeuge mit Homebrew installieren

Der Tap liefert fertige Programme für macOS und Linux. Homebrew wählt für bumpthis, forgemap und gitignore-sync die passende Variante für Intel oder ARM aus.

## why

Wer mehrere Kommandozeilenwerkzeuge nutzt, möchte sie zusammen mit den anderen Paketen aktualisieren. Über den Tap lassen sich die Programme mit brew installieren und auf dem üblichen Weg aktuell halten.

## quickstart

```bash
brew install kirchdev/tap/bumpthis
bumpthis --version
```

Der vollständige Name gibt Homebrew den Tap und die gewünschte Formel an. Ein separater Aufruf von brew tap entfällt.

## features

Für jedes Werkzeug gibt es fertige Binärdateien für x86-64 und ARM64. Homebrew prüft den Download anhand der SHA-256-Prüfsumme in der Formel. Bei gitignore-sync steht zusätzlich der Kurzname gis zur Verfügung.

## install

Jedes Werkzeug hat eine eigene Formel. Du installierst nur die, die du brauchst.

```bash
brew install kirchdev/tap/bumpthis
brew install kirchdev/tap/forgemap
brew install kirchdev/tap/gitignore-sync
```

Auch Updates laufen einzeln.

```bash
brew update && brew upgrade kirchdev/tap/forgemap
```
