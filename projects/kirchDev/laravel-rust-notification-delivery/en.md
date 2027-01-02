# Inbox and delivery rules for notifications in Laravel for Rust

laravel-rust-notification-delivery stores notifications with their read state. Recipients choose their channels, and the package checks before sending which of them are used.

## why

Sending alone is not enough for a notification bell. Messages have to be stored and marked as read, and recipients want to decide what they get an email for. Many applications build this part from scratch each time.

The package adds it to Laravel for Rust. Your messages remain regular notifications of the framework, and you send them with laravel_notification_delivery::to().

## quickstart

```rust
laravel_notification_delivery::to(&user).send(MemberInvited { organisation }).await?;

user.unread_notification_count().await?; // 1
```

The notification is then in the inbox. Whether a notice appears in the open tab and an email goes out depends on the type of notification and the recipient's settings.

## features

- **Inbox with read state** — Notifications stay stored. Recipients can mark them as read one by one or all at once.
- **Settings per recipient** — Channels can be chosen for a notification type or a group of types. Without a choice, the default of the type applies.
- **Checks before sending** — The package checks whether a channel is available or fixed and what the recipient has chosen. After that, a rule of your own can decide, for example for quiet hours.
- **Delayed delivery** — A rule can hold back emails, for example. A job sends them later if the notification is still unread by then.
- **Your own channels** — Inbox, a notice in the open tab and email are included. You can add push, SMS and other channels.
- **Up-to-date bell** — A broadcast updates the bell in open tabs, even if the recipient has switched the notice off.
- **Shared database** — A PHP application with laravel-notification-delivery and a Rust application can use the same inbox. Schema settings, model names and type keys have to match.

## scope

You build the routes and the interface yourself. The package includes functions for listing, marking and saving settings. It deletes old notifications only once you set retention periods and schedule the notification-delivery:prune command.

Without a rule of your own, nothing is held back. Together with laravel-rust-device-sessions you can switch on an included rule that delays emails while the recipient is active.

## install

```bash
cargo add laravel-rust-notification-delivery
```

```rust
Application::configure()
    .with_providers(|providers| {
        providers.add(NotificationDeliveryServiceProvider);
    })
    .with_config(|config, _| {
        let delivery = config.section_mut::<NotificationDeliveryConfig>();
        delivery.types.extend(OrganisationNotification::ALL);
        delivery.deferrable.add::<MemberInvited, User>(); // may be delivered later
    })
    .run()
```

The package requires Rust 1.99 or later. Enable the database driver in your application through laravel-rust. Set table names and key types before the first migration, because they become part of the schema.
