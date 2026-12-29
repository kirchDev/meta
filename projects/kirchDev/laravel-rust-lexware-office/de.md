# Lexware Office für Laravel in Rust

Verbindet Laravel für Rust mit Lexware Office. Über den asynchronen Client lassen sich Kontakte pflegen, Rechnungen erstellen und die zugehörigen Dokumente als PDF oder XML abrufen.

## why

Ein Kundenportal soll Rechnungen zum Download anbieten. Bei einer XRechnung kann die API XML liefern, während das PDF als Vorschau dient. Der Client gibt die Datei zusammen mit ihrem Medientyp zurück, damit das Portal sie mit dem passenden Dateinamen ausliefern kann.

## quickstart

```rust
use laravel_lexware_office::{Client, enums::MediaType};

let client = Client::resolve().await?;
let file = client.invoices().download(invoice_id, MediaType::Any).await?;
println!("{} ({} Bytes)", file.content_type, file.contents.len());
```

MediaType::Any lässt das Format offen. Der Aufruf gibt den empfangenen Medientyp und die Dateigröße aus. Für eine PDF-Vorschau lässt sich MediaType::Pdf anfordern.

## features

- **Typisierte Belege** — Angebote, Rechnungen und Gutschriften haben eigene Datentypen. Decimal erhält die Genauigkeit von Preisen, Mengen und Steuersätzen.
- **Abfragen als Stream** — Kontakte und Belege nach Bedarf seitenweise laden und den Stream nach dem gesuchten Treffer beenden.
- **Gemeinsames Anfragelimit** — Worker können die Anfragen pro API-Schlüssel über denselben Cache zählen.
- **Webhooks** — Nach der Signaturprüfung erhält ein Listener etwa bei einer Statusänderung die ID der betroffenen Rechnung.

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

Das Crate braucht Rust ab 1.99, Laravel für Rust 0.7 und die OpenSSL-Entwicklungsbibliotheken. Der API-Schlüssel der Organisation gehört in LEXWARE_OFFICE_API_KEY.
