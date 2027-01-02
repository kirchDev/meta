# Remember-Me je Gerät für Laravel, mit Geräteliste

laravel-device-sessions speichert für jedes Gerät ein eigenes Remember-Me-Token. Benutzer sehen, wo sie angemeldet sind, und können einzelne Geräte widerrufen.

## why

Laravel speichert ein Remember-Me-Token je Benutzer, das sich alle Browser teilen. Geht ein Laptop verloren, lässt sich sein Token nicht einzeln widerrufen. Eine Liste der angemeldeten Geräte gibt es auch nicht.

Das Paket ordnet jedes Token einem Gerät zu, das es an einem Cookie erkennt. Deine Login-Controller bleiben unverändert, und die Geräteliste füllt sich bei der Nutzung.

## quickstart

```php
use KirchDev\DeviceSessions\Actions\{ListUserDevices, RevokeUserDevice, RevokeOtherUserDevices, UpdateUserDeviceName};

$devices = app(ListUserDevices::class)->execute($user);          // aktive Geräte, zuletzt genutzte zuerst
app(RevokeUserDevice::class)->execute($user, $deviceId);         // ein Gerät widerrufen
app(RevokeOtherUserDevices::class)->execute($user, $currentId);  // nur das aktuelle Gerät behalten
app(UpdateUserDeviceName::class)->execute($user, $deviceId, 'Arbeitslaptop');
```

Die Aufrufe verwendest du in deinen eigenen Controllern. Über $user->currentDevice() erkennst du das aktuelle Gerät und kannst es in der Liste kennzeichnen.

## features

- **Token je Gerät** — Jedes Gerät hat ein aktives Remember-Me-Token, das bei der Anmeldung erneuert wird. Wer sich abmeldet, bleibt auf anderen Geräten angemeldet.
- **Geräteliste** — Zu jedem Gerät werden Name, Betriebssystem, gekürzte IP-Adresse und letzter Zugriff gespeichert. Benutzer können Geräte umbenennen und einzeln oder gemeinsam widerrufen.
- **Gekürzte IP-Adressen** — Standardmäßig wird von einer IPv4-Adresse nur das /24-Netz gespeichert, von einer IPv6-Adresse nur das /48-Netz.
- **Zwei-Faktor-Anmeldung** — Mit Laravel Fortify bleibt das Gerät auch während der Code-Abfrage zugeordnet. Für andere Abläufe schreibst du eine eigene Anbindung.
- **Eigene Implementierungen** — Geräteerkennung, Cookies, IP-Kürzung und Token-Hashing lassen sich durch eigenen Code ersetzen.
- **Event beim Zugriff** — DeviceTouched meldet den letzten Zugriff eines Geräts, standardmäßig höchstens einmal pro Minute. Damit kannst du zum Beispiel ein eigenes Feld am Benutzer aktualisieren.

## scope

Ein Widerruf beendet Remember-Me, aber keine offene Session. Sollen andere Browser sofort abgemeldet werden, rufst du Auth::logoutOtherDevices() auf; das Paket widerruft dann auch deren Geräte.

Routen und Oberfläche baust du selbst. Widerrufene Geräte löscht der Befehl device-sessions:prune, den du selbst einplanst.

## install

```bash
composer require kirchdev/laravel-device-sessions
php artisan vendor:publish --tag=device-sessions-config
php artisan vendor:publish --tag=device-sessions-migrations
php artisan migrate
```

```php
// config/auth.php
'providers' => [
    'users' => [
        'driver' => 'device-aware-eloquent', // vorher 'eloquent'
        'model' => App\Models\User::class,
    ],
],
```

Das Paket braucht PHP ab 8.4 und Laravel 13. Prüfe vor der Migration Tabellennamen und Schlüsseltypen in config/device-sessions.php, weil sie fest ins Schema übernommen werden. Danach ergänzt du das Trait HasDeviceSessions in deinem User-Modell und die Middleware TrackAuthenticatedUserDevice auf den Routen für angemeldete Benutzer.
