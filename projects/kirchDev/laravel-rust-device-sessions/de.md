# Remember-Me je Gerät für Laravel for Rust, mit Geräteliste

laravel-rust-device-sessions speichert für jedes Gerät ein eigenes Remember-Me-Token. Benutzer sehen, wo sie angemeldet sind, und können einzelne Geräte widerrufen.

## why

Laravel for Rust speichert ein Remember-Me-Token je Benutzer, das sich alle Browser teilen. Geht ein Laptop verloren, lässt sich sein Token nicht einzeln widerrufen. Eine Liste der angemeldeten Geräte gibt es auch nicht.

Das Paket ordnet jedes Token einem Gerät zu, das es an einem Cookie erkennt. Deine Login-Handler bleiben unverändert, und die Geräteliste füllt sich bei der Nutzung.

## quickstart

```rust
use laravel_device_sessions::{list_devices, rename_device, revoke_device, revoke_other_devices};

let devices = list_devices(&user).await?;                  // aktive Geräte, zuletzt genutzte zuerst
revoke_device(&user, &device_id).await?;                   // ein Gerät widerrufen
revoke_other_devices(&user, current_id.as_deref()).await?; // nur das aktuelle Gerät behalten
rename_device(&user, &device_id, "Arbeitslaptop").await?;
```

Die Aufrufe verwendest du in deinen eigenen Handlern. Über user.current_device_id() erkennst du das aktuelle Gerät und kannst es in der Liste kennzeichnen.

## features

- **Token je Gerät** — Jedes Gerät hat ein aktives Remember-Me-Token, das bei der Anmeldung erneuert wird. Wer sich abmeldet, bleibt auf anderen Geräten angemeldet.
- **Geräteliste** — Zu jedem Gerät werden Name, Betriebssystem, gekürzte IP-Adresse und letzter Zugriff gespeichert. Benutzer können Geräte umbenennen und einzeln oder gemeinsam widerrufen.
- **Gekürzte IP-Adressen** — Standardmäßig wird von einer IPv4-Adresse nur das /24-Netz gespeichert, von einer IPv6-Adresse nur das /48-Netz.
- **Zwei-Faktor-Anmeldung** — Bei der eingebauten Zwei-Faktor-Anmeldung bleibt das Gerät auch während der Code-Abfrage zugeordnet. Einen eigenen Ablauf bindest du mit bind_device an.
- **Eigene Implementierungen** — Geräteerkennung, Cookies, IP-Kürzung und Token-Hashing lassen sich durch eigenen Code ersetzen.
- **Event beim Zugriff** — DeviceTouched meldet den letzten Zugriff eines Geräts, standardmäßig höchstens einmal pro Minute. Damit kannst du zum Beispiel ein eigenes Feld am Benutzer aktualisieren.
- **Gemeinsame Datenbank** — Eine PHP-Anwendung mit laravel-device-sessions und eine Rust-Anwendung können dieselbe Geräteliste nutzen. Ein Widerruf gilt in beiden; anmelden müssen sich Benutzer in jeder Anwendung einzeln.

## scope

Ein Widerruf beendet Remember-Me, aber keine offene Session. Sollen andere Browser sofort abgemeldet werden, rufst du Auth::logout_other_devices auf; das Paket widerruft dann auch deren Geräte.

Routen und Oberfläche baust du selbst. Widerrufene Geräte löscht der Befehl device-sessions:prune, den du selbst einplanst.

## install

```bash
cargo add laravel-rust-device-sessions
```

```rust
impl RemembersDevices for User {
    fn set_remember_token(&mut self, token: Option<RememberToken>) {
        self.remember_token = token;
    }
}

Application::configure()
    .with_providers(|providers| {
        providers.add(DeviceSessionsServiceProvider::<User>::new());
    })
    .with_auth(|auth, _| {
        auth.session::<DeviceAwareUsers<model::Users<User>>>();
    })
    .run()
```

Das Paket braucht Rust ab 1.99. Den Datenbanktreiber aktivierst du in deiner Anwendung über laravel-rust. Ergänze die Middleware TrackDevice auf den Routen für angemeldete Benutzer. Lege Tabellennamen und Schlüsseltypen vor der ersten Migration fest, weil sie fest ins Schema übernommen werden.
