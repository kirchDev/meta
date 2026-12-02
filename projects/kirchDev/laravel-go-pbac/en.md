# Policy-based access control for Laravel for Go

Roles, permissions, tenant scoping and decision traces for Laravel for Go, on the same schema as the PHP package laravel-pbac.

## why

Permission checks spread through a Go application just as they do in PHP: a role lookup in one handler, an organisation comparison in the next. Laravel for Go has no global gate to hook a central answer into, so the decision has to reach the policies themselves.

This package gives them that answer. A policy asks PBAC and keeps its own rule for every ability PBAC does not manage yet, so the switch can happen one ability at a time. Since the migrations carry the same names, tables and columns as laravel-pbac, a PHP and a Go application can authorize against one database.

## quickstart

```go
editor, err := pbac.FindOrCreateRole(ctx, "editor")
err = editor.GivePermissionTo(ctx, "posts.update")
err = pbac.AssignRole(ctx, &user, editor)

pbac.Allows(ctx, &user, "posts.update")                       // true, for every post
pbac.Allows(ctx, &user, "posts.update", pbac.TargetOf(&post)) // true
pbac.Inspect(ctx, &user, "posts.update")                      // *Decision with a trace
```

Any model can hold roles: the package reads its morph type and primary key, with no embedding or interface required.

## features

- **Roles and permissions** — grants apply to every model or to a single target model, with integer, UUID or ULID keys.
- **Tenant scoping** — the organisation travels in the context, so a scope ends with the context it lives in and never leaks into another request.
- **Policy integration** — pbac.Ability and pbac.AbilityOr return a ready auth.Ability; abilities without a permission row stay with your own rule.
- **Per-request cache** — repeated checks in one request, job or command are free, and every write through the package forgets them.
- **Decision trace** — every decision carries its reason and the steps behind it, redacted in production; structured logging through slog is opt-in.
- **Configurable schema** — table names, column names and key types, read when the migrations run.
- **Shared database with laravel-pbac** — same tables, same migration names; only the morph type needs aligning.

## scope

There is no gate hook, because Laravel for Go checks abilities through policy functions: a policy has to call pbac.Ability or pbac.AbilityOr to get an answer. The cache lives for one unit of work only and has no shared store behind it. Deleting a model that holds roles leaves its role assignments behind, since no foreign key reaches a polymorphic column; remove them with pbac.SyncRoles on delete or prune them periodically.

If you are coming from spatie/laravel-permission, an optional console command moves the data across, and a dedicated guide works through the differences.

## install

```bash
go get github.com/kirchDev/laravel-go-pbac
```

```go
// bootstrap/app.go
Packages: []laravel.Package{pbac.New()},
```

The migrations run with your own on the next laravel migrate. Table names, column names and key types belong in the config before that, because the migrations bake them into the schema.
