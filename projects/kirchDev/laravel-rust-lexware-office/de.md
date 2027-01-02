# API-Client für Lexware Office in Laravel for Rust

Mit laravel-rust-lexware-office legst du Kontakte und Rechnungen in Lexware Office (früher lexoffice) an, lädst Belege herunter und reagierst auf Änderungen am Rechnungsstatus.

## why

Ein Kundenportal soll Rechnungen zum Download anbieten. Bei einer XRechnung kann die API XML liefern, während das PDF als Vorschau dient.

Der Client gibt die Datei zusammen mit ihrem Medientyp zurück. Das Portal kann sie damit richtig benennen und ausliefern.

## quickstart

```rust
use laravel_lexware_office::{Client, enums::MediaType};

let client = Client::resolve().await?;
let file = client.invoices().download(invoice_id, MediaType::Any).await?;
println!("{} ({} Bytes)", file.content_type, file.contents.len());
```

MediaType::Any lässt das Format offen. Der Aufruf gibt den empfangenen Medientyp und die Dateigröße aus. Für eine PDF-Vorschau lässt sich MediaType::Pdf anfordern.

## features

- **Verkaufsbelege** — Angebote, Rechnungen und Gutschriften lassen sich als Entwurf anlegen oder direkt abschließen. Herunterladen kannst du je nach Beleg das PDF oder die E-Rechnung.
- **Buchhaltung** — Du kannst Belege erfassen, Dateien anhängen, die Belegliste durchsuchen und Zahlungen zu einem Beleg abrufen.
- **Seitenweises Laden** — Beim Durchlaufen von Kontakten und Belegen lädt der Client die nächste Seite erst, wenn sie gebraucht wird.
- **Genaue Dezimalwerte** — Beträge, Mengen und Steuersätze behalten beim Lesen und Schreiben ihre Nachkommastellen.
- **Gemeinsames Anfragelimit** — Worker mit demselben API-Schlüssel zählen ihre Anfragen über einen gemeinsamen Cache.
- **Webhooks** — Das Paket prüft die Signatur und löst ein Event aus. Bei einem geänderten Rechnungsstatus enthält es die ID der Rechnung.

## scope

Ein Webhook kann mehrfach eintreffen. Dein Listener muss deshalb prüfen, ob eine Folgeaktion für die Rechnung schon erledigt ist. Die Belegliste von Lexware liefert höchstens 10.000 Einträge pro Abfrage; größere Exporte teilst du nach Zeitraum auf.

## install

```bash
cargo add laravel-rust-lexware-office
```

```rust
use laravel::Application;
use laravel_lexware_office::LexwareOfficeServiceProvider;

let application = Application::configure().with_providers(|providers| {
    providers.add(LexwareOfficeServiceProvider);
});
```

Das Paket braucht Rust ab 1.99 und die OpenSSL-Entwicklungsbibliotheken. Den API-Schlüssel deiner Organisation trägst du als LEXWARE_OFFICE_API_KEY ein.
