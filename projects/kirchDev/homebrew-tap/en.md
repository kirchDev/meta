# Install kirchDev tools with Homebrew

The tap provides prebuilt versions of bumpthis, forgemap and gitignore-sync for macOS and Linux. Homebrew selects the right build for Intel or ARM.

## why

When you use several command-line tools, it helps to update them alongside the rest of your packages. The tap lets you install the programs with brew and keep them up to date the usual way.

## quickstart

```bash
brew install kirchdev/tap/bumpthis
bumpthis --version
```

The full name tells Homebrew which tap and formula to use. You can skip the separate brew tap step.

## features

Each tool has binaries for x86-64 and ARM64. Homebrew checks the download against the SHA-256 checksum in the formula. You can also run gitignore-sync under the shorter name gis.

## install

Each tool has its own formula. Install only the ones you need.

```bash
brew install kirchdev/tap/bumpthis
brew install kirchdev/tap/forgemap
brew install kirchdev/tap/gitignore-sync
```

Updates also run per tool.

```bash
brew update && brew upgrade kirchdev/tap/forgemap
```
