# API client for Lexware Office in Laravel for Rust

With laravel-rust-lexware-office you create contacts and invoices in Lexware Office (formerly lexoffice), download documents and react to invoice status changes.

## why

A customer portal needs to offer invoices for download. For an XRechnung, the API can return XML while the PDF serves as a preview.

The client returns the file together with its media type, so the portal can name and serve it correctly.

## quickstart

```rust
use laravel_lexware_office::{Client, enums::MediaType};

let client = Client::resolve().await?;
let file = client.invoices().download(invoice_id, MediaType::Any).await?;
println!("{} ({} bytes)", file.content_type, file.contents.len());
```

MediaType::Any leaves the format open. The example prints the media type received and the file size. Request MediaType::Pdf for a PDF preview.

## features

- **Sales documents** — Quotations, invoices and credit notes can be created as drafts or finalised straight away. Depending on the document, you can download the PDF or the electronic invoice.
- **Bookkeeping** — You can record vouchers, attach files, search the voucher list and look up the payments of a voucher.
- **Loading page by page** — When you iterate over contacts and vouchers, the client fetches the next page only when it is needed.
- **Exact decimal values** — Amounts, quantities and tax rates keep their decimal places when read and written.
- **Shared rate limit** — Workers using the same API key count their requests through a shared cache.
- **Webhooks** — The package verifies the signature and dispatches an event. When an invoice status changes, it contains the ID of the invoice.

## scope

A webhook may arrive more than once. Your listener therefore has to check whether a follow-up action for the invoice is already done. The Lexware voucher list returns at most 10,000 entries per query; split larger exports by date range.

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

The package requires Rust 1.99 or later and the OpenSSL development libraries. Set LEXWARE_OFFICE_API_KEY to the API key of your organisation.
