---
name: laravel-architecture
description: Domain-first Laravel application architecture. Use when designing or changing feature structure, domain folders, controllers, actions, DTOs, jobs, listeners, policies, models, routes, migrations, or cross-layer boundaries in Laravel apps.
---

# Laravel Architecture

## Boundaries

Keep business behavior in domain code and framework wiring in Laravel's conventional folders.

- Put domain-owned code in `app/Domain/<DomainName>/*`.
- Use domain folders such as `Accounts`, `Billing`, `Catalog`, `Checkout`, `Gateway`, `Webhooks`, or the real bounded context name.
- Domain folders may contain `Actions`, `Data`, `Enums`, `Exceptions`, `Support`, `Queries`, and similar domain-owned helpers.
- Keep Laravel artifacts in conventional locations: `Models`, `Jobs`, `Http`, `Livewire`, `Policies`, `Console`, `Notifications`, factories, seeders, routes, and migrations.
- Put HTTP request/response DTOs in `app/Http/Data/*`.
- Put domain DTOs in `app/Domain/<DomainName>/Data`.

## Domain Flow

Prefer this shape for write workflows:

```text
Controller or Livewire component
  -> validates or maps request state
  -> creates DTO
  -> calls Action::handle()
  -> redirects, returns response, or updates UI
```

Jobs and listeners follow the same rule: they orchestrate and delegate domain behavior to actions.

## Rules

- Do not put business workflows in controllers, Livewire components, jobs, listeners, policies, models, or observers.
- Do not create broad umbrella domains such as `App\Domain\Payment` when the app has clearer contexts like `Billing`, `Gateway`, or `Checkout`.
- Keep model traits thin: relationships, read helpers, and compatibility wrappers are fine; write workflows belong in domain actions.
- Prefer existing project folder conventions when a repo already has a mature structure.

## Creation Checklist

When adding a new feature, identify:

1. The bounded context or domain folder.
2. The action that owns the write.
3. The DTO boundary, if multiple values cross layers.
4. The model and query builder changes.
5. The tests that prove the behavior.
