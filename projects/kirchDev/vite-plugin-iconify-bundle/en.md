# A Vite plugin that bundles only the Iconify icons you use

The plugin searches your source code for Iconify names at build time and adds only those icons to the bundle. The browser does not need to send any requests to the Iconify API.

## why

Iconify components such as @iconify/vue load their icons from an API at runtime. Without an internet connection and during server-side rendering they are then missing. If you ship whole icon collections instead, the bundle grows by several megabytes.

The plugin reads the icons from locally installed packages. It searches the source code for names such as lucide:house and registers the icons it finds when the application starts.

## quickstart

```ts
// vite.config.ts
import { iconifyBundlePlugin } from '@kirchdev/vite-plugin-iconify-bundle';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [iconifyBundlePlugin({ sourceDir: 'src', collections: ['lucide'] })]
});
```

Then import the virtual module once, for example in your icon component:

```ts
import 'virtual:iconify-bundle';
```

## features

- **Small bundle** — It contains only icons whose names appear in the source code.
- **Offline and SSR** — The icons are available without network access and are rendered on the server too.
- **Check at build time** — If an icon does not exist in the installed collection, the build stops with an error.
- **Several frameworks** — The default is @iconify/vue. With an option, the Iconify packages for React, Svelte and web components work too.
- **Development server** — When a new icon is added, Vite reloads the page. A restart is not necessary.

## scope

The plugin only finds names that are written out in full in the source code. It does not support names assembled at runtime or custom SVG files.

For Nuxt, @nuxt/icon is the better fit because the module already includes such a scan.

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

Every icon collection has its own package, here lucide. List all the collections you use under collections, because the plugin ignores any others.
