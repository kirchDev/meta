# OpenTofu- und Terraform-Provider für Laravel Forge

Mit diesem Provider für OpenTofu und Terraform verwaltest du Laravel Forge als Code. Dazu gehören Server, Sites, Datenbanken, Hintergrundprozesse und SSL-Zertifikate.

## why

In Laravel Forge richtest du Server und Sites über die Oberfläche ein. Soll eine Staging-Umgebung der Produktion entsprechen, musst du alle Einstellungen von Hand übertragen und später aktuell halten.

Mit dem Provider beschreibst du die Umgebung einmal und verwendest sie mit anderen Werten erneut. Ändert jemand verwaltete Einstellungen direkt in Forge, zeigt das der nächste Plan.

## quickstart

```hcl
resource "laravelforge_site" "app" {
  organization = "your-org"
  server_id    = 123456
  type         = "php"
  name         = "app.example.com"
}
```

Das Beispiel legt eine PHP-Site auf einem vorhandenen Server an. Ersetze dafür die Organisation und die Server-ID.

## features

- **Server** — Du verwaltest Cloud-Server und eigene Maschinen samt PHP, Datenbanken, Netzwerk und Backup-Zeitplänen.
- **Sites** — Git-Anbindung, Deployment-Skript, Domains, Zertifikate und geplante Aufgaben gehören zur Konfiguration einer Site.
- **Teams und Zugriffe** — Teams, Rollen und Zugangsdaten deiner Forge-Organisation sind ebenfalls als Ressourcen verfügbar.
- **Datenquellen** — Vorhandene Server, Sites und Deployments kannst du auslesen, ohne sie zu verwalten.

## scope

Einmalige Aktionen wie einen Neustart oder ein Deployment löst der Provider nicht aus.

Die Schreibzugriffe sind bisher nur gegen eine nachgebaute API getestet. Prüfe deshalb jeden Plan, bevor du ihn anwendest.

## install

```hcl
terraform {
  required_providers {
    laravelforge = {
      source = "kirchdev/laravelforge"
    }
  }
}

provider "laravelforge" {} # liest FORGE_TOKEN
```

Führe danach tofu init oder terraform init aus. Der Provider ist noch nicht bei Version 1.0, deshalb solltest du im produktiven Einsatz eine feste Version angeben.
