# Policy-basierte Zugriffssteuerung für Laravel for Go

Rollen, Berechtigungen, Mandantentrennung und nachvollziehbare Entscheidungen für Laravel for Go, auf demselben Schema wie das PHP-Paket laravel-pbac.

## why

Berechtigungsprüfungen wachsen in einer Go-Anwendung genauso in den Code hinein wie in PHP: hier eine Abfrage auf die Rolle, im nächsten Handler ein Vergleich auf die Organisation. Laravel for Go kennt kein globales Gate, an das sich eine zentrale Antwort hängen ließe, also muss die Entscheidung bis in die Policies selbst reichen.

Dieses Paket liefert ihnen diese Antwort. Eine Policy fragt PBAC und behält ihre eigene Regel für jede Fähigkeit, die PBAC noch nicht verwaltet; so lässt sich Fähigkeit für Fähigkeit umstellen. Weil die Migrationen dieselben Namen, Tabellen und Spalten wie laravel-pbac tragen, können eine PHP- und eine Go-Anwendung gegen dieselbe Datenbank autorisieren.

## quickstart

```go
editor, err := pbac.FindOrCreateRole(ctx, "editor")
err = editor.GivePermissionTo(ctx, "posts.update")
err = pbac.AssignRole(ctx, &user, editor)

pbac.Allows(ctx, &user, "posts.update")                       // true, für jeden Beitrag
pbac.Allows(ctx, &user, "posts.update", pbac.TargetOf(&post)) // true
pbac.Inspect(ctx, &user, "posts.update")                      // *Decision samt Entscheidungsweg
```

Jedes Modell kann Rollen tragen: Das Paket liest dessen Morph-Typ und Primärschlüssel, ohne Einbettung oder Interface.

## features

- **Rollen und Berechtigungen** — Vergaben gelten für alle Modelle oder für ein einzelnes Zielmodell, mit Integer-, UUID- oder ULID-Schlüsseln.
- **Mandantentrennung** — die Organisation reist im Context mit, sodass ein Geltungsbereich mit seinem Context endet und nie in eine andere Anfrage überläuft.
- **Einbindung in Policies** — pbac.Ability und pbac.AbilityOr liefern eine fertige auth.Ability; Fähigkeiten ohne Berechtigungszeile bleiben bei der eigenen Regel.
- **Cache je Anfrage** — wiederholte Prüfungen innerhalb einer Anfrage, eines Jobs oder Befehls kosten nichts, und jeder Schreibvorgang über das Paket verwirft sie.
- **Nachvollziehbare Entscheidungen** — jede Entscheidung trägt ihren Grund und die Schritte dahin, in Produktion geschwärzt; strukturiertes Logging über slog ist optional.
- **Konfigurierbares Schema** — Tabellennamen, Spaltennamen und Schlüsseltypen, gelesen beim Ausführen der Migrationen.
- **Gemeinsame Datenbank mit laravel-pbac** — dieselben Tabellen, dieselben Migrationsnamen; abzustimmen ist nur der Morph-Typ.

## scope

Einen Gate-Hook gibt es nicht, denn Laravel for Go prüft Fähigkeiten über Policy-Funktionen: Eine Policy muss pbac.Ability oder pbac.AbilityOr aufrufen, um eine Antwort zu bekommen. Der Cache lebt nur für eine Arbeitseinheit und hat keinen gemeinsamen Store dahinter. Wird ein Modell mit Rollen gelöscht, bleiben seine Rollenzuweisungen stehen, weil kein Fremdschlüssel eine polymorphe Spalte erreicht; sie lassen sich beim Löschen mit pbac.SyncRoles entfernen oder regelmäßig aufräumen.

Wer von spatie/laravel-permission umsteigt, findet einen optionalen Konsolenbefehl für die Datenübernahme und einen eigenen Leitfaden zu den Unterschieden.

## install

```bash
go get github.com/kirchDev/laravel-go-pbac
```

```go
// bootstrap/app.go
Packages: []laravel.Package{pbac.New()},
```

Die Migrationen laufen beim nächsten laravel migrate mit den eigenen. Tabellennamen, Spaltennamen und Schlüsseltypen gehören vorher in die Konfiguration, weil die Migrationen sie fest ins Schema schreiben.
