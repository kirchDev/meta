# Lexware Office aus Laravel ansprechen

Legt Kontakte und Rechnungen in Lexware Office an, lädt Belege herunter und meldet Änderungen am Rechnungsstatus als Laravel-Events.

## why

Eine Bestellung wird im Shop erfasst, die Rechnung in Lexware Office geschrieben. Der Shop braucht später das PDF und den aktuellen Zahlungsstatus. Der Client verbindet die beiden Seiten über die API und prüft eingehende Webhooks, bevor ein Listener darauf reagiert.

## quickstart

```php
use KirchDev\LexwareOffice\Facades\LexwareOffice;

$invoice = LexwareOffice::invoices()->get($invoiceId);
$gross = $invoice->totalPrice->totalGrossAmount?->value;
```

Liefert Lexware einen Bruttobetrag, steht er in $gross als exakter Dezimalwert in Textform. Fehlt der Betrag, bleibt $gross null.

## features

- **Verkaufsbelege** — Angebote, Rechnungen und Gutschriften als Entwurf anlegen oder direkt abschließen. Für den Download stehen je nach Beleg PDF und E-Rechnung zur Verfügung.
- **Buchhaltung** — Belege erfassen, Dateien anhängen und Zahlungen zu einem Beleg abrufen.
- **Gemeinsames Anfragelimit** — Worker mit demselben API-Schlüssel zählen ihre Anfragen über einen gemeinsamen Cache.
- **Webhooks** — Bei einer Statusänderung erhält der Listener mit InvoiceStatusChanged die ID der betroffenen Rechnung.

## scope

Ein Webhook kann mehrfach eintreffen. Der Listener entscheidet, welche Folgeaktion für die jeweilige Rechnung noch aussteht.

## install

```bash
composer require kirchdev/laravel-lexware-office
```

Das Paket braucht PHP ab 8.4 mit OpenSSL und Laravel 13. Laravel registriert den Service Provider automatisch. Der API-Schlüssel der Organisation gehört in LEXWARE_OFFICE_API_KEY.
