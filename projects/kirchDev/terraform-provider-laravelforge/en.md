# OpenTofu and Terraform provider for Laravel Forge

With this provider for OpenTofu and Terraform you manage Laravel Forge as code. This includes servers, sites, databases, background processes and SSL certificates.

## why

In Laravel Forge you set up servers and sites through the UI. If a staging environment is supposed to match production, you have to transfer all settings by hand and keep them up to date later.

With the provider you describe the environment once and use it again with different values. If someone changes managed settings directly in Forge, the next plan shows it.

## quickstart

```hcl
resource "laravelforge_site" "app" {
  organization = "your-org"
  server_id    = 123456
  type         = "php"
  name         = "app.example.com"
}
```

The example creates a PHP site on an existing server. Replace the organization and the server ID for this.

## features

- **Servers** — You manage cloud servers and your own machines including PHP, databases, networking and backup schedules.
- **Sites** — The Git connection, deploy script, domains, certificates and scheduled jobs are part of the configuration of a site.
- **Teams and access** — Teams, roles and credentials of your Forge organization are available as resources too.
- **Data sources** — You can read existing servers, sites and deployments without managing them.

## scope

The provider does not trigger one-off actions such as a restart or a deployment.

Write operations have so far only been tested against a mock of the API. Review every plan before you apply it.

## install

```hcl
terraform {
  required_providers {
    laravelforge = {
      source = "kirchdev/laravelforge"
    }
  }
}

provider "laravelforge" {} # reads FORGE_TOKEN
```

Then run tofu init or terraform init. The provider has not reached version 1.0 yet, so you should specify a fixed version in production.
