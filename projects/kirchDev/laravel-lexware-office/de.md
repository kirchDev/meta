# API-Client für Lexware Office in Laravel

Mit laravel-lexware-office legst du Kontakte und Rechnungen in Lexware Office (früher lexoffice) an, lädst Belege herunter und reagierst auf Änderungen am Rechnungsstatus.

## why

Ein Shop erfasst die Bestellung, die Rechnung entsteht in Lexware Office. Später braucht der Shop das PDF und den aktuellen Zahlungsstatus.

Der Client verbindet beide Seiten über die API und prüft eingehende Webhooks, bevor ein Listener darauf reagiert.

## quickstart

```php
use KirchDev\LexwareOffice\Facades\LexwareOffice;

$invoice = LexwareOffice::invoices()->get($invoiceId);
$gross = $invoice->totalPrice->totalGrossAmount?->value;
```

Liefert Lexware einen Bruttobetrag, steht er in $gross als exakter Dezimalwert in Textform. Fehlt der Betrag, bleibt $gross null.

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
composer require kirchdev/laravel-lexware-office
```

Das Paket braucht PHP ab 8.4 mit OpenSSL und Laravel 13. Den API-Schlüssel deiner Organisation trägst du als LEXWARE_OFFICE_API_KEY ein.
