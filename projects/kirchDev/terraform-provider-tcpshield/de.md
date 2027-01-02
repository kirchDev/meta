# OpenTofu- und Terraform-Provider für TCPShield

Mit diesem Provider für OpenTofu und Terraform verwaltest du den DDoS-Schutz von TCPShield als Code. Dazu gehören Netzwerke, Domains, Backends, Firewalls und Tunnel.

## why

Bei TCPShield legst du im Panel fest, welche Domain zu welchem Server führt und welche Adressen gesperrt sind. Betreibst du mehrere Netzwerke, musst du jedes davon einzeln einrichten.

Mit dem Provider beschreibst du ein Netzwerk einmal und verwendest den Aufbau erneut. Vor jeder Änderung zeigt der Plan, was sich bei TCPShield ändern wird.

## quickstart

```hcl
resource "tcpshield_backend_set" "lobby" {
  network_id = tcpshield_network.main.id
  name       = "lobby"
  backends   = ["203.0.113.10:25565"]
}

resource "tcpshield_domain" "play" {
  network_id     = tcpshield_network.main.id
  name           = "play.example.com"
  backend_set_id = tcpshield_backend_set.lobby.id
}
```

Das Beispiel legt ein Backend an und leitet die Domain play.example.com dorthin.

## features

- **Firewall-Regeln** — Du sperrst oder erlaubst Zugriffe nach IP-Bereich, autonomem System (ASN) oder Land.
- **Bedrock-Zertifikate** — Zertifikate für Bedrock-Tunnel lässt du von TCPShield ausstellen oder lädst eigene hoch.
- **Prüfung im Plan** — Einige Eingaben ignoriert die API von TCPShield ohne Fehlermeldung. Der Provider meldet bekannte Fälle schon beim Plan.
- **Import** — Ein bestehendes Setup kannst du übernehmen. Alle Ressourcen unterstützen den Import.
- **Optionale Einstellungen** — Einstellungen, die du nicht angibst, behalten in der Regel ihren aktuellen Wert.

## scope

E-Mail-Adresse, Passwort und API-Key des Kontos verwaltet der Provider nicht.

Bedrock-Tunnel, Zertifikate und das Anlegen von Sentry-Tunneln sind bisher nur gegen eine nachgebaute API getestet.

## install

```hcl
terraform {
  required_providers {
    tcpshield = {
      source = "kirchdev/tcpshield"
    }
  }
}

provider "tcpshield" {} # liest TCPSHIELD_API_KEY
```

Führe danach tofu init oder terraform init aus. Der Provider ist noch nicht bei Version 1.0, deshalb solltest du im produktiven Einsatz eine feste Version angeben.
