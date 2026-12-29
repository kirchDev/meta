# Gerätegebundene Login-Sessions für laravel-rust

Ein Remember-Me-Token je Gerät statt eines einzigen pro Benutzer, mit Geräteliste, gezieltem Abmelden und Umbenennen. Das Schema teilt das Crate mit dem PHP-Paket laravel-device-sessions, sodass ein in einer Anwendung widerrufenes Gerät auch in der anderen widerrufen ist.

## why

Wie Laravel merkt sich laravel-rust genau ein Remember-Me-Token je Benutzer, in einer einzelnen Spalte. Daraus folgen zwei Ärgernisse: Wer sich auf dem Telefon abmeldet, fliegt auch am Rechner raus, und niemand kann sehen, welche Geräte überhaupt angemeldet sind. Nach einem verlorenen Laptop bleibt nur, das Passwort zu ändern und zu hoffen.

Dieses Crate bindet je Gerät ein eigenes Token an eine Gerätezeile und ein Cookie, ohne die eigenen Login-Handler anzufassen. Damit wird die Liste der angemeldeten Geräte darstellbar, einzelne lassen sich gezielt abmelden, und die üblichen Daten dazu, also System, Name und IP, werden datensparsam behandelt.

## quickstart

```rust
use laravel_device_sessions::{list_devices, rename_device, revoke_device, revoke_other_devices};

let devices = list_devices(&user).await?;                  // aktive Geräte, zuletzt gesehene zuerst
revoke_device(&user, &device_id).await?;                   // eines widerrufen, samt Tokens
revoke_other_devices(&user, current_id.as_deref()).await?; // nur das aktuelle Gerät behalten
rename_device(&user, &device_id, "Work Laptop").await?;
```

Jede Operation ist eine schlichte Funktion für die eigenen Handler; user.current_device_id() markiert das Gerät, von dem die Anfrage kommt.

## features

- **Gerätegebundenes Remember-Me** — je Gerät ein aktives Token, das bei jeder Anmeldung rotiert; eine Abmeldung betrifft nur dieses Gerät, und eine Passwortänderung über Auth::update_password widerruft alle anderen.
- **Wo bin ich angemeldet** — aktive Geräte auflisten samt System, sprechendem Namen, maskierter IP und letztem Zugriff; einzeln abmelden, alle anderen abmelden oder umbenennen.
- **Datensparsam** — IP-Adressen werden standardmäßig maskiert, IPv4 auf /24 und IPv6 auf /48.
- **Unabhängig vom Login-Ablauf** — funktioniert unter jedem Login-Handler; bind_device überbrückt einen Zwei-Faktor-Schritt, der den Benutzer kennt, bevor die Anmeldung abgeschlossen ist.
- **Überall überschreibbar** — Namensauswertung, System-Erkennung, Cookie-Verhalten, IP-Maskierung und Token-Hashing sind Verträge mit brauchbaren Voreinstellungen, und eine eigene Registrierung ersetzt sie.
- **Fügt sich ins vorhandene Schema** — Tabellennamen, die Benutzerspalte und Schlüsseltypen id, uuid oder ulid sind konfigurierbar, und der Provider prüft sie beim Start, sodass eine unbrauchbare Einstellung das Deployment stoppt statt der ersten Anfrage.
- **Ereignisgesteuert** — ein DeviceTouched-Ereignis bei jedem gedrosselten Schreiben des letzten Zugriffs erlaubt eigene Reaktionen, ohne dass das Paket Annahmen über das übrige Schema trifft.
- **Gemeinsame Datenbank mit laravel-device-sessions** — gleiche Tabellen, gleiche Migrationsnamen und dasselbe Token-Hashing, daher kann jede der beiden Anwendungen zuerst migrieren.

## scope

Widerrufen trennt die Remember-Me-Ebene, nicht die laufende Session: Der Browser kommt über sein Cookie nicht wieder herein, aber eine dort noch offene Session läuft weiter. Einen Browser sofort abzumelden ist Sache von laravel-rust selbst, über Auth::update_password. Routen oder ein UI liefert das Crate ebenso wenig mit; Auflisten, Widerrufen und Umbenennen sind Funktionen für die eigenen Handler, und der Prune-Befehl für widerrufene Geräte muss selbst eingeplant werden.

## install

```bash
cargo add laravel-rust-device-sessions
```

Einen eigenen Datenbanktreiber bringt das Crate nicht mit; es nutzt den, den die Anwendung in laravel-rust aktiviert. Danach wird der Provider registriert und der User-Provider des Session-Guards in DeviceAwareUsers gehüllt:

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

Anschließend erfasst eine Middleware das Gerät auf den angemeldeten Routen:

```rust
route
    .middleware((Authenticate, TrackDevice::<User>::new()))
    .group(|route| { /* … */ });
```

Die Migrationen laufen beim nächsten migrate mit den eigenen. Tabellennamen, Benutzerspalte und Schlüsseltypen gehören vorher in die Konfiguration, weil die Migrationen sie fest ins Schema schreiben.
