# Inbox und Zustellregeln für Benachrichtigungen in Laravel for Go

laravel-go-notification-delivery speichert Benachrichtigungen mit Lesestatus. Empfänger wählen ihre Kanäle, und das Paket prüft vor dem Versand, welche davon genutzt werden.

## why

Für eine Benachrichtigungsglocke reicht der Versand allein nicht. Nachrichten müssen gespeichert und als gelesen markiert werden, und Empfänger möchten selbst festlegen, wofür sie eine E-Mail bekommen. Viele Anwendungen bauen diesen Teil jedes Mal neu.

Das Paket ergänzt ihn in Laravel for Go. Deine Nachrichten bleiben normale Benachrichtigungen des Frameworks, und du verschickst sie mit delivery.Send.

## quickstart

```go
err := delivery.Send(ctx, notifications.MemberInvited{Organisation: org}, user)

unread, err := delivery.CountUnread(ctx, user) // 1
```

Die Benachrichtigung steht danach in der Inbox. Ob im offenen Tab ein Hinweis erscheint und eine E-Mail verschickt wird, hängt vom Typ der Benachrichtigung und den Einstellungen des Empfängers ab.

## features

- **Inbox mit Lesestatus** — Benachrichtigungen bleiben gespeichert. Empfänger können sie einzeln oder alle zusammen als gelesen markieren.
- **Einstellungen je Empfänger** — Kanäle lassen sich für einen Benachrichtigungstyp oder eine Gruppe von Typen wählen. Ohne eigene Auswahl gilt die Vorgabe des Typs.
- **Prüfung vor dem Versand** — Das Paket prüft, ob ein Kanal verfügbar oder fest vorgegeben ist und was der Empfänger eingestellt hat. Danach kann eine eigene Regel entscheiden, etwa für Ruhezeiten.
- **Verzögerte Zustellung** — Eine Regel kann zum Beispiel E-Mails zurückhalten. Ein Job verschickt sie später, falls die Benachrichtigung dann noch ungelesen ist.
- **Eigene Kanäle** — Inbox, Hinweis im offenen Tab und E-Mail sind enthalten. Push, SMS und andere Kanäle kannst du ergänzen.
- **Aktuelle Glocke** — Ein Broadcast aktualisiert die Glocke in offenen Tabs, auch wenn der Empfänger den Hinweis abgeschaltet hat.
- **Gemeinsame Datenbank** — Eine PHP-Anwendung mit laravel-notification-delivery und eine Go-Anwendung können dieselbe Inbox nutzen. Schema-Einstellungen, Modellnamen und Typschlüssel müssen dafür übereinstimmen.

## scope

Routen und Oberfläche baust du selbst. Zum Auflisten, Markieren und Speichern der Einstellungen bringt das Paket Funktionen mit. Alte Benachrichtigungen löscht es erst, wenn du Fristen festlegst und den Befehl notification-delivery:prune einplanst.

Ohne eigene Regel wird nichts zurückgehalten. Zusammen mit laravel-go-device-sessions kannst du eine mitgelieferte Regel einschalten, die E-Mails verzögert, solange der Empfänger gerade aktiv ist.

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

Das Paket braucht Go ab 1.27. Lege Tabellennamen und Schlüsseltypen fest, bevor du laravel migrate ausführst, weil sie fest ins Schema übernommen werden.
