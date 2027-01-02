# Remember-Me je Gerät für Laravel for Go, mit Geräteliste

laravel-go-device-sessions speichert für jedes Gerät ein eigenes Remember-Me-Token. Benutzer sehen, wo sie angemeldet sind, und können einzelne Geräte widerrufen.

## why

Laravel for Go speichert ein Remember-Me-Token je Benutzer, das sich alle Browser teilen. Geht ein Laptop verloren, lässt sich sein Token nicht einzeln widerrufen. Eine Liste der angemeldeten Geräte gibt es auch nicht.

Das Paket ordnet jedes Token einem Gerät zu, das es an einem Cookie erkennt. Deine Login-Handler bleiben unverändert, und die Geräteliste füllt sich bei der Nutzung.

## quickstart

```go
s := devicesessions.From(r)
userID := auth.ID(r)

devices, err := s.List(r, userID)                                  // aktive Geräte, zuletzt genutzte zuerst
ok, err := s.Revoke(r, userID, deviceID)                           // ein Gerät widerrufen
err = s.RevokeOthers(r, userID, devicesessions.CurrentDeviceID(r)) // nur das aktuelle Gerät behalten
device, err := s.Rename(r, userID, deviceID, "Arbeitslaptop")
```

Die Aufrufe verwendest du in deinen eigenen Handlern. Über CurrentDeviceID erkennst du das aktuelle Gerät und kannst es in der Liste kennzeichnen.

## features

- **Token je Gerät** — Jedes Gerät hat ein aktives Remember-Me-Token, das bei der Anmeldung erneuert wird. Wer sich abmeldet, bleibt auf anderen Geräten angemeldet.
- **Geräteliste** — Zu jedem Gerät werden Name, Betriebssystem, gekürzte IP-Adresse und letzter Zugriff gespeichert. Benutzer können Geräte umbenennen und einzeln oder gemeinsam widerrufen.
- **Gekürzte IP-Adressen** — Standardmäßig wird von einer IPv4-Adresse nur das /24-Netz gespeichert, von einer IPv6-Adresse nur das /48-Netz.
- **Zwei-Faktor-Anmeldung** — Bei der eingebauten Zwei-Faktor-Anmeldung bleibt das Gerät auch während der Code-Abfrage zugeordnet. Einen eigenen Ablauf bindest du mit BindDevice an.
- **Eigene Implementierungen** — Geräteerkennung, Cookies, IP-Kürzung und Token-Hashing lassen sich durch eigenen Code ersetzen.
- **Event beim Zugriff** — DeviceTouched meldet den letzten Zugriff eines Geräts, standardmäßig höchstens einmal pro Minute. Damit kannst du zum Beispiel ein eigenes Feld am Benutzer aktualisieren.
- **Gemeinsame Datenbank** — Eine PHP-Anwendung mit laravel-device-sessions und eine Go-Anwendung können dieselbe Geräteliste nutzen. Ein Widerruf gilt in beiden; anmelden müssen sich Benutzer in jeder Anwendung einzeln.

## scope

Ein Widerruf beendet Remember-Me, aber keine offene Session. Sollen andere Browser sofort abgemeldet werden, rufst du auth.LogoutOtherDevices auf; das Paket widerruft dann auch deren Geräte.

Routen und Oberfläche baust du selbst. Widerrufene Geräte löscht der Befehl device-sessions:prune, den du selbst einplanst.

## install

```bash
go get github.com/kirchDev/laravel-go-device-sessions
```

```go
// bootstrap/app.go
Packages: []laravel.Package{devicesessions.New[models.User]()},
Users: []laravel.UserProvider{
	laravel.Users[models.User](devicesessions.Users[models.User]{}), // vorher auth.ModelUsers
},
```

Das Paket braucht Go ab 1.27. Ergänze die Middleware devicesessions.Track auf den Routen für angemeldete Benutzer. Lege Tabellennamen und Schlüsseltypen fest, bevor du laravel migrate ausführst, weil sie fest ins Schema übernommen werden.
