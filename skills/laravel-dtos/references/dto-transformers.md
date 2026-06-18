# DTO Transformers

Use a transformer when incoming data does not already match the internal DTO shape.

## When To Create One

- Mapping webhook payloads into domain data.
- Mapping external API responses into internal DTOs.
- Renaming camelCase, PascalCase, or provider-specific fields.
- Converting provider status strings into internal enums.
- Normalizing money, dates, identifiers, or nested collections.

## Pattern

```php
<?php

declare(strict_types=1);

namespace App\Domain\Billing\Support;

use App\Domain\Billing\Data\ProviderInvoiceData;
use App\Enums\InvoiceStatus;
use Carbon\CarbonImmutable;

class ProviderInvoiceTransformer
{
    /**
     * @param array<string, mixed> $payload
     */
    public function transform(array $payload): ProviderInvoiceData
    {
        return ProviderInvoiceData::from([
            'provider_id' => $payload['id'],
            'status' => InvoiceStatus::fromProvider($payload['status']),
            'amount_minor' => (int) $payload['amount'],
            'issued_at' => CarbonImmutable::parse($payload['issued_at']),
        ]);
    }
}
```

## Rules

- Keep provider field names inside the transformer.
- Keep internal DTO property names stable and application-owned.
- Do not put provider-specific mapping attributes on DTO classes unless the whole project has standardized on that style.
- Test transformers with representative payloads, including missing nullable fields and unknown statuses.
