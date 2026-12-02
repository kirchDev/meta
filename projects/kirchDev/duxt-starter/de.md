# Startvorlage für eine duxt-Dokumentationsseite

Ein minimales Nuxt-Projekt, das duxt bereits erweitert: klonen, Markdown nach docs schreiben, und die Dokumentationsseite läuft.

## why

duxt ist eine Schicht, und eine Schicht braucht ein Projekt, das sie erweitert. Das von Hand aufzusetzen heißt jedes Mal dieselben Schritte: ein Nuxt-Projekt, die Schicht in der Konfiguration, eine erste Seite, ein Navigationseintrag, der darauf zeigt.

Die Vorlage nimmt diese Schritte ab. Sie ist das kleinste Projekt, in dem duxt tut, wofür es da ist, sodass die erste Änderung schon Dokumentation ist statt Einrichtung.

## quickstart

```bash
npx nuxi@latest init -t github:kirchDev/duxt-starter my-docs
cd my-docs
pnpm install
pnpm dev
```

Die lokale Adresse öffnen, die Nuxt ausgibt, und eine Datei in docs bearbeiten.

## features

- **Fertiges Theme** — duxt liefert Seitenrahmen, Navigation und Dark Mode.
- **Klarer erster Schritt** — Startseite und Navigationsleiste führen Leser direkt zu Getting started.
- **Kleine Konfigurationsfläche** — Seitenname und Navigation stehen in einer einzigen App-Konfiguration.

## scope

Die Vorlage bleibt bewusst klein und bringt keine eigenen Funktionen mit; alles, was die Seite kann, kommt aus duxt. Verbesserungen an der Seite selbst gehören deshalb nach duxt, nicht hierher.
