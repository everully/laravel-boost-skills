---
name: tailwind-alpine-ui
description: Tailwind CSS and Alpine.js UI conventions for Laravel Blade and Livewire apps. Use when building or refining layouts, responsive screens, interactive dropdowns, disclosure UI, tabs, filters, transitions, or small client-side behavior.
---

# Tailwind Alpine UI

## Core Rule

Use Tailwind for layout and visual states. Use Alpine for small local interactions that do not need server state. Use Livewire when interaction changes persisted state, queries data, validates forms, or triggers domain actions.

## Tailwind Rules

- Match the app's existing spacing, typography, colors, and component density.
- Build responsive layouts with explicit breakpoints and stable containers.
- Prefer semantic structure and accessible controls before visual polish.
- Avoid decorative gradients, blobs, and oversized marketing UI inside operational apps.
- Keep table, form, and dashboard screens dense enough for repeated work.
- Use consistent focus, hover, disabled, loading, and empty states.
- Do not place cards inside cards unless the existing design system requires it.

## Alpine Rules

Use Alpine for:

- Dropdown open/close state.
- Disclosure panels.
- Tabs that do not need URL or server state.
- Small transitions.
- Click-away behavior.
- Client-only toggles.

Avoid Alpine for:

- Data that must be saved.
- Permission-sensitive logic.
- Server validation.
- Querying or filtering server data.
- Business rules.

## Livewire Boundary

If a UI state affects the database, authorization, validation, route/query string, notifications, or server-rendered lists, put that behavior in Livewire instead of Alpine.

## Accessibility

- Use real buttons for actions.
- Keep labels connected to inputs.
- Include `aria-expanded`, `aria-controls`, or Flux equivalents for disclosure controls when custom markup is used.
- Keep keyboard interaction intact for menus, dialogs, tabs, and forms.
