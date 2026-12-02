# Policy-based access control for laravel-rust

Roles and permissions for laravel-rust applications, with organisation scoping, a per-request cache and a trace behind every decision. The crate shares its schema with the PHP package laravel-pbac, so a Rust and a PHP application can authorize against one database.

## why

As soon as an application knows more than one role, permission checks creep into the code: a role lookup here, an organisation comparison there, and the odd special case on top. Anyone later asked why a user is allowed to do something has to read half the application.

This crate consolidates the decision in one service. laravel-rust has no global gate, so a policy asks it through Pbac::access and keeps its own rule for every ability no permission row names. Existing policies keep deciding until a permission takes over.

## quickstart

```rust
use laravel_pbac::{HasRoles, Pbac, Role, Target};

let editor = Role::find_or_create("editor", None).await?;
editor.give_permission_to("posts.update", None).await?;
user.assign_role(&editor).await?;

let pbac = laravel::resolve::<Pbac>().await?;
pbac.allows(&user, "posts.update", None).await?;                    // true
pbac.allows(&user, "posts.update", Some(Target::of(&post))).await?; // true: the grant covers every post
pbac.inspect(&user, "posts.update", None).await?;                   // Some(Decision) with its trace
```

Every #[model] holds roles through the HasRoles trait, without a derive or an attribute. A grant can also target a single model instead of all of them.

## features

- **Tenant scoping** — organisation-bound roles apply on top of the global ones inside with_organisation; the scope is task-local, so it ends with the future it wraps and never leaks into another request.
- **Policy integration** — Pbac::access returns a laravel-rust Access, ready to hand back from a #[policy] method.
- **Per-request decision cache** — repeated checks within one request are free; every write through the crate forgets the cache, and queued jobs or commands can opt in too.
- **Traceable decisions** — every decision carries a reason code and the steps that led to it, redacted in production, with optional structured logging of denials or of every decision.
- **Bootstrap commands** — pbac:role:assign and pbac:role:revoke assign and withdraw roles from the command line, so the first administrator is a data operation rather than a migration; while organisations are enabled, the scope is always stated, never inferred.
- **Configurable schema** — table names, column names and key types as integer, UUID or ULID; the provider checks the names at boot, so an unusable one stops the deploy instead of the first request.
- **Shared database with laravel-pbac** — same tables, same migration names, so either application can migrate first; only the morph type for users needs aligning.

## scope

The crate does not pretend to be a gate. Policies ask it explicitly, and an ability without a permission row stays undecided so your own rules still apply; switching off manage_existing_permissions_only denies those instead. Looking up a role by name never crosses scopes: while organisations are enabled, a lookup outside with_organisation fails rather than silently picking a global role of the same name.

Deleting a user does not remove its role assignments automatically, because the polymorphic side has no foreign key to cascade from. Remove them on delete, or prune them periodically.

## install

```bash
cargo add laravel-rust-pbac
```

The crate brings no database driver of its own and uses whichever one the application enables on laravel-rust. Register the provider; it brings the config, the migrations, both commands, the per-request cache and the Pbac service:

```rust
use laravel::prelude::*;

fn main() -> ExitCode {
    Application::configure()
        .with_providers(|providers| {
            providers.add(laravel_pbac::PbacServiceProvider);
        })
        .run()
}
```

The migrations run with your own on the next migrate. Table names, column names and key types belong in the config before that, because the migrations bake them into the schema.
