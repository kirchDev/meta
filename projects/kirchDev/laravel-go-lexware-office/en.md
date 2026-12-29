# Lexware Office for Laravel in Go

Look up outstanding balances, issue invoices and handle signed webhooks. Handlers, jobs and console commands can all get the client from the Laravel context.

## why

A job needs to go through every open voucher for an organisation. The API returns one page at a time, and other workers use the same API key. The client fetches the next page on demand and coordinates the request limit through a shared cache.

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

- **Voucher search** — Filter by status, document type, contact or date range and iterate over the results with range.
- **Decimal values** — Amounts, quantities and tax rates retain their decimal places when read and written.
- **Sales documents** — Create draft quotations and invoices, finalise them and download the files.
- **Status changes** — The webhook receiver verifies the signature and passes the event to registered listeners.

## scope

Lexware returns at most 10,000 entries per voucher list query. Split larger exports into several date ranges.

## install

```bash
go get github.com/kirchDev/laravel-go-lexware-office
```

The package requires Go 1.27 or later and Laravel for Go. Add lexwareoffice.New() to Packages in bootstrap/app.go and set LEXWARE_OFFICE_API_KEY to the organisation’s API key.
