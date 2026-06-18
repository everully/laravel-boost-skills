---
name: laravel-models
description: Eloquent model boundaries and database layer conventions. Use when creating or changing Laravel models, relationships, casts, factories, observers, custom builders, attributes, accessors, or model helper methods.
---

# Laravel Models

## Core Rule

Models describe database records and relationships. They do not own business workflows.

## Model Shape

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Enums\OrderStatus;
use App\Models\Builders\OrderBuilder;
use Illuminate\Database\Eloquent\Attributes\UseEloquentBuilder;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;

#[UseEloquentBuilder(OrderBuilder::class)]
class Order extends Model
{
    use HasFactory;

    protected function casts(): array
    {
        return [
            'status' => OrderStatus::class,
            'total_minor' => 'integer',
            'paid_at' => 'immutable_datetime',
            'metadata' => 'array',
        ];
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function items(): HasMany
    {
        return $this->hasMany(OrderItem::class);
    }
}
```

## Rules

- Define relationships with explicit return types.
- Define casts for enums, booleans, integers, JSON arrays, DTOs, and dates.
- Prefer PHP attributes for builder, policy, observer, factory, and table metadata when the project and Laravel version support them.
- Prefer custom query builders over local scopes for reusable query logic.
- Keep helper methods small and read-oriented, such as `isPending()` or `hasExpired()`.
- Put write workflows in actions, not model methods.
- Prefer `Model::create([...])` when no query customization is needed.
- Use `Model::query()` when composing a query with `where`, `orderBy`, `select`, locks, builder methods, or relationship constraints.

## Avoid

```php
// Avoid business workflows on models.
$order->cancelAndRefund();

// Prefer an action.
$cancelOrder->handle($order);
```

Models can expose state checks used by actions, but the action should own the workflow.
