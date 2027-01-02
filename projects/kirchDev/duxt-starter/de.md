# Startvorlage für eine Dokumentation mit duxt

duxt-starter ist ein kleines Nuxt-Projekt, in dem duxt bereits eingerichtet ist. Die Vorlage wird inzwischen im Repository von duxt unter starters/default gepflegt.

## why

duxt erweitert ein bestehendes Nuxt-Projekt. Für eine neue Dokumentation brauchst du deshalb zuerst ein Projekt, die passende Konfiguration und eine erste Seite. Die Vorlage bringt alles drei mit.

Im Repository von duxt wird sie in der CI mitgebaut und mit jedem Release aktualisiert. Das frühere eigene Repository ist deshalb archiviert.

## quickstart

```bash
npm create nuxt@latest my-docs -- -t gh:kirchDev/duxt/starters/default
cd my-docs
pnpm dev
```

Öffne die Adresse, die Nuxt ausgibt, und bearbeite die Dateien im Verzeichnis docs.

## features

- **Erste Seiten** — Eine Startseite und ein Einstiegskapitel sind angelegt und verlinkt.
- **Navigation** — Neue Markdown-Dateien in docs erscheinen in der Navigation der Dokumentation.
- **Konfiguration** — Den Titel der Website und die Links der Kopfzeile änderst du in app/app.config.ts.

## scope

Die Vorlage enthält nur das Grundgerüst. Theme, Suche und alle weiteren Funktionen kommen aus duxt und sind dort dokumentiert.
