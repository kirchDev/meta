# Inbox und Zustellregeln für Benachrichtigungen in Laravel

laravel-notification-delivery speichert Benachrichtigungen mit Lesestatus. Empfänger wählen ihre Kanäle, und das Paket prüft vor dem Versand, welche davon genutzt werden.

## why

Für eine Benachrichtigungsglocke reicht der Versand allein nicht. Nachrichten müssen gespeichert und als gelesen markiert werden, und Empfänger möchten selbst festlegen, wofür sie eine E-Mail bekommen. Viele Anwendungen bauen diesen Teil jedes Mal neu.

Das Paket ergänzt ihn in Laravel. Deine Nachrichten bleiben normale Benachrichtigungen des Frameworks, und du verschickst sie weiterhin mit Notification::send().

## quickstart

```php
Notification::send($user, new MemberInvitedNotification($organisation));

$user->unreadNotificationCount(); // 1
```

Die Benachrichtigung steht danach in der Inbox. Ob im offenen Tab ein Hinweis erscheint und eine E-Mail verschickt wird, hängt vom Typ der Benachrichtigung und den Einstellungen des Empfängers ab.

## features

- **Inbox mit Lesestatus** — Benachrichtigungen bleiben gespeichert. Empfänger können sie einzeln oder alle zusammen als gelesen markieren.
- **Einstellungen je Empfänger** — Kanäle lassen sich für einen Benachrichtigungstyp oder eine Gruppe von Typen wählen. Ohne eigene Auswahl gilt die Vorgabe des Typs.
- **Prüfung vor dem Versand** — Das Paket prüft, ob ein Kanal verfügbar oder fest vorgegeben ist und was der Empfänger eingestellt hat. Danach kann eine eigene Regel entscheiden, etwa für Ruhezeiten.
- **Verzögerte Zustellung** — Eine Regel kann zum Beispiel E-Mails zurückhalten. Ein Job verschickt sie später, falls die Benachrichtigung dann noch ungelesen ist.
- **Eigene Kanäle** — Inbox, Hinweis im offenen Tab und E-Mail sind enthalten. Push, SMS und andere Kanäle kannst du ergänzen.
- **Aktuelle Glocke** — Ein Broadcast aktualisiert die Glocke in offenen Tabs, auch wenn der Empfänger den Hinweis abgeschaltet hat.

## scope

Routen und Oberfläche baust du selbst. Zum Auflisten, Markieren und Speichern der Einstellungen bringt das Paket Actions mit. Alte Benachrichtigungen löscht es erst, wenn du Fristen festlegst und den Befehl notification-delivery:prune einplanst.

Ist laravel-device-sessions installiert, werden E-Mails verzögert, solange der Empfänger gerade aktiv ist. Ohne das Paket und ohne eigene Regel wird nichts zurückgehalten.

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
    // beide zusammen ersetzen das Trait Notifiable
    use HasNotificationDelivery;
    use RoutesNotifications;
}
```

Das Paket braucht PHP ab 8.4 und Laravel 13. Prüfe vor der Migration Tabellennamen und Schlüsseltypen in config/notification-delivery.php, weil sie fest ins Schema übernommen werden.
