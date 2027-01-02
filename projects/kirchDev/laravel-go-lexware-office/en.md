# API client for Lexware Office in Laravel for Go

With laravel-go-lexware-office you create contacts and invoices in Lexware Office (formerly lexoffice), download documents and react to invoice status changes.

## why

A job needs to go through every open voucher of an organisation. The API returns one page at a time, and other workers use the same API key.

The client fetches the next page on demand and coordinates the request limit through a shared cache.

## quickstart

```go
client := lexwareoffice.From(ctx)
open, err := client.Voucherlist.List(ctx, lexwareoffice.VoucherlistOptions{
	Statuses: []lexwareoffice.VoucherStatus{lexwareoffice.VoucherStatusOpen},
})
if err != nil {
	return err
}
for entry, err := range open {
	if err != nil {
		return err
	}
	if entry.OpenAmount != nil {
		fmt.Println(entry.ID, *entry.OpenAmount)
	}
}
```

The loop prints the ID and outstanding amount for each open voucher that reports a balance. Fetching another page can fail, so the loop checks err again.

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
go get github.com/kirchDev/laravel-go-lexware-office
```

```go
// bootstrap/app.go
Packages: []laravel.Package{lexwareoffice.New()},
```

The package requires Go 1.27 or later. Set LEXWARE_OFFICE_API_KEY to the API key of your organisation.
