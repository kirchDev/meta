# OpenTofu- und Terraform-Provider für Discord

Mit diesem Provider für OpenTofu und Terraform verwaltest du Discord-Server als Code. Du beschreibst Rollen, Kanäle, Berechtigungen, Webhooks und Moderationsregeln in HCL.

## why

Auf einem Discord-Server sind Berechtigungen auf Rollen und Kanäle verteilt. In der Oberfläche musst du sie einzeln öffnen, um zu sehen, wer was darf. Die API liefert die Rechte nur als Zahlenwert.

Mit dem Provider stehen alle Rollen und Rechte lesbar in der Konfiguration. Vor jeder Änderung zeigt der Plan, was sich auf dem Server ändern wird.

## quickstart

```hcl
data "discord_permission" "mod" {
  allow = ["view_channel", "send_messages", "manage_messages"]
}

resource "discord_role" "moderators" {
  server_id   = "123456789012345678"
  name        = "Moderators"
  permissions = data.discord_permission.mod.allow_bits
}
```

Das Beispiel legt eine Rolle für Moderatoren an. Die Datenquelle rechnet die benannten Berechtigungen in den Wert um, den Discord erwartet.

## features

- **Benannte Berechtigungen** — Rechte gibst du mit ihrem Namen an, etwa manage_messages.
- **Rechte je Kanal** — Alle Überschreibungen für Rollen und Mitglieder lassen sich direkt am Kanal festlegen. Weicht Discord davon ab, erscheint das im nächsten Plan.
- **Serververwaltung** — Auch Einladungen, geplante Events, Onboarding, Emojis, Sounds und Regeln für AutoMod sind als Ressourcen verfügbar.
- **Bot-Anwendung** — Application Commands und die Einstellungen der Discord-Anwendung verwaltest du in derselben Konfiguration.
- **Rate-Limits** — Begrenzt Discord die Anfragen, wartet der Provider so lange, wie Discord es vorgibt.

## scope

Der Provider verwaltet feste Inhalte wie angepinnte Beiträge, aber keinen laufenden Chat. Er reagiert auch nicht auf Ereignisse oder Befehle.

Du brauchst einen eigenen Bot, der Mitglied auf jedem verwalteten Server ist und die nötigen Rechte hat.

## install

```hcl
terraform {
  required_providers {
    discord = {
      source = "kirchdev/discord"
    }
  }
}

provider "discord" {} # liest DISCORD_TOKEN
```

Führe danach tofu init oder terraform init aus. Der Provider ist noch nicht bei Version 1.0, deshalb solltest du im produktiven Einsatz eine feste Version angeben.
