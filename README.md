# Laravel Boost Skills

Opinionated AI agent skills for building Laravel applications with Laravel Boost, Livewire, Flux, Alpine.js, Tailwind CSS, Pest, and Spatie Laravel Data.

These skills describe the way I prefer to build Laravel apps: domain-first structure, explicit action classes, DTO boundaries, custom Eloquent builders, focused Pest tests, and practical UI conventions. They are intentionally opinionated so an AI agent has a clear target instead of generic Laravel advice.

## Installation

Install into a Laravel project with Laravel Boost:

```bash
php artisan boost:add-skill everully/laravel-boost-skills
```

Install through the Agent Skills CLI:

```bash
npx skills add everully/laravel-boost-skills
```

## Skills

### Foundation

| Skill                                                    | Description                                                               |
|----------------------------------------------------------|---------------------------------------------------------------------------|
| [laravel-boost-workflow](skills/laravel-boost-workflow/) | Use Laravel Boost tools and project context before changing Laravel code. |
| [laravel-architecture](skills/laravel-architecture/)     | Domain-first Laravel architecture and project structure.                  |

### Backend Patterns

| Skill                                                    | Description                                                  |
|----------------------------------------------------------|--------------------------------------------------------------|
| [laravel-actions](skills/laravel-actions/)               | Domain action classes with explicit `handle()` methods.      |
| [laravel-dtos](skills/laravel-dtos/)                     | DTO conventions using Spatie Laravel Data.                   |
| [laravel-enums](skills/laravel-enums/)                   | Backed enum conventions for statuses and options.            |
| [laravel-models](skills/laravel-models/)                 | Eloquent models, relationships, casts, and model boundaries. |
| [laravel-query-builders](skills/laravel-query-builders/) | Typed custom Eloquent builders instead of local scopes.      |

### Frontend Patterns

| Skill                                                      | Description                                                  |
|------------------------------------------------------------|--------------------------------------------------------------|
| [livewire-flux](skills/livewire-flux/)                     | Livewire components with Flux UI and class-based structure.  |
| [tailwind-alpine-ui](skills/tailwind-alpine-ui/)           | Tailwind layout and Alpine.js interaction rules.             |

### Testing

| Skill                                      | Description                                                         |
|--------------------------------------------|---------------------------------------------------------------------|
| [laravel-testing](skills/laravel-testing/) | Pest testing conventions, factories, mocks, and verification loops. |

## Design Principles

- Prefer explicit, navigable code over clever syntax.
- Put domain writes and workflows in action classes with `handle()` methods.
- Keep controllers, Livewire components, jobs, and listeners thin.
- Use DTOs at boundaries where structured data crosses layers.
- Use custom Eloquent builders for reusable queries.
- Verify changes with the smallest meaningful test and formatter pass.
- Keep project-specific or private domain knowledge in the target app's `.ai/skills`, not in this public pack.

## Development

Each skill lives at:

```text
skills/<skill-name>/SKILL.md
```

Keep each `SKILL.md` short, practical, and focused. Move detailed examples into `references/` only when they are needed for that skill.
