# Inbox und Zustellregeln für Benachrichtigungen in Laravel for Rust

laravel-rust-notification-delivery speichert Benachrichtigungen mit Lesestatus. Empfänger wählen ihre Kanäle, und das Paket prüft vor dem Versand, welche davon genutzt werden.

## why

Für eine Benachrichtigungsglocke reicht der Versand allein nicht. Nachrichten müssen gespeichert und als gelesen markiert werden, und Empfänger möchten selbst festlegen, wofür sie eine E-Mail bekommen. Viele Anwendungen bauen diesen Teil jedes Mal neu.

Das Paket ergänzt ihn in Laravel for Rust. Deine Nachrichten bleiben normale Benachrichtigungen des Frameworks, und du verschickst sie mit laravel_notification_delivery::to().

## quickstart

```rust
laravel_notification_delivery::to(&user).send(MemberInvited { organisation }).await?;

user.unread_notification_count().await?; // 1
```

Die Benachrichtigung steht danach in der Inbox. Ob im offenen Tab ein Hinweis erscheint und eine E-Mail verschickt wird, hängt vom Typ der Benachrichtigung und den Einstellungen des Empfängers ab.

## features

- **Inbox mit Lesestatus** — Benachrichtigungen bleiben gespeichert. Empfänger können sie einzeln oder alle zusammen als gelesen markieren.
- **Einstellungen je Empfänger** — Kanäle lassen sich für einen Benachrichtigungstyp oder eine Gruppe von Typen wählen. Ohne eigene Auswahl gilt die Vorgabe des Typs.
- **Prüfung vor dem Versand** — Das Paket prüft, ob ein Kanal verfügbar oder fest vorgegeben ist und was der Empfänger eingestellt hat. Danach kann eine eigene Regel entscheiden, etwa für Ruhezeiten.
- **Verzögerte Zustellung** — Eine Regel kann zum Beispiel E-Mails zurückhalten. Ein Job verschickt sie später, falls die Benachrichtigung dann noch ungelesen ist.
- **Eigene Kanäle** — Inbox, Hinweis im offenen Tab und E-Mail sind enthalten. Push, SMS und andere Kanäle kannst du ergänzen.
- **Aktuelle Glocke** — Ein Broadcast aktualisiert die Glocke in offenen Tabs, auch wenn der Empfänger den Hinweis abgeschaltet hat.
- **Gemeinsame Datenbank** — Eine PHP-Anwendung mit laravel-notification-delivery und eine Rust-Anwendung können dieselbe Inbox nutzen. Schema-Einstellungen, Modellnamen und Typschlüssel müssen dafür übereinstimmen.

## scope

Routen und Oberfläche baust du selbst. Zum Auflisten, Markieren und Speichern der Einstellungen bringt das Paket Funktionen mit. Alte Benachrichtigungen löscht es erst, wenn du Fristen festlegst und den Befehl notification-delivery:prune einplanst.

Ohne eigene Regel wird nichts zurückgehalten. Zusammen mit laravel-rust-device-sessions kannst du eine mitgelieferte Regel einschalten, die E-Mails verzögert, solange der Empfänger gerade aktiv ist.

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
        delivery.deferrable.add::<MemberInvited, User>(); // darf verzögert zugestellt werden
    })
    .run()
```

Das Paket braucht Rust ab 1.99. Den Datenbanktreiber aktivierst du in deiner Anwendung über laravel-rust. Lege Tabellennamen und Schlüsseltypen vor der ersten Migration fest, weil sie fest ins Schema übernommen werden.
