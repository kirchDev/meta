# Lexware Office for Laravel in Rust

Connect Laravel for Rust to Lexware Office. The asynchronous client lets you manage contacts, issue invoices and download the corresponding documents as PDF or XML.

## why

A customer portal needs to offer invoices for download. For an XRechnung, the API can return XML while the PDF serves as a preview. The client returns the file and its media type together so the portal can serve it with the right filename.

## quickstart

```rust
use laravel_lexware_office::{Client, enums::MediaType};

let client = Client::resolve().await?;
let file = client.invoices().download(invoice_id, MediaType::Any).await?;
println!("{} ({} bytes)", file.content_type, file.contents.len());
```

MediaType::Any leaves the format open. The example prints the media type received and the file size. Request MediaType::Pdf for a PDF preview.

## features

- **Typed documents** — Quotations, invoices and credit notes have distinct types. Decimal preserves the precision of prices, quantities and tax rates.
- **Streaming queries** — Fetch contacts and vouchers one page at a time and stop the stream when you find the record you need.
- **Shared rate limit** — Workers can count requests per API key through the same cache.
- **Webhooks** — Once the receiver has verified the signature, a listener can pick up the invoice ID from a status change event.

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

The crate requires Rust 1.99 or later, Laravel for Rust 0.7 and the OpenSSL development libraries. Set LEXWARE_OFFICE_API_KEY to the organisation’s API key.
