# Headless CMS built on Laravel

contentstash manages content in a Laravel application and provides it through a REST API. You create content types in the dashboard.

## why

Many headless CMSs come with a technical foundation of their own. Anyone already working with Laravel then has to run and extend a second system.

contentstash uses what Laravel provides. A content type is an Eloquent model, schema changes are migrations and policies control access. The CMS was created for a bachelor's thesis that compares optimisation strategies for headless CMSs.

## features

- **Content types in the dashboard** — You define fields for text, numbers, booleans, timestamps and JSON. contentstash generates the model from them.
- **Migrations** — When a content type is created, changed or deleted, contentstash writes a migration file and runs it.
- **REST API** — Every content type has endpoints for reading, creating, updating and deleting.
- **Roles and permissions** — You grant permissions per content type and action. Through the guest role, content can also be read without signing in.
- **Custom field types** — You write further field types as a PHP class and register them in your application.

## scope

contentstash only delivers data. Your application handles the presentation. Custom roles cannot be created yet, but you can adjust the permissions of the existing system roles.

There is no ready-made package on Packagist. The repository contains an example application for trying it out.
