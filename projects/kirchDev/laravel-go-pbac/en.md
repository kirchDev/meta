# Roles and permissions for Laravel for Go, global or per team

laravel-go-pbac lets you assign roles for the whole application, an organisation or a team. Your policies ask the package whether access is allowed.

## why

Someone is a member of one team, leads another and may only read in the rest of the organisation. When such rules are spread across handlers and policies, it is hard to say later why access was allowed.

laravel-go-pbac stores roles and permissions in the database and answers the checks from your policies. Anything not defined there as a permission is still decided by your own rule, so you can move an existing application over step by step.

## quickstart

```go
// Error checks are left out here
member, err := pbac.FindOrCreateRoleIn(ctx, pbac.In(team), "member")
err = member.GivePermissionTo(ctx, "repositories.write")
err = pbac.AssignRoleIn(ctx, pbac.In(team), dana, member)

inTeam, err := pbac.WithContexts(ctx, team)
allowed, err := pbac.Allows(inTeam, dana, "repositories.write", pbac.TargetOf(repository)) // true
```

Dana is a member of the team and may therefore write to its repositories. With WithContexts you state the context of the check.

## features

- **Roles per context** — A role applies everywhere or belongs to an organisation, a team or another model. Two teams can each have a member role with different permissions.
- **Limited permissions** — A permission can be limited to a single record or tied to a condition, for example only your own posts.
- **Rules for everyone** — Stored rules deny or allow something regardless of the role. A denial also applies to administrators and can be switched off without a deployment.
- **Inheritance through teams** — With inheritance enabled, a team passes its roles on to its members, or only to the team leads if you prefer.
- **Explained decisions** — You can look up the reason and the individual steps of every decision. Details are hidden in production by default.
- **Per-request cache** — Repeated checks use remembered results. A revoked permission takes effect with the next request at the latest.
- **Shared database** — A PHP application with laravel-pbac and a Go application can use the same roles and permissions. Schema settings and model names have to match.

## scope

You grant permissions through roles; there are no direct grants to individual users and no wildcards. The package does not know which team belongs to which organisation. Your application states which context counts for each check.

For a move from spatie/laravel-permission there is a guide and a command that imports the data.

## install

```bash
go get github.com/kirchDev/laravel-go-pbac
```

```go
// bootstrap/app.go
Packages: []laravel.Package{pbac.New()},
```

The package requires Go 1.27 or later. Set table names and key types before you run laravel migrate, because they become part of the schema.
