# Headless CMS auf Laravel-Basis

contentstash verwaltet Inhalte in einer Laravel-Anwendung und stellt sie über eine REST-API bereit. Inhaltstypen legst du im Dashboard an.

## why

Viele Headless CMS bringen eine eigene technische Basis mit. Wer bereits mit Laravel arbeitet, muss dann ein zweites System betreiben und erweitern.

contentstash nutzt die Mittel von Laravel. Ein Inhaltstyp ist ein Eloquent-Modell, Änderungen am Schema sind Migrationen und den Zugriff regeln Policies. Entstanden ist das CMS für eine Bachelorarbeit, die Optimierungsstrategien für Headless CMS vergleicht.

## features

- **Inhaltstypen im Dashboard** — Du legst Felder für Texte, Zahlen, Wahrheitswerte, Zeitpunkte und JSON fest. contentstash erzeugt daraus das Modell.
- **Migrationen** — Wird ein Inhaltstyp angelegt, geändert oder gelöscht, schreibt contentstash eine Migrationsdatei und führt sie aus.
- **REST-API** — Für jeden Inhaltstyp gibt es Endpunkte zum Lesen, Anlegen, Ändern und Löschen.
- **Rollen und Rechte** — Die Rechte vergibst du je Inhaltstyp und Aktion. Über die Gastrolle lassen sich Inhalte auch ohne Anmeldung lesen.
- **Eigene Feldtypen** — Weitere Feldtypen schreibst du als PHP-Klasse und registrierst sie in deiner Anwendung.

## scope

contentstash liefert nur Daten aus. Die Darstellung übernimmt deine Anwendung. Eigene Rollen lassen sich noch nicht anlegen. Du kannst aber die Rechte der vorhandenen Systemrollen anpassen.

Ein fertiges Paket auf Packagist gibt es nicht. Zum Ausprobieren enthält das Repository eine Beispielanwendung.
