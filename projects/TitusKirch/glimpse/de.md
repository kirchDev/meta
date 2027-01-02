# Desktop-Client für Git mit Unterstützung für WSL

glimpse zeigt Branches, Verlauf und Diffs eines Repositorys und deckt die tägliche Arbeit mit Git ab. Die Anwendung nutzt dafür das Git, das auf deinem Rechner installiert ist.

## why

Manche Git-Oberflächen bringen eine eigene Git-Implementierung mit. Hooks, Signaturen oder Anmeldedaten können sich dort anders verhalten als im Terminal. Unter Windows kommt hinzu, dass Repositories oft in WSL liegen und mit dem Git der jeweiligen Distribution bearbeitet werden sollen.

glimpse ruft das installierte Git auf und liest dessen Ausgabe. Deine Konfiguration, Hooks und Anmeldedaten gelten damit unverändert. Zugangsdaten speichert glimpse nicht.

## features

- **WSL** — Für ein Repository unter \\wsl$ verwendet glimpse automatisch das Git der passenden Distribution, für Windows-Pfade das Git von Windows.
- **Graph und Verlauf** — Der Graph zeigt alle Branches. Commits lassen sich nach Nachricht oder geändertem Inhalt durchsuchen, und glimpse prüft ihre Signaturen.
- **Diffs** — Änderungen siehst du nebeneinander, untereinander oder in der ganzen Datei, mit Syntaxhervorhebung und auch für Bilder. Blame und der Verlauf einzelner Dateien sind ebenfalls verfügbar.
- **Stagen und Konflikte** — Du kannst ganze Dateien, Abschnitte oder einzelne Zeilen stagen. Konflikte löst du Abschnitt für Abschnitt in einem Drei-Wege-Editor.
- **Changelists** — Offene Änderungen lassen sich in benannte Gruppen aufteilen und einzeln committen.
- **Rebase und Wiederherstellung** — glimpse unterstützt interaktives Rebase, Bisect, Worktrees und Submodule. Über das Reflog holst du verlorene Stände zurück.
- **Kommandozeile** — Die meisten Funktionen gibt es auch als Befehl mit JSON-Ausgabe, etwa für Skripte und Coding-Agenten.

## scope

glimpse ist ein Client für Git und nicht für GitHub oder GitLab. Mit dem Server kommuniziert es nur über Git-Befehle wie fetch, pull und push. Pull Requests und Issues bearbeitest du weiterhin im Browser.

## install

Lade die Datei für dein System herunter und installiere sie. Neue Versionen spielt glimpse danach über den eingebauten Updater ein. Die Windows-Version ist noch nicht signiert, deshalb kann beim ersten Start eine Warnung von SmartScreen erscheinen.
