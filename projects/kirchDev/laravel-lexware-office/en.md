# Connect Laravel to Lexware Office

Create contacts and invoices in Lexware Office, download documents and receive invoice status changes as Laravel events.

## why

A shop takes the order and Lexware Office issues the invoice. The shop later needs the PDF and the current payment status. The client connects the two through the API and verifies incoming webhooks before a listener acts on them.

## quickstart

```php
use KirchDev\LexwareOffice\Facades\LexwareOffice;

$invoice = LexwareOffice::invoices()->get($invoiceId);
$gross = $invoice->totalPrice->totalGrossAmount?->value;
```

If Lexware returns a gross amount, $gross holds its exact decimal representation as a string. Otherwise $gross is null.

## features

- **Sales documents** — Create quotations, invoices and credit notes as drafts or finalise them straight away. Download a PDF or an electronic invoice where supported.
- **Bookkeeping** — Record vouchers, attach files and look up payments for a voucher.
- **Shared rate limit** — Workers using the same API key count requests through a shared cache.
- **Webhooks** — When the status changes, the InvoiceStatusChanged event gives the listener the ID of the affected invoice.

## scope

A webhook may arrive more than once. The listener decides which follow-up action is still due for that invoice.

## install

```bash
composer require kirchdev/laravel-lexware-office
```

The package requires PHP 8.4 or later with OpenSSL and Laravel 13. Laravel registers the service provider automatically. Set LEXWARE_OFFICE_API_KEY to the organisation’s API key.
