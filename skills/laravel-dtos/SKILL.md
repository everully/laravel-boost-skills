---
name: laravel-dtos
description: DTO patterns for Laravel using Spatie Laravel Data. Use when creating or changing data objects, request-to-domain mapping, Livewire form state, action inputs, API payloads, casts, transformers, or structured data boundaries.
---

# Laravel DTOs

## Core Rule

Use DTOs when structured data crosses a layer boundary. Do not pass long lists of primitive parameters through controllers, Livewire components, jobs, actions, or API clients.

Use Spatie Laravel Data for DTOs unless the project has a different established DTO package.

## Basic Structure

```php
<?php

declare(strict_types=1);

namespace App\Domain\Orders\Data;

use App\Enums\OrderStatus;
use Spatie\LaravelData\Data;

class CreateOrderData extends Data
{
    public function __construct(
        public string $customer_email,
        public OrderStatus $status,
        /** @var array<int, CreateOrderItemData> */
        public array $items = [],
        public ?string $notes = null,
    ) {}
}
```

## Mapping

Prefer `::from()` with arrays whose keys match constructor properties. Let the package cast dates, enums, nested data, and collections.

```php
$data = CreateOrderData::from([
    'customer_email' => $request->input('customer_email'),
    'status' => $request->input('status'),
    'items' => $request->input('items', []),
    'notes' => $request->input('notes'),
]);
```

Avoid manual casting in calling code unless values are already typed or a project-specific transformer owns the mapping.

## Rules

- Keep DTOs immutable in spirit: do not use them as mutable service objects.
- Name write DTOs after the operation, such as `CreateOrderData` or `UpdateProfileData`.
- Put domain DTOs under `app/Domain/<Domain>/Data`.
- Put HTTP-facing DTOs under `app/Http/Data` when they are not domain-owned.
- Do not use case mapper attributes by default. Map external field names explicitly.
- Add validation rules on DTOs only when the project uses Spatie Data validation consistently.
- For Livewire public state, implement `Wireable` and use `WireableData`.

## References

Read `references/dto-transformers.md` when mapping external API payloads, webhook payloads, or third-party field names into internal DTOs.
