# Roles and permissions for Laravel, global or per team

laravel-pbac lets you assign roles for the whole application, an organisation or a team. You keep checking access with can().

## why

Someone is a member of one team, leads another and may only read in the rest of the organisation. When such rules are spread across controllers and policies, it is hard to say later why access was allowed.

laravel-pbac stores roles and permissions in the database and answers checks through Laravel's Gate. Anything not defined there as a permission is still decided by your own gates and policies, so you can move an existing application over step by step.

## quickstart

```php
Role::findOrCreate('member', $team)->givePermissionTo('repositories.write');
$dana->assignRole('member', context: $team);

Pbac::inContext([$team, $organisation], fn () => $dana->can('repositories.write', $repository)); // true
```

Dana is a member of the team and may therefore write to its repositories. With inContext() you state the context of the check.

## features

- **Roles per context** — A role applies everywhere or belongs to an organisation, a team or another model. Two teams can each have a member role with different permissions.
- **Limited permissions** — A permission can be limited to a single record or tied to a condition, for example only your own posts.
- **Rules for everyone** — Stored rules deny or allow something regardless of the role. A denial also applies to administrators and can be switched off without a deployment.
- **Inheritance through teams** — With inheritance enabled, a team passes its roles on to its members, or only to the team leads if you prefer.
- **Explained decisions** — You can look up the reason and the individual steps of every decision. Details are hidden in production by default.
- **Per-request cache** — Repeated checks use remembered results. A revoked permission takes effect with the next request at the latest.

## scope

You grant permissions through roles; there are no direct grants to individual users and no wildcards. The package does not know which team belongs to which organisation. Your application states which context counts for each check.

For a move from spatie/laravel-permission there is a guide and a command that imports the data.

## install

```bash
composer require kirchdev/laravel-pbac
php artisan vendor:publish --tag=pbac-config
php artisan vendor:publish --tag=pbac-migrations
php artisan migrate
```

The package requires PHP 8.4 or later and Laravel 13. Check the key types in config/pbac.php before you migrate, because they become part of the schema. Then add the HasRoles trait to your user model.
