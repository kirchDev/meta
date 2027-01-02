# Starter template for documentation with duxt

duxt-starter is a small Nuxt project with duxt already set up. The template is now maintained in the duxt repository under starters/default.

## why

duxt extends an existing Nuxt project. For new documentation you therefore need a project, the right configuration and a first page to begin with. The template provides all three.

In the duxt repository it is built in CI and updated with every release. The former separate repository has been archived for that reason.

## quickstart

```bash
npm create nuxt@latest my-docs -- -t gh:kirchDev/duxt/starters/default
cd my-docs
pnpm dev
```

Open the address Nuxt prints and edit the files in the docs directory.

## features

- **First pages** — A landing page and an introductory chapter are in place and linked.
- **Navigation** — New Markdown files in docs appear in the documentation navigation.
- **Configuration** — You change the site title and the header links in app/app.config.ts.

## scope

The template contains only the basic structure. The theme, search and all other features come from duxt and are documented there.
