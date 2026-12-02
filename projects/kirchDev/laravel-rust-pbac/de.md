# Policy-basierte Zugriffssteuerung für laravel-rust

Rollen und Berechtigungen für laravel-rust-Anwendungen, mit Mandantentrennung, einem Cache je Anfrage und einem Entscheidungsweg hinter jeder Prüfung. Das Schema teilt das Crate mit dem PHP-Paket laravel-pbac, sodass eine Rust- und eine PHP-Anwendung gegen dieselbe Datenbank autorisieren können.

## why

Sobald eine Anwendung mehr als eine Rolle kennt, wachsen die Berechtigungsprüfungen in den Code hinein: hier eine Abfrage auf die Rolle, dort ein Vergleich auf die Organisation, dazu die eine oder andere Sonderregel. Wer später beantworten soll, warum ein Benutzer etwas darf, muss die halbe Anwendung lesen.

Dieses Crate bündelt die Entscheidung in einem Service. laravel-rust hat kein globales Gate, also fragt eine Policy über Pbac::access nach und behält ihre eigene Regel für jede Fähigkeit, die keine Berechtigungszeile nennt. Vorhandene Policies entscheiden weiter, bis eine Berechtigung übernimmt.

## quickstart

```rust
use laravel_pbac::{HasRoles, Pbac, Role, Target};

let editor = Role::find_or_create("editor", None).await?;
editor.give_permission_to("posts.update", None).await?;
user.assign_role(&editor).await?;

let pbac = laravel::resolve::<Pbac>().await?;
pbac.allows(&user, "posts.update", None).await?;                    // true
pbac.allows(&user, "posts.update", Some(Target::of(&post))).await?; // true: die Freigabe gilt für jeden Beitrag
pbac.inspect(&user, "posts.update", None).await?;                   // Some(Decision) samt Entscheidungsweg
```

Jedes #[model] trägt Rollen über das Trait HasRoles, ohne Derive und ohne Attribut. Eine Freigabe kann statt aller Modelle auch ein einzelnes betreffen.

## features

- **Mandantentrennung** — organisationsgebundene Rollen gelten innerhalb von with_organisation zusätzlich zu den globalen; der Geltungsbereich hängt am Task, endet mit dem umschlossenen Future und läuft nie in eine andere Anfrage über.
- **Policy-Anbindung** — Pbac::access liefert ein Access von laravel-rust, das eine #[policy]-Methode direkt zurückgeben kann.
- **Entscheidungs-Cache je Anfrage** — wiederholte Prüfungen innerhalb einer Anfrage kosten nichts; jeder Schreibvorgang über das Crate verwirft den Cache, und Queue-Jobs oder Befehle können ihn ebenfalls nutzen.
- **Nachvollziehbare Entscheidungen** — jede Entscheidung trägt einen Grund-Code und die Schritte dorthin, in Produktion geschwärzt, auf Wunsch strukturiert protokolliert, nur Ablehnungen oder alle.
- **Befehle für den Start** — pbac:role:assign und pbac:role:revoke vergeben und entziehen Rollen auf der Kommandozeile, sodass der erste Administrator eine Datenoperation ist und keine Migration; sind Organisationen aktiviert, wird der Geltungsbereich immer angegeben, nie erraten.
- **Konfigurierbares Schema** — Tabellennamen, Spaltennamen und Schlüsseltypen als Integer, UUID oder ULID; der Provider prüft die Namen beim Start, sodass ein unbrauchbarer das Deployment stoppt statt der ersten Anfrage.
- **Gemeinsame Datenbank mit laravel-pbac** — gleiche Tabellen, gleiche Migrationsnamen, daher kann jede der beiden Anwendungen zuerst migrieren; abzustimmen ist nur der Morph-Typ der Benutzer.

## scope

Das Crate gibt sich nicht als Gate aus. Policies fragen es ausdrücklich, und eine Fähigkeit ohne Berechtigungszeile bleibt unentschieden, damit die eigenen Regeln weiter greifen; wer manage_existing_permissions_only abschaltet, verweigert solche Fähigkeiten stattdessen. Die Suche einer Rolle nach Namen überschreitet nie den Geltungsbereich: Sind Organisationen aktiviert, schlägt sie außerhalb von with_organisation fehl, statt still eine gleichnamige globale Rolle zu greifen.

Wird ein Benutzer gelöscht, verschwinden seine Rollenzuweisungen nicht automatisch, weil die polymorphe Seite keinen Fremdschlüssel hat, über den gelöscht werden könnte. Sie gehören beim Löschen mit entfernt oder regelmäßig aufgeräumt.

## install

```bash
cargo add laravel-rust-pbac
```

Einen eigenen Datenbanktreiber bringt das Crate nicht mit; es nutzt den, den die Anwendung in laravel-rust aktiviert. Danach wird der Provider registriert, der Konfiguration, Migrationen, beide Befehle, den Cache je Anfrage und den Pbac-Service mitbringt:

```rust
use laravel::prelude::*;

fn main() -> ExitCode {
    Application::configure()
        .with_providers(|providers| {
            providers.add(laravel_pbac::PbacServiceProvider);
        })
        .run()
}
```

Die Migrationen laufen beim nächsten migrate mit den eigenen. Tabellennamen, Spaltennamen und Schlüsseltypen gehören vorher in die Konfiguration, weil die Migrationen sie fest ins Schema schreiben.
