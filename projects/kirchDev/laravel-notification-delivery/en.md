# Inbox and delivery rules for notifications in Laravel

laravel-notification-delivery stores notifications with their read state. Recipients choose their channels, and the package checks before sending which of them are used.

## why

Sending alone is not enough for a notification bell. Messages have to be stored and marked as read, and recipients want to decide what they get an email for. Many applications build this part from scratch each time.

The package adds it to Laravel. Your messages remain regular notifications of the framework, and you still send them with Notification::send().

## quickstart

```php
Notification::send($user, new MemberInvitedNotification($organisation));

$user->unreadNotificationCount(); // 1
```

The notification is then in the inbox. Whether a notice appears in the open tab and an email goes out depends on the type of notification and the recipient's settings.

## features

- **Inbox with read state** — Notifications stay stored. Recipients can mark them as read one by one or all at once.
- **Settings per recipient** — Channels can be chosen for a notification type or a group of types. Without a choice, the default of the type applies.
- **Checks before sending** — The package checks whether a channel is available or fixed and what the recipient has chosen. After that, a rule of your own can decide, for example for quiet hours.
- **Delayed delivery** — A rule can hold back emails, for example. A job sends them later if the notification is still unread by then.
- **Your own channels** — Inbox, a notice in the open tab and email are included. You can add push, SMS and other channels.
- **Up-to-date bell** — A broadcast updates the bell in open tabs, even if the recipient has switched the notice off.

## scope

You build the routes and the interface yourself. The package includes actions for listing, marking and saving settings. It deletes old notifications only once you set retention periods and schedule the notification-delivery:prune command.

With laravel-device-sessions installed, emails are delayed while the recipient is active. Without that package and without a rule of your own, nothing is held back.

## install

```bash
composer require kirchdev/laravel-notification-delivery
php artisan vendor:publish --tag=notification-delivery-config
php artisan vendor:publish --tag=notification-delivery-migrations
php artisan migrate
```

```php
class User extends Authenticatable
{
    // together these replace the Notifiable trait
    use HasNotificationDelivery;
    use RoutesNotifications;
}
```

The package requires PHP 8.4 or later and Laravel 13. Check table names and key types in config/notification-delivery.php before you migrate, because they become part of the schema.
