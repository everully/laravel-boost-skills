---
name: laravel-query-builders
description: Custom Eloquent query builders for typed reusable queries. Use when creating or changing Laravel query builders, replacing local scopes, composing filters, adding relationship constraints, or improving query readability.
---

# Laravel Query Builders

## Core Rule

Use custom Eloquent builders for reusable query logic instead of local scopes.

Custom builders give better autocomplete, typed nested queries, and one clear home for query composition.

## Structure

```php
<?php

declare(strict_types=1);

namespace App\Models\Builders;

use App\Enums\OrderStatus;
use App\Models\User;
use Carbon\CarbonInterface;
use Illuminate\Database\Eloquent\Builder;

class OrderBuilder extends Builder
{
    public function wherePending(): self
    {
        return $this->where('status', OrderStatus::Pending);
    }

    public function whereCustomer(User|int $customer): self
    {
        $customerId = $customer instanceof User ? $customer->getKey() : $customer;

        return $this->where('customer_id', $customerId);
    }

    public function wherePlacedBetween(CarbonInterface $from, CarbonInterface $to): self
    {
        return $this->whereBetween('placed_at', [$from, $to]);
    }

    public function withListRelations(): self
    {
        return $this->with(['customer', 'items']);
    }
}
```

Attach it to the model:

```php
use App\Models\Builders\OrderBuilder;
use Illuminate\Database\Eloquent\Attributes\UseEloquentBuilder;

#[UseEloquentBuilder(OrderBuilder::class)]
class Order extends Model
{
    //
}
```

## Rules

- Name methods by intent: `wherePending`, `whereCustomer`, `withListRelations`, `latestPlaced`.
- Return `self` from builder methods.
- Accept models or ids when it makes call sites cleaner.
- Keep builder methods query-only. Do not trigger writes or side effects.
- Use typed closures for relationship queries when possible.
- Keep complex UI filtering in a filter DTO plus builder methods before introducing separate query objects.

## Avoid

Avoid adding new local scopes by default:

```php
// Avoid
public function scopePending(Builder $query): Builder
{
    return $query->where('status', OrderStatus::Pending);
}

// Prefer
Order::query()->wherePending()->get();
```
