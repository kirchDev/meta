# Meine Shell auf Workstation und Laptop

Mit chezmoi halte ich Zsh, den Starship-Prompt und meine Kommandozeilenwerkzeuge auf beiden Rechnern auf demselben Stand. Einstellungen für ein einzelnes Gerät bleiben lokal.

## why

Ein Alias, den ich am Schreibtisch ergänze, fehlt mir unterwegs auf dem Laptop. Mit den Dotfiles kann ich die Änderung einmal einchecken und auf dem anderen Rechner vor dem Übernehmen prüfen.

## quickstart

```bash
chezmoi init TitusKirch
chezmoi diff
```

Bei einer frischen Einrichtung mit installiertem chezmoi zeigt der Vergleich, welche Dateien sich im Home-Verzeichnis ändern würden.

## features

- **Prompt** — Starship zeigt Host, Pfad, Git-Status, die aktive Node- oder PHP-Version und die Laufzeit des letzten Befehls.
- **Werkzeuge** — mise verwaltet unter anderem Node, pnpm, fzf, zoxide und die kirchDev-CLIs.
- **Lokale Anpassungen** — Zsh liest gerätespezifische Werte aus ~/.config/shell/local.sh. Die Datei bleibt außerhalb des Repositorys.

## scope

Das ist meine persönliche Konfiguration. Ein chezmoi apply ersetzt unter anderem ~/.zshrc und ~/.zprofile. Wer nur den Prompt oder einzelne Aliase übernehmen möchte, kann die jeweiligen Dateien separat kopieren.
