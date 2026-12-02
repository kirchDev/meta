# Delivery rules and an inbox for Laravel for Go notifications

Adds stored notifications with read state, per-recipient channel preferences and a gate chain that decides delivery before anything is sent, on the same schema as the PHP package laravel-notification-delivery.

## why

Every application that needs a notification bell grows this layer itself, usually twice and never quite the same way. Laravel for Go's notifications send messages, but they keep no inbox and know nothing of preferences.

This package adds only that layer. Notifications stay notifications, channels stay channels, and your Messages method still builds the messages; only the decision changes hands. Migrations and the stored payload match laravel-notification-delivery, so a PHP and a Go application can share one inbox.

## quickstart

```go
delivery.Send(ctx, notifications.MemberInvited{Organisation: org}, user)

delivery.CountUnread(ctx, user) // 1
```

The notification is stored, the bell updates, the toast fires if the recipient wants it, and the mail goes out unless they said otherwise. delivery.Send runs the gate chain and hands the surviving messages to notification.Send; a notification sent past it is neither stored nor gated.

## features

- **Persistent inbox** — notifications remain with their read state, keyed by a stable type string, so recipients can still find them later.
- **Preferences at three levels** — a type, its group or the type's own default determines the channels; only deviations are stored, so new types need no backfill.
- **Gates before sending** — availability, locked channels, the recipient's choice and your own suppression policy decide in a fixed order.
- **Extensible channels** — inbox, live and mail are included; delivery.NewChannel adds push, SMS or anything else.
- **Deferred delivery** — a held-back channel leaves the send, and a job checks it later, delivering only if the notification is still unread.
- **One broadcast for bell and toast** — the same event carries the data sync and the interruption, so switching the toast off never leaves the bell stale.
- **Configurable schema** — table names, the morph key column and key types can be adapted to the application.
- **Shared database with laravel-notification-delivery** — same tables, same migration names; only the morph type needs aligning.

## scope

The package ships neither routes nor an interface. Listing, marking and preferences are functions you call from your own handlers. It also does not decide what a bad moment is: the suppression gate holds nothing back until you switch to the presence-aware policy, which reads the devices table of laravel-go-device-sessions, or plug in your own. Pruning deletes nothing by default either; both retention windows start unset.

## install

```bash
go get github.com/kirchDev/laravel-go-notification-delivery
```

```go
// bootstrap/app.go
Packages: []laravel.Package{
	delivery.New(func(cfg *delivery.Config) {
		cfg.Types = append(cfg.Types, notifications.MemberInvitedType)
	}),
},
Morphs: []any{models.User{}}, // every model that receives notifications
```

Table names, the morph key column and key types belong in the config before the next migrate, because the migrations bake them into the schema.
