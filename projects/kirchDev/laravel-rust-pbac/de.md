# Rollen und Berechtigungen für Laravel for Rust, global oder je Team

Mit laravel-rust-pbac vergibst du Rollen für die ganze Anwendung, eine Organisation oder ein Team. Deine Policies fragen das Paket, ob ein Zugriff erlaubt ist.

## why

Jemand ist Mitglied in einem Team, leitet ein anderes und darf im Rest der Organisation nur lesen. Sind solche Regeln über Handler und Policies verteilt, lässt sich später schwer beantworten, warum ein Zugriff erlaubt war.

laravel-rust-pbac speichert Rollen und Berechtigungen in der Datenbank und beantwortet die Prüfungen aus deinen Policies. Was dort nicht als Berechtigung angelegt ist, entscheidet weiterhin deine eigene Regel. So kannst du eine bestehende Anwendung schrittweise umstellen.

## quickstart

```rust
use laravel_pbac::{HasRoles, Pbac, Place, Role, Target, with_contexts};

let member = Role::find_or_create("member", Place::of(&team)).await?;
member.give_permission_to("repositories.write", None).await?;
dana.assign_role(&member, Place::of(&team)).await?;

let pbac = laravel::resolve::<Pbac>().await?;
let target = Target::of(&repository).in_contexts([&team]);
with_contexts([&team], pbac.allows(&dana, "repositories.write", Some(target))).await?; // true
```

Dana ist Mitglied des Teams und darf deshalb in dessen Repositories schreiben. Mit with_contexts gibst du an, in welchem Kontext geprüft wird.

## features

- **Rollen je Kontext** — Eine Rolle gilt überall oder gehört zu einer Organisation, einem Team oder einem anderen Modell. Zwei Teams können je eine Rolle member mit unterschiedlichen Berechtigungen haben.
- **Begrenzte Berechtigungen** — Eine Berechtigung lässt sich auf einen einzelnen Datensatz begrenzen oder an eine Bedingung knüpfen, zum Beispiel nur für eigene Beiträge.
- **Regeln für alle** — Gespeicherte Regeln verbieten oder erlauben etwas unabhängig von der Rolle. Ein Verbot gilt auch für Administratoren und lässt sich ohne Deployment abschalten.
- **Vererbung über Teams** — Ist die Vererbung aktiviert, gibt ein Team seine Rollen an die Mitglieder weiter, auf Wunsch nur an die Teamleitung.
- **Begründete Entscheidungen** — Zu jeder Entscheidung kannst du den Grund und die einzelnen Schritte abrufen. In Produktion sind die Details standardmäßig ausgeblendet.
- **Cache je Anfrage** — Wiederholte Prüfungen nutzen gemerkte Ergebnisse. Eine entzogene Berechtigung wirkt spätestens bei der nächsten Anfrage.
- **Gemeinsame Datenbank** — Eine PHP-Anwendung mit laravel-pbac und eine Rust-Anwendung können dieselben Rollen und Berechtigungen nutzen. Schema-Einstellungen und Modellnamen müssen dafür übereinstimmen.

## scope

Berechtigungen vergibst du über Rollen; eine direkte Vergabe an einzelne Benutzer und Wildcards gibt es nicht. Welches Team zu welcher Organisation gehört, weiß das Paket nicht. Deine Anwendung gibt bei jeder Prüfung an, welcher Kontext zählt.

## install

```bash
cargo add laravel-rust-pbac
```

```rust
use laravel::prelude::*;

let app = Application::configure().with_providers(|providers| {
    providers.add(laravel_pbac::PbacServiceProvider);
});
```

Das Paket braucht Rust ab 1.99. Den Datenbanktreiber aktivierst du in deiner Anwendung über laravel-rust. Lege Tabellennamen und Schlüsseltypen vor der ersten Migration fest, weil sie fest ins Schema übernommen werden.
