# OpenTofu and Terraform provider for TCPShield

With this provider for OpenTofu and Terraform you manage TCPShield DDoS protection as code. This includes networks, domains, backends, firewalls and tunnels.

## why

At TCPShield you define in the panel which domain leads to which server and which addresses are blocked. If you run several networks, you have to set up each of them separately.

With the provider you describe a network once and use the structure again. Before every change, the plan shows what will change at TCPShield.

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

The example creates a backend and routes the domain play.example.com to it.

## features

- **Firewall rules** — You block or allow access by IP range, autonomous system (ASN) or country.
- **Bedrock certificates** — You have certificates for Bedrock tunnels issued by TCPShield or upload your own.
- **Checks in the plan** — The TCPShield API ignores some inputs without an error message. The provider reports known cases during the plan.
- **Import** — You can adopt an existing setup. All resources support import.
- **Optional settings** — Settings you leave out generally keep their current value.

## scope

The provider does not manage the email address, password and API key of the account.

Bedrock tunnels, certificates and the creation of Sentry tunnels have so far only been tested against a mock of the API.

## install

```hcl
terraform {
  required_providers {
    tcpshield = {
      source = "kirchdev/tcpshield"
    }
  }
}

provider "tcpshield" {} # reads TCPSHIELD_API_KEY
```

Then run tofu init or terraform init. The provider has not reached version 1.0 yet, so you should specify a fixed version in production.
