# A shared Rust framework for the kirchDev CLIs

zunder handles arguments, output and errors for Rust CLIs. The goal is for forgemap, bumpthis and gitignore-sync to behave consistently in terminals and scripts.

## why

The three tools have grown separate implementations of the same tasks. Each reads configuration files, produces JSON for scripts and needs a way to update itself. Changing the shape of an error message can mean updating three implementations.

A command returns its result to zunder. The framework chooses the output stream and exit code so a script can tell the difference between a check that found something and a check that failed to run.

## quickstart

```bash
git clone --branch dev https://github.com/kirchDev/zunder.git
cd zunder
cargo run --locked --example demo -- count 'two words'
```

The example counts the words and prints 2. zunder parses the arguments and writes the result to the terminal.

## scope

The example lives on the dev branch. The library is on crates.io, the CLI has yet to ship on npm.
