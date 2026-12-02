# Delivery rules and an inbox for laravel-rust notifications

Adds a stored inbox, read state and recipient-specific delivery preferences to laravel-rust notifications. A chain of gates decides delivery before a notification picks its channels, and the crate shares its schema with the PHP package laravel-notification-delivery.

## why

Every application that needs a notification bell grows this layer itself, usually twice and never quite the same way. laravel-rust brings notifications and channels, but no store, no read state and no preferences.

This crate is that layer and nothing else. Every notification stays a laravel-rust #[notification] and every channel a laravel-rust channel; only the decision over inbox, live notice, mail and deferred delivery changes hands. Because the tables match the PHP package, a Rust and a Laravel application can work against one database.

## quickstart

```rust
laravel_notification_delivery::to(&user).send(MemberInvited { organisation }).await?;

user.unread_notification_count().await?; // 1, from a store laravel-rust never kept
```

The notification is stored, the bell updates, the toast fires if the recipient wants it, and the mail goes out unless they said otherwise. All of it is decided before the notification picks its channels.

## features

- **Persistent inbox** — stored notifications with read state, keyed by a stable type string rather than a struct name, so historical rows survive a refactor.
- **Preferences at three levels** — a type, its group or the type's own default determines the channels; storage is sparse, so a new type needs no backfill.
- **Gates before channel selection** — availability, locked channels, the recipient's choice and your own suppression policy decide in a fixed order; an optional bundled policy holds mail back while the recipient has a recently seen device.
- **Extensible channels** — channels are a trait, not an enum; inbox, live and mail are included, push, SMS and the rest are yours to add.
- **Deferred delivery** — a held-back channel becomes a queued job that delivers only if the notification is still unread.
- **One broadcast, two jobs** — the same event carries the data sync and the interruption, so switching the toast off never leaves the bell stale.
- **Configurable schema** — table names, the morph key column and key types as integer, UUID or ULID; the provider checks names and duplicate type keys at boot.

## scope

The crate ships neither a ready-made interface nor routes. Listing, marking as read and preferences are functions you call from your own handlers, and the response shape stays yours.

Nothing is deleted by default: the prune command knows separate windows for read and unread notifications, both unset, and it ships unscheduled.

## install

```bash
cargo add laravel-rust-notification-delivery
```

The crate brings no database driver of its own and uses whichever one the application enables on laravel-rust. Register the provider together with your notification types and every pair that may be delivered later:

```rust
Application::configure()
    .with_providers(|providers| {
        providers.add(NotificationDeliveryServiceProvider);
    })
    .with_config(|config, _| {
        let delivery = config.section_mut::<NotificationDeliveryConfig>();
        delivery.types.extend(OrganisationNotification::ALL);
        delivery.deferrable.add::<MemberInvited, User>();
    })
    .run()
```

The migrations run with your own on the next migrate. Table names, the morph key column and key types belong in the config before that, because the migrations bake them into the schema; the morph key type has to match the models you notify.
