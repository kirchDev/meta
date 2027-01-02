# Feste Ordnerstruktur für alle geklonten Repositories

forgemap legt jedes geklonte Repository unter <root>/<forge>/<namespace>/<repo> ab, ob von GitHub, GitLab, Gitea, Azure DevOps oder einem anderen Git-Server. Über den Namen findest du es von jedem Verzeichnis aus wieder.

## why

Ohne feste Struktur landet ein Klon in dem Verzeichnis, in dem du gerade arbeitest. Bei vielen Repositories ist dann schwer zu sehen, welche lokal vorhanden sind, welche noch ungepushte Commits enthalten und welche du löschen kannst.

forgemap leitet den Pfad aus Server, Eigentümer und Name ab. Dadurch kann es alle Repositories gemeinsam durchsuchen, aktualisieren und vor dem Löschen prüfen.

## quickstart

```console
$ forgemap clone kirchDev/laravel-pbac
✔ Cloned kirchDev/laravel-pbac → ~/projects/comGithub/kirchDev/laravel-pbac
```

Das Stammverzeichnis und der Ordnername je Server stehen in der Konfiguration. Es spielt keine Rolle, in welchem Verzeichnis du den Befehl ausführst.

## features

- **Suchen und Wechseln** — Mit forgemap cd und einem Teil des Namens wechselst du in ein Repository. Passen mehrere, erscheint eine Auswahl.
- **Verschiedene Schreibweisen** — Ein Repository lässt sich als Eigentümer und Name, als HTTPS-URL oder als SSH-Adresse angeben. Auch der Link zu einem GitLab-Issue führt zum richtigen Repository.
- **Status und Sync** — Für alle Repositories siehst du Branch, lokale Änderungen und den Abstand zum Remote. forgemap sync ruft die neuen Stände parallel ab.
- **Bestehende Ordner übernehmen** — Liegen deine Repositories bereits nach Server und Eigentümer sortiert, erstellt forgemap import daraus die Konfiguration.
- **Aufräumen mit Prüfung** — forgemap cleanup schlägt Repositories vor, in denen seit einem Jahr nichts passiert ist. Gelöscht wird standardmäßig nur, was keine lokalen Änderungen, ungepushten Commits oder Stashes enthält und auf dem Server noch vorhanden ist.
- **Worktrees** — forgemap wt legt für einen Branch ein eigenes Arbeitsverzeichnis an und wechselt zwischen den vorhandenen.

## scope

forgemap ersetzt weder gh noch glab. Es ruft beide auf, um Repositories zu klonen, anzulegen oder zu forken. Befehle für Issues, Merge Requests und Releases gibt es nicht. Beim Löschen entfernt forgemap nur den lokalen Klon.

## install

```brew
brew install kirchdev/tap/forgemap
```

```pnpm
pnpm add -g forgemap
```

```npm
npm install -g forgemap
```

```yarn
yarn global add forgemap
```

```bun
bun add -g forgemap
```

```cargo
cargo install --locked forgemap
```

Git muss installiert sein. Für GitHub brauchst du außerdem gh, für GitLab glab und für Gitea gt. Unter Windows (x64) funktioniert die Installation über npm oder Cargo.

```bash
forgemap config init
forgemap shell-init --install
```

Führe beide Befehle einmal in dem Verzeichnis aus, in dem deine Repositories liegen sollen. Der erste legt die Konfiguration an, der zweite richtet forgemap cd und die Tab-Vervollständigung in deiner Shell ein.
