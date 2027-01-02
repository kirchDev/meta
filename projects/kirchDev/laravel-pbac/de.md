# Rollen und Berechtigungen für Laravel, global oder je Team

Mit laravel-pbac vergibst du Rollen für die ganze Anwendung, eine Organisation oder ein Team. Geprüft wird wie gewohnt mit can().

## why

Jemand ist Mitglied in einem Team, leitet ein anderes und darf im Rest der Organisation nur lesen. Sind solche Regeln über Controller und Policies verteilt, lässt sich später schwer beantworten, warum ein Zugriff erlaubt war.

laravel-pbac speichert Rollen und Berechtigungen in der Datenbank und beantwortet Prüfungen über Laravels Gate. Was dort nicht als Berechtigung angelegt ist, entscheiden weiterhin deine eigenen Gates und Policies. So kannst du eine bestehende Anwendung schrittweise umstellen.

## quickstart

```php
Role::findOrCreate('member', $team)->givePermissionTo('repositories.write');
$dana->assignRole('member', context: $team);

Pbac::inContext([$team, $organisation], fn () => $dana->can('repositories.write', $repository)); // true
```

Dana ist Mitglied des Teams und darf deshalb in dessen Repositories schreiben. Mit inContext() gibst du an, in welchem Kontext geprüft wird.

## features

- **Rollen je Kontext** — Eine Rolle gilt überall oder gehört zu einer Organisation, einem Team oder einem anderen Modell. Zwei Teams können je eine Rolle member mit unterschiedlichen Berechtigungen haben.
- **Begrenzte Berechtigungen** — Eine Berechtigung lässt sich auf einen einzelnen Datensatz begrenzen oder an eine Bedingung knüpfen, zum Beispiel nur für eigene Beiträge.
- **Regeln für alle** — Gespeicherte Regeln verbieten oder erlauben etwas unabhängig von der Rolle. Ein Verbot gilt auch für Administratoren und lässt sich ohne Deployment abschalten.
- **Vererbung über Teams** — Ist die Vererbung aktiviert, gibt ein Team seine Rollen an die Mitglieder weiter, auf Wunsch nur an die Teamleitung.
- **Begründete Entscheidungen** — Zu jeder Entscheidung kannst du den Grund und die einzelnen Schritte abrufen. In Produktion sind die Details standardmäßig ausgeblendet.
- **Cache je Anfrage** — Wiederholte Prüfungen nutzen gemerkte Ergebnisse. Eine entzogene Berechtigung wirkt spätestens bei der nächsten Anfrage.

## scope

Berechtigungen vergibst du über Rollen; eine direkte Vergabe an einzelne Benutzer und Wildcards gibt es nicht. Welches Team zu welcher Organisation gehört, weiß das Paket nicht. Deine Anwendung gibt bei jeder Prüfung an, welcher Kontext zählt.

Für den Umstieg von spatie/laravel-permission gibt es eine Anleitung und einen Befehl, der die Daten übernimmt.

## install

```bash
composer require kirchdev/laravel-pbac
php artisan vendor:publish --tag=pbac-config
php artisan vendor:publish --tag=pbac-migrations
php artisan migrate
```

Das Paket braucht PHP ab 8.4 und Laravel 13. Prüfe vor der Migration die Schlüsseltypen in config/pbac.php, weil sie fest ins Schema übernommen werden. Danach ergänzt du das Trait HasRoles in deinem User-Modell.
