# Zustellregeln und Inbox für laravel-rust-Benachrichtigungen

Ergänzt die Benachrichtigungen von laravel-rust um eine gespeicherte Inbox, Lesezustand und Zustellpräferenzen je Empfänger. Eine Kette von Regeln entscheidet über die Zustellung, bevor eine Benachrichtigung ihre Kanäle wählt; das Schema teilt das Crate mit dem PHP-Paket laravel-notification-delivery.

## why

Sobald eine Anwendung eine Benachrichtigungsglocke braucht, baut sie diese Schicht selbst, meist zweimal und nie ganz gleich. laravel-rust bringt Benachrichtigungen und Kanäle mit, aber keine Speicherung, keinen Lesezustand und keine Präferenzen.

Dieses Crate liefert diese Schicht und nichts weiter. Jede Benachrichtigung bleibt eine #[notification] von laravel-rust und jeder Kanal ein Kanal von laravel-rust; nur die Entscheidung über Inbox, Live-Hinweis, E-Mail und spätere Zustellung wechselt den Besitzer. Weil die Tabellen denen des PHP-Pakets entsprechen, können eine Rust- und eine Laravel-Anwendung mit derselben Datenbank arbeiten.

## quickstart

```rust
laravel_notification_delivery::to(&user).send(MemberInvited { organisation }).await?;

user.unread_notification_count().await?; // 1, aus einem Speicher, den laravel-rust nie geführt hat
```

Die Benachrichtigung wird gespeichert, die Glocke aktualisiert sich, der Toast erscheint, wenn der Empfänger ihn möchte, und die E-Mail geht raus, sofern er nichts anderes eingestellt hat. Entschieden wird all das, bevor die Benachrichtigung ihre Kanäle wählt.

## features

- **Persistente Inbox** — gespeicherte Benachrichtigungen mit Gelesen-Status, geführt unter einem stabilen Typ-Schlüssel statt eines Struct-Namens, damit alte Zeilen ein Refactoring überstehen.
- **Präferenzen auf drei Ebenen** — ein Typ, seine Gruppe oder die Vorgabe des Typs bestimmen die Kanäle; gespeichert wird nur Abweichendes, daher brauchen neue Typen kein Backfill.
- **Regeln vor der Kanalwahl** — Verfügbarkeit, gesperrte Kanäle, Empfängerwahl und eine eigene Unterdrückungsregel entscheiden in fester Reihenfolge; eine optionale mitgelieferte Regel hält E-Mails zurück, solange der Empfänger ein kürzlich aktives Gerät hat.
- **Erweiterbare Kanäle** — Kanäle sind ein Trait, kein Enum; Inbox, Live und E-Mail sind enthalten, Push, SMS und alles Weitere lassen sich selbst ergänzen.
- **Aufschiebbare Zustellung** — ein zurückgehaltener Kanal wird zu einem Job in der Queue, der nur sendet, wenn die Nachricht dann noch ungelesen ist.
- **Ein Broadcast, zwei Aufgaben** — dasselbe Ereignis trägt den Datenabgleich und die Unterbrechung, sodass die Glocke aktuell bleibt, auch wenn der Toast abgeschaltet ist.
- **Konfigurierbares Schema** — Tabellennamen, die Morph-Schlüsselspalte und Schlüsseltypen als Integer, UUID oder ULID; der Provider prüft Namen und doppelte Typ-Schlüssel beim Start.

## scope

Das Crate liefert weder eine fertige Oberfläche noch Routen. Auflisten, als gelesen Markieren und Präferenzen sind Funktionen für die eigenen Handler, und die Form der Antwort bleibt in eigener Hand.

Gelöscht wird standardmäßig nichts: Der Prune-Befehl kennt getrennte Fristen für gelesene und ungelesene Benachrichtigungen, beide sind leer, und einplanen muss man ihn selbst.

## install

```bash
cargo add laravel-rust-notification-delivery
```

Einen eigenen Datenbanktreiber bringt das Crate nicht mit; es nutzt den, den die Anwendung in laravel-rust aktiviert. Danach wird der Provider registriert, zusammen mit den eigenen Benachrichtigungstypen und jedem Paar, das später zugestellt werden darf:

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

Die Migrationen laufen beim nächsten migrate mit den eigenen. Tabellennamen, Morph-Schlüsselspalte und Schlüsseltypen gehören vorher in die Konfiguration, weil die Migrationen sie fest ins Schema schreiben; der Morph-Schlüsseltyp muss zu den benachrichtigten Modellen passen.
