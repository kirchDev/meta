# Zustellregeln und Inbox für Benachrichtigungen in Laravel for Go

Ergänzt gespeicherte Benachrichtigungen mit Lesezustand, Kanalpräferenzen je Empfänger und eine Kette von Prüfungen, die vor dem Versand über die Zustellung entscheidet, auf demselben Schema wie das PHP-Paket laravel-notification-delivery.

## why

Sobald eine Anwendung eine Benachrichtigungsglocke braucht, baut sie diese Schicht selbst, meist mehrfach und jedes Mal etwas anders. Die Benachrichtigungen von Laravel for Go verschicken Nachrichten, führen aber keine Inbox und kennen keine Präferenzen.

Dieses Paket ergänzt nur diese Schicht. Benachrichtigungen bleiben Benachrichtigungen, Kanäle bleiben Kanäle, und die eigene Messages-Methode baut weiterhin die Nachrichten; nur die Entscheidung wechselt den Besitzer. Migrationen und gespeicherter Payload entsprechen laravel-notification-delivery, sodass sich eine PHP- und eine Go-Anwendung eine Inbox teilen können.

## quickstart

```go
delivery.Send(ctx, notifications.MemberInvited{Organisation: org}, user)

delivery.CountUnread(ctx, user) // 1
```

Die Benachrichtigung wird gespeichert, die Glocke aktualisiert sich, der Hinweis erscheint, wenn der Empfänger ihn will, und die Mail geht raus, sofern er nichts anderes eingestellt hat. delivery.Send durchläuft die Prüfungen und reicht die verbleibenden Nachrichten an notification.Send weiter; eine daran vorbei verschickte Benachrichtigung wird weder gespeichert noch geprüft.

## features

- **Persistente Inbox** — Benachrichtigungen bleiben mit Gelesen-Status erhalten, über einen stabilen Typ-Schlüssel, damit Empfänger sie auch später noch finden.
- **Präferenzen auf drei Ebenen** — ein Typ, seine Gruppe oder die Vorgabe des Typs bestimmen die Kanäle; gespeichert werden nur Abweichungen, neue Typen brauchen also kein Backfill.
- **Prüfungen vor dem Versand** — Verfügbarkeit, gesperrte Kanäle, die Wahl des Empfängers und eine eigene Unterdrückungsregel entscheiden in fester Reihenfolge.
- **Erweiterbare Kanäle** — Inbox, Live und Mail sind enthalten; delivery.NewChannel ergänzt Push, SMS oder beliebige weitere.
- **Aufschiebbare Zustellung** — ein zurückgehaltener Kanal fällt aus dem Versand, ein Job prüft ihn später erneut und stellt nur zu, wenn die Nachricht dann noch ungelesen ist.
- **Ein Broadcast für Glocke und Hinweis** — dasselbe Ereignis trägt den Datenabgleich und die Unterbrechung, sodass die Glocke auch bei abgeschaltetem Hinweis aktuell bleibt.
- **Konfigurierbares Schema** — Tabellennamen, die Morph-Schlüsselspalte und Schlüsseltypen lassen sich an die Anwendung anpassen.
- **Gemeinsame Datenbank mit laravel-notification-delivery** — dieselben Tabellen, dieselben Migrationsnamen; abzustimmen ist nur der Morph-Typ.

## scope

Das Paket liefert weder Routen noch eine Oberfläche. Listen, Markieren und Präferenzen sind Funktionen, die aus den eigenen Handlern aufgerufen werden. Was ein ungünstiger Moment ist, entscheidet es ebenfalls nicht: Die Unterdrückungsregel hält nichts zurück, bis die anwesenheitsbasierte Regel eingeschaltet ist, die die Gerätetabelle von laravel-go-device-sessions liest, oder eine eigene eingesetzt wird. Auch das Aufräumen löscht standardmäßig nichts; beide Aufbewahrungsfristen sind anfangs nicht gesetzt.

## install

```bash
go get github.com/kirchDev/laravel-go-notification-delivery
```

```go
// bootstrap/app.go
Packages: []laravel.Package{
	delivery.New(func(cfg *delivery.Config) {
		cfg.Types = append(cfg.Types, notifications.MemberInvitedType)
	}),
},
Morphs: []any{models.User{}}, // jedes Modell, das Benachrichtigungen empfängt
```

Tabellennamen, die Morph-Schlüsselspalte und Schlüsseltypen gehören vor dem nächsten migrate in die Konfiguration, weil die Migrationen sie fest ins Schema schreiben.
