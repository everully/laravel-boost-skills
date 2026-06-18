---
name: laravel-boost-workflow
description: Use Laravel Boost as the default workflow for Laravel app changes. Use when planning, implementing, debugging, or reviewing Laravel, Livewire, Pest, Eloquent, routes, migrations, queues, or package-specific code in a Boost-enabled project.
---

# Laravel Boost Workflow

## Core Rule

Use the project's real Laravel Boost context before relying on memory. Prefer Boost tools and local project evidence over generic Laravel assumptions.

## Workflow

1. Inspect the task surface first: routes, models, migrations, Livewire components, tests, logs, and package versions.
2. Use Laravel Boost documentation search before implementing framework or package behavior for Laravel, Livewire, Volt, Inertia, Pest, Horizon, Tailwind, Flux, or first-party packages.
3. Prefer existing project conventions over this skill pack when they conflict.
4. Make the smallest coherent change that satisfies the requested behavior.
5. Verify with the narrowest meaningful commands: affected tests, Pint for changed PHP files, and any relevant browser or Livewire checks.

## Implementation Rules

- Read existing files before creating parallel patterns.
- Do not invent route names, table columns, events, jobs, policies, config keys, or component names.
- Use `php artisan route:list`, schema inspection, migrations, factories, and tests to confirm real names.
- Keep environment-specific values out of skills and code.
- Treat Boost skills as guidance, not as a substitute for project source of truth.

## Verification

For code changes, prefer:

```bash
php artisan test --compact
vendor/bin/pint --dirty --format=agent
```

Run narrower tests when the project is large. If verification cannot run, state the exact command that was attempted and the reason it failed.
