# Gerätegebundene Login-Sessions für Laravel for Go

Ein Remember-Me-Token je Gerät statt eines einzigen pro Benutzer, mit Geräteliste, gezieltem Abmelden und Umbenennen, auf demselben Schema wie das PHP-Paket laravel-device-sessions.

## why

Ein einziges Remember-Token je Benutzer, in einer Spalte der users-Tabelle, bringt zwei Ärgernisse mit sich: Wer sich auf dem Telefon abmeldet, fliegt auch am Rechner raus, und niemand kann sehen, welche Geräte überhaupt angemeldet sind. Nach einem verlorenen Laptop bleibt nur, das Passwort zu ändern und zu hoffen.

Dieses Paket legt sich um den User-Provider und bindet jedes Remember-Token an eine Gerätezeile und ein Cookie, ohne die Login-Handler anzufassen. Die Geräteliste füllt sich von selbst, einzelne Geräte lassen sich gezielt abmelden. Tabellen und Token-Hashing entsprechen laravel-device-sessions, sodass ein Gerät aus einer PHP-Anwendung auch in der Go-Anwendung auftaucht und umgekehrt.

## quickstart

```go
s := devicesessions.From(r)
userID := auth.ID(r)

devices, err := s.List(r, userID)                                  // aktive Geräte, zuletzt genutzte zuerst
ok, err := s.Revoke(r, userID, deviceID)                           // ein Gerät samt Tokens abmelden
err = s.RevokeOthers(r, userID, devicesessions.CurrentDeviceID(r)) // nur dieses Gerät behalten
device, err := s.Rename(r, userID, deviceID, "Arbeitslaptop")
```

Jede Operation ist eine Methode des Service, die Form der Antwort bleibt also die eigene; CurrentDeviceID markiert das Gerät, auf dem die Anfrage läuft.

## features

- **Gerätegebundenes Remember-Me** — je Gerät ein aktives Token, das bei jeder Anmeldung rotiert.
- **Wo bin ich angemeldet** — aktive Geräte auflisten samt System, sprechendem Namen, maskierter IP und letztem Zugriff; einzeln abmelden, alle anderen abmelden oder umbenennen.
- **Datensparsam** — IP-Adressen werden standardmäßig maskiert, IPv4 auf /24 und IPv6 auf /48.
- **Unabhängig vom Login-Ablauf** — funktioniert unter jedem Login-Handler; BindDevice überbrückt einen Zwei-Faktor-Schritt, damit das Token später am selben Gerät hängt.
- **Austauschbare Bausteine** — Namensauswertung, System-Erkennung, Cookie-Verhalten, IP-Maskierung, Token-Hashing und Geräteauflösung sind Interfaces mit brauchbaren Voreinstellungen.
- **Fügt sich ins vorhandene Schema** — Tabellennamen, der Fremdschlüssel auf den Benutzer und Schlüsseltyp id, uuid oder ulid, damit der Fremdschlüssel auf die bestehende users-Tabelle passt.
- **Ereignisgesteuert** — DeviceTouched kommt bei einem echten, gedrosselten Schreiben des letzten Zugriffs und erlaubt eigene Reaktionen, ohne dass das Paket Annahmen über das übrige Schema trifft.
- **Gemeinsame Datenbank mit laravel-device-sessions** — dieselben Tabellen, dieselben Migrationsnamen, dasselbe Token-Hashing; eine PHP- und eine Go-Anwendung teilen sich Geräte und Tokens.

## scope

Widerrufen beendet Remember-Me, nicht die laufende Session: Der Browser kommt über sein Cookie nicht wieder herein, eine dort noch offene Session läuft aber weiter. Wer andere Browser sofort abmelden will, ruft nach bestätigtem Passwort LogoutOtherDevices auf, das deren Sessions über auth.UpdatePassword beendet. Routen oder Views bringt das Paket nicht mit, und der Befehl zum Aufräumen widerrufener Geräte ist nicht eingeplant; wann er läuft, entscheidet der eigene Schedule.

## install

```bash
go get github.com/kirchDev/laravel-go-device-sessions
```

```go
// bootstrap/app.go
Packages: []laravel.Package{devicesessions.New()},
Users: []laravel.UserProvider{
	laravel.Users[models.User](devicesessions.Users[models.User]{}), // vorher auth.ModelUsers
},
```

Danach kommt devicesessions.Track in die Middleware der angemeldeten Routen. Tabellennamen und Schlüsseltypen gehören vor dem nächsten migrate in die Konfiguration, weil die Migrationen sie fest ins Schema schreiben.
