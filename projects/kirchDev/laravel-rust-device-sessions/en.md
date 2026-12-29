# Device-bound login sessions for laravel-rust

One remember-me token per device instead of a single one per user, with a device list, targeted revoke and rename. The crate shares its schema with the PHP package laravel-device-sessions, so a device revoked in one application is revoked in the other.

## why

Like Laravel, laravel-rust remembers exactly one remember-me token per user, in a single column. Two annoyances follow: signing out on your phone signs you out on your desktop too, and nobody can see which devices are signed in at all. After a lost laptop all you can do is change the password and hope.

This crate binds a token per device to a device row and a cookie, without touching your login handlers. That lets you show the list of signed-in devices and revoke a single one, while the usual details, OS, name and IP, are stored with restraint.

## quickstart

```rust
use laravel_device_sessions::{list_devices, rename_device, revoke_device, revoke_other_devices};

let devices = list_devices(&user).await?;                  // active devices, most recently seen first
revoke_device(&user, &device_id).await?;                   // revoke one, tokens included
revoke_other_devices(&user, current_id.as_deref()).await?; // keep only the current device
rename_device(&user, &device_id, "Work Laptop").await?;
```

Every operation is a plain function you call from your own handlers; user.current_device_id() flags the device the request came from.

## features

- **Device-bound remember-me** — one live token per device, rotated on every login; a logout signs out only that device, and a password change through Auth::update_password revokes all the others.
- **Where am I signed in** — list active devices with OS, a friendly name, a masked IP and last-seen; revoke one, revoke all others, or rename.
- **Privacy-respecting** — IP masking is on by default, IPv4 to /24 and IPv6 to /48.
- **Login-flow agnostic** — works under any login handler; bind_device bridges a two-factor step that knows the user before the login completes.
- **Overridable everywhere** — name parsing, OS detection, cookie policy, IP masking and token hashing are contracts with sensible defaults, and registering your own replaces them.
- **Fits the schema you have** — table names, the user column and key types id, uuid or ulid are configurable, and the provider checks them at boot, so an unusable setting stops the deploy instead of the first request.
- **Event-driven** — a DeviceTouched event fires on every throttled last-seen write, so you can react without the package assuming anything about the rest of your schema.
- **Shared database with laravel-device-sessions** — same tables, same migration names and the same token hashing, so either application can migrate first.

## scope

Revoking cuts the remember-me layer, not a live session: the browser cannot come back through its cookie, but a session still open there keeps running. Signing a browser out right away is laravel-rust's own job through Auth::update_password. Nor does the crate ship routes or a UI; listing, revoking and renaming are functions for your own handlers, and the prune command for revoked devices ships unscheduled.

## install

```bash
cargo add laravel-rust-device-sessions
```

The crate brings no database driver of its own and uses whichever one the application enables on laravel-rust. Register the provider and wrap the session guard's user provider in DeviceAwareUsers:

```rust
Application::configure()
    .with_providers(|providers| {
        providers.add(DeviceSessionsServiceProvider);
    })
    .with_auth(|auth, _| {
        auth.session::<DeviceAwareUsers<model::Users<User>>>();
    })
    .run()
```

Then track the device on your authenticated routes:

```rust
route
    .middleware((Authenticate, TrackDevice::<User>::new()))
    .group(|route| { /* … */ });
```

The migrations run with your own on the next migrate. Table names, the user column and key types belong in the config before that, because the migrations bake them into the schema.
