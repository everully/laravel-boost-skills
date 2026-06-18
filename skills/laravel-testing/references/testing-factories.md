# Testing Factories

Factories should make tests readable by describing domain state.

## Factory States

Prefer named states over repeating raw attributes:

```php
$subscription = Subscription::factory()
    ->active()
    ->monthly()
    ->create();
```

Instead of:

```php
$subscription = Subscription::factory()->create([
    'status' => SubscriptionStatus::Active,
    'interval' => BillingInterval::Monthly,
]);
```

## Rules

- Add factory states for common domain states.
- Keep state methods composable.
- Use sequences when testing ordering or mixed states.
- Keep external provider ids realistic but fake.
- Avoid hiding important test-specific values when the assertion depends on them.

## Example

```php
public function active(): self
{
    return $this->state(fn () => [
        'status' => SubscriptionStatus::Active,
        'cancelled_at' => null,
    ]);
}

public function cancelled(): self
{
    return $this->state(fn () => [
        'status' => SubscriptionStatus::Cancelled,
        'cancelled_at' => now(),
    ]);
}
```
