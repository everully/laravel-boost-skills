---
name: laravel-enums
description: Backed enum conventions for Laravel status values and fixed option sets. Use when creating or changing PHP enums, model casts, DTO enum properties, UI labels, colors, transitions, or provider status mapping.
---

# Laravel Enums

## Core Rule

Use backed enums for finite domain values such as statuses, providers, billing intervals, roles, and option sets.

```php
<?php

declare(strict_types=1);

namespace App\Enums;

enum OrderStatus: string
{
    case Pending = 'pending';
    case Processing = 'processing';
    case Completed = 'completed';
    case Cancelled = 'cancelled';
}
```

## Rules

- Use PascalCase case names.
- Use stable string backing values for database and API persistence.
- Cast model attributes to enums.
- Type DTO properties as enums when a value is finite.
- Put UI labels and simple display metadata on enum methods when the behavior belongs to the value.
- Keep provider-specific mapping in explicit methods or transformers.
- Avoid raw status strings in actions, builders, tests, and UI logic.

## Labels

```php
public function label(): string
{
    return match ($this) {
        self::Pending => 'Pending',
        self::Processing => 'Processing',
        self::Completed => 'Completed',
        self::Cancelled => 'Cancelled',
    };
}
```

For Russian-first UI, labels may return Russian text when the enum is directly rendered in the interface and the project does not use translation files for that surface.

## Provider Mapping

Keep external values explicit:

```php
public static function fromProvider(string $status): self
{
    return match ($status) {
        'new', 'created' => self::Pending,
        'paid', 'succeeded' => self::Completed,
        'void', 'cancelled' => self::Cancelled,
        default => throw new UnexpectedValueException("Unknown provider status [{$status}]."),
    };
}
```

Test unknown values so provider changes fail loudly.
