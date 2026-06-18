---
name: livewire-flux
description: Livewire and Flux UI component conventions for Laravel apps. Use when creating or changing Livewire components, Flux forms, modals, tables, filters, computed properties, validation, URL state, or Blade views with Livewire behavior.
---

# Livewire Flux

## Component Structure

Use class-based Livewire components for durable application UI.

```bash
php artisan make:livewire Orders/OrderList --class --no-interaction
```

Use:

```text
app/Livewire/<Entity>/<EntityAction>.php
resources/views/livewire/<entity>/<entity-action>.blade.php
```

## Naming

- Name components as `{Entity}{Action}`.
- Group by entity folder.
- Use singular entity names: `OrderList`, `OrderCreate`, `OrderEdit`.
- For modal-only components, include `Modal`: `OrderCreateModal`, `OrderEditModal`.
- Avoid vague names such as `Index`, `Create`, `Update`, or broad `Manage*` components for new code.

## Class Rules

- Put `mount()` near the top.
- Put `render()` immediately after `mount()`.
- If there is no `mount()`, make `render()` the first public method.
- Keep `render()` boring: return the view and optional dynamic title only.
- Do not query tables or build option lists inside `render()`.
- Use `#[Computed]` for tables, paginated lists, counters, and select options.
- Access computed properties in Blade as `$this->orders` or `$this->statusOptions`.
- Use `#[Url]` for shareable filter state.
- Reset pagination when filters change.

## Forms

- Prefer a DTO for create/edit form state when a form has multiple fields or maps to an action input.
- DTOs used as Livewire public state must implement `Wireable` and use `WireableData`.
- Bind Flux fields to nested DTO properties: `wire:model="form.name"`.
- Add matching `name` attributes for labels and errors.
- Validate before calling an action.
- Components orchestrate UI state; actions own writes and business rules.

```blade
<flux:input wire:model="form.name" name="name" label="Name" />
```

## Flux Rules

- Use Flux components for forms, buttons, modals, inputs, selects, checkboxes, radios, tables, and navigation when Flux is installed.
- Prefer Flux validation and error display patterns over custom ad hoc markup.
- Keep labels, helper text, and error text close to the field.
- Do not mix multiple modal systems in the same flow.
