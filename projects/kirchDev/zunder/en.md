# A shared Rust framework for the kirchDev CLIs

zunder handles arguments, output, errors and configuration files in Rust CLIs. forgemap, bumpthis and gitignore-sync are built on it.

## why

The three tools each had their own code for the same tasks. Each read configuration files, produced JSON for scripts and could update itself. Over time the exit codes and the JSON format diverged, and a fix had to be made in every project separately.

With zunder this part lives in one place. A command returns its result to the framework, and zunder chooses the output stream and the exit code. This lets a script tell the difference between a check that found something and a check that failed to run.

## quickstart

```bash
git clone --branch dev https://github.com/kirchDev/zunder.git
cd zunder
cargo run --locked -p zunder --example demo -- count 'two words'
```

The example counts the words and prints 2. zunder parses the arguments and writes the result to the terminal.

## features

- **Consistent output** — Commands return readable text or JSON in a versioned format. Findings and errors have separate exit codes.
- **Configuration** — zunder finds and loads settings from TOML, YAML or JSON and generates the matching JSON Schema.
- **MCP server** — Selected commands can be offered as tools for coding agents.
- **Updates** — zunder detects how a tool was installed and points out new versions. Standalone programs can replace themselves after the download has been verified.

## scope

zunder is tailored to the kirchDev tools and has not reached version 1.0. Its API can change between versions. Only the library is on crates.io. You build the command-line tool for creating new projects from the repository.

## install

```bash
cargo add zunder
cargo add clap --features derive
```

You describe the commands of a tool with clap.
