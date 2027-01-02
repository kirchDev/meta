# OpenTofu and Terraform provider for Discord

With this provider for OpenTofu and Terraform you manage Discord servers as code. You describe roles, channels, permissions, webhooks and moderation rules in HCL.

## why

On a Discord server, permissions are spread across roles and channels. In the UI you have to open them one by one to see who is allowed to do what. The API returns the permissions only as a numeric value.

With the provider, all roles and permissions are readable in the configuration. Before every change, the plan shows what will change on the server.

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

The example creates a role for moderators. The data source converts the named permissions into the value Discord expects.

## features

- **Named permissions** — You specify permissions by their name, such as manage_messages.
- **Permissions per channel** — All overwrites for roles and members can be set directly on the channel. If Discord differs from them, it shows up in the next plan.
- **Server management** — Invites, scheduled events, onboarding, emojis, sounds and AutoMod rules are available as resources too.
- **Bot application** — You manage application commands and the settings of the Discord application in the same configuration.
- **Rate limits** — If Discord limits the requests, the provider waits as long as Discord specifies.

## scope

The provider manages fixed content such as pinned posts, but no ongoing chat. It does not react to events or commands either.

You need a bot of your own that is a member of every managed server and has the necessary permissions.

## install

```hcl
terraform {
  required_providers {
    discord = {
      source = "kirchdev/discord"
    }
  }
}

provider "discord" {} # reads DISCORD_TOKEN
```

Then run tofu init or terraform init. The provider has not reached version 1.0 yet, so you should specify a fixed version in production.
