# Vite-Plugin, das nur die benutzten Iconify-Icons bündelt

Das Plugin durchsucht deinen Quelltext beim Build nach Iconify-Namen und nimmt nur diese Icons ins Bundle auf. Im Browser sind dafür keine Anfragen an die Iconify-API nötig.

## why

Iconify-Komponenten wie @iconify/vue laden ihre Icons zur Laufzeit von einer API. Ohne Internetverbindung und beim serverseitigen Rendern fehlen sie dann. Liefert man stattdessen ganze Icon-Sammlungen mit aus, wird das Bundle um mehrere Megabyte größer.

Das Plugin liest die Icons aus lokal installierten Paketen. Es sucht im Quelltext nach Namen wie lucide:house und registriert die gefundenen Icons beim Start der Anwendung.

## quickstart

```ts
// vite.config.ts
import { iconifyBundlePlugin } from '@kirchdev/vite-plugin-iconify-bundle';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [iconifyBundlePlugin({ sourceDir: 'src', collections: ['lucide'] })]
});
```

Importiere danach einmal das virtuelle Modul, zum Beispiel in deiner Icon-Komponente:

```ts
import 'virtual:iconify-bundle';
```

## features

- **Kleines Bundle** — Enthalten sind nur Icons, deren Namen im Quelltext stehen.
- **Offline und SSR** — Die Icons sind ohne Netzwerkzugriff verfügbar und werden auch auf dem Server gerendert.
- **Prüfung beim Build** — Gibt es ein Icon in der installierten Sammlung nicht, bricht der Build mit einem Fehler ab.
- **Mehrere Frameworks** — Voreingestellt ist @iconify/vue. Über eine Option funktionieren auch die Iconify-Pakete für React, Svelte und Web Components.
- **Entwicklungsserver** — Kommt ein neues Icon hinzu, lädt Vite die Seite neu. Ein Neustart ist nicht nötig.

## scope

Das Plugin findet nur Namen, die vollständig im Quelltext stehen. Zur Laufzeit zusammengesetzte Namen und eigene SVG-Dateien unterstützt es nicht.

Für Nuxt ist @nuxt/icon die passendere Wahl, weil das Modul einen solchen Scan bereits mitbringt.

## install

```pnpm
pnpm add -D @kirchdev/vite-plugin-iconify-bundle @iconify-json/lucide
```

```npm
npm install -D @kirchdev/vite-plugin-iconify-bundle @iconify-json/lucide
```

```yarn
yarn add -D @kirchdev/vite-plugin-iconify-bundle @iconify-json/lucide
```

```bun
bun add -D @kirchdev/vite-plugin-iconify-bundle @iconify-json/lucide
```

Jede Icon-Sammlung hat ein eigenes Paket, hier lucide. Trage alle verwendeten Sammlungen unter collections ein, denn andere berücksichtigt das Plugin nicht.
