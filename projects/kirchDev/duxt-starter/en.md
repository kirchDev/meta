# Starter template for a duxt documentation site

A minimal Nuxt project that already extends duxt: clone it, write Markdown into docs, and the documentation site is running.

## why

duxt is a layer, and a layer needs a project to extend it. Setting one up by hand means the same steps every time: a Nuxt project, the layer in the config, a first page, a navigation entry pointing at it.

The starter takes those steps away. It is the smallest project in which duxt does what it is for, so the first change is already documentation rather than setup.

## quickstart

```bash
npx nuxi@latest init -t github:kirchDev/duxt-starter my-docs
cd my-docs
pnpm install
pnpm dev
```

Open the local address Nuxt prints, then edit a file in docs.

## features

- **Ready-made theme** — duxt supplies the site shell, navigation and dark mode.
- **Clear first step** — the landing page and the navbar lead readers straight to Getting started.
- **Small configuration surface** — the site name and navigation live in a single app config file.

## scope

The starter stays deliberately small and carries no features of its own; everything the site can do comes from duxt. Improvements to the site itself therefore belong in duxt, not here.
