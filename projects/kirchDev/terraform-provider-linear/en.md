# OpenTofu and Terraform provider for Linear

With this provider for OpenTofu and Terraform you manage a Linear workspace as code. This includes teams, labels, statuses, views, Git automation and webhooks.

## why

A team in Linear has its own statuses, labels, views and rules for Git automation. For another team with the same structure, you have to create all of that again in the UI.

With the provider you describe this structure once and use it for several teams. Before every change, the plan shows what will change in Linear.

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

The example creates a shared view with all started issues for a team.

## features

- **Views** — You specify filters for issues, projects and initiatives as JSON. A different notation of the same filter does not count as a change.
- **Git automation** — For every pull request event you define which status the issue gets. Separate rules are possible for individual target branches.
- **Workspace settings** — You specify only the settings you want to manage. All others stay unchanged.
- **Webhooks** — Webhooks apply to a single team or to all public teams.
- **Releases** — Release pipelines and their stages are available as resources too.

## scope

The provider manages the configuration of the workspace. You still edit content such as issues, projects, documents and comments in Linear. An API key is valid for one workspace. For further ones you set up the provider several times.

## install

```hcl
terraform {
  required_providers {
    linear = {
      source = "kirchdev/linear"
    }
  }
}

provider "linear" {} # reads LINEAR_TOKEN
```

Then run tofu init or terraform init. The provider has not reached version 1.0 yet, so you should specify a fixed version in production.
