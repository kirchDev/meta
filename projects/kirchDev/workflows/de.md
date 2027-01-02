# Wiederverwendbare GitHub-Actions-Workflows für viele Repositories

In diesem Repository liegen gemeinsame GitHub-Actions-Workflows für Tests, Releases und Deployments. Andere Repositories rufen sie auf und brauchen dafür nur wenige Zeilen eigene Konfiguration.

## why

Die Workflows wurden früher aus einer Vorlage in jedes neue Repository kopiert und danach einzeln angepasst. Eine Auswertung fand den CI-Workflow in 25 Repositories in 24 verschiedenen Fassungen. Jede Korrektur musste in allen Kopien nachgezogen werden.

Jetzt steht der gemeinsame Teil an einer Stelle. Eine Korrektur erreicht die anderen Repositories, sobald sie auf die neue Version aktualisieren.

## quickstart

```yaml
on:
  push:
    branches: [dev, stage]

jobs:
  promotion-pr:
    uses: kirchDev/workflows/.github/workflows/_promotion-pr.yml@<commit-sha>
```

Nach jedem Push auf dev öffnet oder aktualisiert dieser Aufruf einen Pull Request in den nächsten Branch.

## features

- **Tests und Prüfungen** — Es gibt fertige Workflows für Node, Laravel, Go, Rust, Gradle und OpenTofu sowie für CodeQL, Lighthouse und Playwright.
- **Veröffentlichung** — Weitere Workflows veröffentlichen Pakete auf npm und crates.io, bauen Terraform-Provider und deployen über Laravel Forge.
- **Promotion-Pull-Request** — Der Workflow erkennt am Branch stage, ob Änderungen von dev direkt nach main oder zuerst nach stage gehen.
- **Übersprungene Läufe** — Wurde derselbe Dateistand schon erfolgreich geprüft, können die Prüfungen entfallen.
- **Feste Versionen** — Jeder Aufruf verweist auf einen bestimmten Commit. Änderungen werden erst mit einem Update im aufrufenden Repository wirksam.
- **Benannte Secrets** — Ein Aufruf übergibt nur die Secrets, die der jeweilige Workflow braucht.

## scope

Die Workflows richten sich nach dem Branch-Modell und den GitHub Apps der Repositories, für die sie entstanden sind. Wer sie einsetzt, übernimmt diese Vorgaben.

Auslöser, Runner und der Zugriff auf Secrets bleiben im aufrufenden Repository. Workflows, die zu einem einzelnen Produkt gehören, werden bei diesem Produkt gepflegt.
