# Lexware Office für Laravel in Go

Fragt offene Posten ab, schreibt Rechnungen und verarbeitet signierte Webhooks. Der Client steht in Handlern, Jobs und Konsolenbefehlen über den Laravel-Kontext bereit.

## why

Ein Job soll alle offenen Belege einer Organisation durchgehen. Die API liefert die Treffer seitenweise, und andere Worker nutzen denselben API-Schlüssel. Der Client lädt die nächste Seite bei Bedarf und stimmt das Anfragelimit über einen gemeinsamen Cache ab.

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

Die Schleife gibt für jeden offenen Beleg mit Restbetrag die ID und den Betrag aus. Auch beim Nachladen einer Seite kann ein Fehler auftreten, deshalb prüft die Schleife err erneut.

## features

- **Belegsuche** — Nach Status, Belegart, Kontakt oder Zeitraum filtern und die Treffer direkt mit range durchlaufen.
- **Dezimalwerte** — Beträge, Mengen und Steuersätze behalten beim Lesen und Schreiben ihre Nachkommastellen.
- **Verkaufsbelege** — Angebote und Rechnungen als Entwurf anlegen, abschließen und als Datei abrufen.
- **Statusänderungen** — Der Webhook-Empfänger prüft die Signatur und reicht das Ereignis an registrierte Listener weiter.

## scope

Lexware liefert höchstens 10.000 Einträge pro Abfrage der Belegliste. Für größere Exporte lässt sich der Zeitraum in mehrere Abfragen aufteilen.

## install

```bash
go get github.com/kirchDev/laravel-go-lexware-office
```

Das Paket setzt Go ab 1.27 und Laravel für Go voraus. In bootstrap/app.go wird lexwareoffice.New() in die Liste der Packages aufgenommen. LEXWARE_OFFICE_API_KEY enthält den API-Schlüssel der Organisation.
