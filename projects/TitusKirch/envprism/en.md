# Compare all .env files of a project in the terminal

envprism shows the .env files of a project side by side in a table. You can see where a variable is missing or differs, and change the values right there.

## why

Many projects have several .env files, such as .env, .env.example, .env.staging and .env.production. A normal diff only compares two of them. If a new variable is missing from one of the others, it often goes unnoticed until after the deployment.

envprism shows each file as a column and each variable as a row. This lets you check all environments at once.

## quickstart

```bash
bunx envprism
```

The command opens all .env files in the current directory. It does not need any configuration.

## features

- **Marked differences** — Icons flag values that differ, missing and extra variables, and placeholders such as CHANGEME or TODO.
- **Editing in the table** — You can change, add and delete variables or copy a value to every file.
- **Files stay readable** — When saving, envprism only rewrites the variables you changed. Comments, blank lines, order and quotes are kept.
- **Hidden secrets** — Values of variables whose name suggests a token, secret or password are shown masked.
- **Groups and filters** — Variables can be grouped by section or prefix and filtered by name. You can also show only the differences.
- **Check in CI** — envprism diff prints the differences as text or JSON. With --check, the command exits with an error code if there are any.

## scope

envprism edits local .env files and is not a secrets manager. The masking only affects the display, and the values are still stored in the files as plain text.

## install

```bun
bun add -g envprism
```

Bun 1.3.14 or newer is required. envprism does not run under Node.
