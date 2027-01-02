# OpenTofu- und Terraform-Provider für Linear

Mit diesem Provider für OpenTofu und Terraform verwaltest du einen Linear-Workspace als Code. Dazu gehören Teams, Labels, Status, Ansichten, Git-Automation und Webhooks.

## why

Zu einem Team in Linear gehören eigene Status, Labels, Ansichten und Regeln für die Git-Automation. Für ein weiteres Team mit demselben Aufbau musst du all das in der Oberfläche noch einmal anlegen.

Mit dem Provider beschreibst du diesen Aufbau einmal und verwendest ihn für mehrere Teams. Vor jeder Änderung zeigt der Plan, was sich in Linear ändern wird.

## quickstart

```hcl
resource "linear_custom_view" "in_review" {
  name    = "In Review"
  team_id = linear_team.eng.id
  shared  = true

  filter_json = jsonencode({
    state = { type = { eq = "started" } }
  })
}
```

Das Beispiel legt für ein Team eine gemeinsame Ansicht mit allen begonnenen Issues an.

## features

- **Ansichten** — Filter für Issues, Projekte und Initiativen gibst du als JSON an. Eine andere Schreibweise desselben Filters gilt nicht als Änderung.
- **Git-Automation** — Für jedes Ereignis im Pull Request legst du fest, welchen Status das Issue bekommt. Für einzelne Zielbranches sind eigene Regeln möglich.
- **Workspace-Einstellungen** — Du gibst nur die Einstellungen an, die du verwalten willst. Alle anderen bleiben unverändert.
- **Webhooks** — Webhooks gelten für ein einzelnes Team oder für alle öffentlichen Teams.
- **Releases** — Release-Pipelines und ihre Stufen sind ebenfalls als Ressourcen verfügbar.

## scope

Der Provider verwaltet die Konfiguration des Workspace. Inhalte wie Issues, Projekte, Dokumente und Kommentare bearbeitest du weiterhin in Linear. Ein API-Key gilt für einen Workspace. Für weitere richtest du den Provider mehrfach ein.

## install

```hcl
terraform {
  required_providers {
    linear = {
      source = "kirchdev/linear"
    }
  }
}

provider "linear" {} # liest LINEAR_TOKEN
```

Führe danach tofu init oder terraform init aus. Der Provider ist noch nicht bei Version 1.0, deshalb solltest du im produktiven Einsatz eine feste Version angeben.
