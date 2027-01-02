# OpenTofu- und Terraform-Provider für Hetzner Robot

Mit diesem Provider für OpenTofu und Terraform verwaltest du dedizierte Server bei Hetzner als Code. Dazu gehören Firewalls, Reverse DNS, Failover-IPs, vSwitches und Storage Boxes.

## why

Der offizielle Provider hcloud verwaltet die Hetzner Cloud. Dedizierte Server laufen dagegen über Hetzner Robot und lassen sich mit hcloud nicht konfigurieren.

Mit diesem Provider steht auch ihre Konfiguration im Code. Vor jeder Änderung zeigt der Plan, was sich in Robot ändern wird.

## quickstart

```hcl
data "hetznerrobot_server" "web" {
  server_number = 321
}

resource "hetznerrobot_rdns" "web" {
  ip  = data.hetznerrobot_server.web.server_ip
  ptr = "web1.example.com"
}
```

Das Beispiel liest einen vorhandenen Server aus und setzt den Reverse-DNS-Eintrag für seine Haupt-IP.

## features

- **Bestellungen** — Der Provider speichert eine Bestellung, sobald Robot sie annimmt. Nach einem Timeout bestellt er nicht erneut.
- **Kündigungen** — Entfernst du einen Server aus der Konfiguration, läuft er weiter. Gekündigt wird er nur über eine eigene Ressource.
- **Resets und Wake on LAN** — Beides wird beim Anlegen der Ressource ausgeführt und erneut, wenn sich ihre Trigger ändern.
- **Import** — Vorhandene Objekte übernimmst du mit den Kennungen aus Robot, etwa Servernummer oder IP-Adresse.
- **Zugriffsgrenzen** — Fehlgeschlagene Anmeldungen wiederholt der Provider nicht, weil Robot die IP-Adresse nach drei Versuchen für zehn Minuten sperrt.

## scope

Die Hetzner Cloud verwaltet weiterhin hcloud. Storage Boxes unterstützt der Provider nur, soweit sie über Robot laufen. Eine Storage Box auf einen Snapshot zurückzusetzen, ist nicht vorgesehen.

Bestellungen, Kündigungen, Failover-IPs und Storage Boxes sind bisher nur gegen eine nachgebaute API getestet.

## install

```hcl
terraform {
  required_providers {
    hetznerrobot = {
      source = "kirchdev/hetznerrobot"
    }
  }
}

provider "hetznerrobot" {} # liest HETZNER_ROBOT_USER und HETZNER_ROBOT_PASSWORD
```

Führe danach tofu init oder terraform init aus. Der Provider ist noch nicht bei Version 1.0, deshalb solltest du im produktiven Einsatz eine feste Version angeben.
