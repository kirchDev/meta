# API client for Lexware Office in Laravel

With laravel-lexware-office you create contacts and invoices in Lexware Office (formerly lexoffice), download documents and react to invoice status changes.

## why

A shop takes the order and Lexware Office issues the invoice. The shop later needs the PDF and the current payment status.

The client connects the two through the API and verifies incoming webhooks before a listener acts on them.

## quickstart

```php
use KirchDev\LexwareOffice\Facades\LexwareOffice;

$invoice = LexwareOffice::invoices()->get($invoiceId);
$gross = $invoice->totalPrice->totalGrossAmount?->value;
```

If Lexware returns a gross amount, $gross holds its exact decimal representation as a string. Otherwise $gross is null.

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
composer require kirchdev/laravel-lexware-office
```

The package requires PHP 8.4 or later with OpenSSL and Laravel 13. Set LEXWARE_OFFICE_API_KEY to the API key of your organisation.
