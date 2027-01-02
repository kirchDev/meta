# OpenTofu and Terraform provider for Hetzner Robot

With this provider for OpenTofu and Terraform you manage dedicated servers at Hetzner as code. This includes firewalls, reverse DNS, failover IPs, vSwitches and Storage Boxes.

## why

The official hcloud provider manages the Hetzner Cloud. Dedicated servers, on the other hand, run through Hetzner Robot and cannot be configured with hcloud.

With this provider their configuration is in code as well. Before every change, the plan shows what will change in Robot.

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

The example reads an existing server and sets the reverse DNS entry for its main IP.

## features

- **Orders** — The provider saves an order as soon as Robot accepts it. It does not order again after a timeout.
- **Cancellations** — If you remove a server from the configuration, it keeps running. It is only cancelled through a separate resource.
- **Resets and Wake on LAN** — Both run when the resource is created and again when its triggers change.
- **Import** — You adopt existing objects with the identifiers from Robot, such as the server number or IP address.
- **Access limits** — The provider does not retry failed logins, because Robot blocks the IP address for ten minutes after three attempts.

## scope

The Hetzner Cloud is still managed by hcloud. The provider supports Storage Boxes only as far as they run through Robot. Resetting a Storage Box to a snapshot is not supported.

Orders, cancellations, failover IPs and Storage Boxes have so far only been tested against a mock of the API.

## install

```hcl
terraform {
  required_providers {
    hetznerrobot = {
      source = "kirchdev/hetznerrobot"
    }
  }
}

provider "hetznerrobot" {} # reads HETZNER_ROBOT_USER and HETZNER_ROBOT_PASSWORD
```

Then run tofu init or terraform init. The provider has not reached version 1.0 yet, so you should specify a fixed version in production.
