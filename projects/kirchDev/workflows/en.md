# Reusable GitHub Actions workflows for many repositories

This repository holds shared GitHub Actions workflows for tests, releases and deployments. Other repositories call them and need only a few lines of their own configuration.

## why

The workflows used to be copied from a template into every new repository and then adapted one by one. A survey found the CI workflow in 25 repositories in 24 different versions. Every fix had to be repeated in all copies.

Now the shared part lives in one place. A fix reaches the other repositories as soon as they update to the new version.

## quickstart

```yaml
on:
  push:
    branches: [dev, stage]

jobs:
  promotion-pr:
    uses: kirchDev/workflows/.github/workflows/_promotion-pr.yml@<commit-sha>
```

After every push to dev, this call opens or updates a pull request into the next branch.

## features

- **Tests and checks** — There are ready-made workflows for Node, Laravel, Go, Rust, Gradle and OpenTofu as well as for CodeQL, Lighthouse and Playwright.
- **Publishing** — Further workflows publish packages to npm and crates.io, build Terraform providers and deploy through Laravel Forge.
- **Promotion pull request** — The workflow uses the stage branch to detect whether changes go from dev straight to main or to stage first.
- **Skipped runs** — If the same state of the files has already passed, the checks can be skipped.
- **Fixed versions** — Every call refers to a specific commit. Changes only take effect with an update in the calling repository.
- **Named secrets** — A call passes only the secrets the workflow in question needs.

## scope

The workflows follow the branch model and the GitHub Apps of the repositories they were built for. Anyone using them adopts these conventions.

Triggers, runners and access to secrets stay in the calling repository. Workflows that belong to a single product are maintained with that product.
