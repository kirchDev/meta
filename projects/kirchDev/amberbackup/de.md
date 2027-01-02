# Backup für Git-Repositories samt Issues und Pull Requests

amberbackup soll Repositories von GitHub vollständig sichern. Dazu gehören neben der Git-Historie auch Issues, Pull Requests, Releases, Labels und Meilensteine.

## why

Ein git clone sichert den Code und die Historie. Issues, Kommentare zu Pull Requests und die Notizen zu Releases liegen nur bei GitHub. Wird ein Konto gesperrt oder eine Organisation gelöscht, sind sie nicht mehr erreichbar.

amberbackup soll diese Daten als JSON-Dateien neben einem Spiegel des Repositorys ablegen.

## scope

Das Projekt steht am Anfang. Es entsteht in Rust und soll auf zunder und forgemap aufbauen. Im Repository liegen bisher das Grundgerüst und einige Shell-Skripte, mit denen ich das Spiegeln von Repositories erprobt habe. Der Export von Issues und Pull Requests fehlt noch, und es gibt kein installierbares Paket.
