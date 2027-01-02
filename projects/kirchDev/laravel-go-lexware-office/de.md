# API-Client für Lexware Office in Laravel for Go

Mit laravel-go-lexware-office legst du Kontakte und Rechnungen in Lexware Office (früher lexoffice) an, lädst Belege herunter und reagierst auf Änderungen am Rechnungsstatus.

## why

Ein Job soll alle offenen Belege einer Organisation durchgehen. Die API liefert die Treffer seitenweise, und andere Worker nutzen denselben API-Schlüssel.

Der Client lädt die nächste Seite bei Bedarf und stimmt das Anfragelimit über einen gemeinsamen Cache ab.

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
go get github.com/kirchDev/laravel-go-lexware-office
```

```go
// bootstrap/app.go
Packages: []laravel.Package{lexwareoffice.New()},
```

Das Paket braucht Go ab 1.27. Den API-Schlüssel deiner Organisation trägst du als LEXWARE_OFFICE_API_KEY ein.
