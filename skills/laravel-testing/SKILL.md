---
name: laravel-testing
description: Pest testing conventions for Laravel applications. Use when writing or changing feature tests, unit tests, factories, datasets, mocks, Livewire tests, action tests, API tests, database assertions, or verification commands.
---

# Laravel Testing

## Core Rule

Write tests around observable behavior. Use Pest, factories, named routes, and focused assertions.

## Test Shape

Use Arrange, Act, Assert sections for readability:

```php
use App\Domain\Orders\Actions\CreateOrderAction;
use App\Domain\Orders\Data\CreateOrderData;
use App\Models\Product;
use App\Models\User;
use function Pest\Laravel\assertDatabaseHas;

it('creates an order with items', function () {
    // Arrange
    $user = User::factory()->create();
    $product = Product::factory()->create(['price_minor' => 1000]);
    $data = CreateOrderData::from([
        'items' => [
            ['product_id' => $product->id, 'quantity' => 2],
        ],
    ]);

    // Act
    $order = resolve(CreateOrderAction::class)->handle($user, $data);

    // Assert
    expect($order->items)->toHaveCount(1);

    assertDatabaseHas('orders', [
        'id' => $order->id,
        'user_id' => $user->id,
    ]);
});
```

## Test Placement

- Keep tests in `tests/Feature` and `tests/Unit`, never beside `app/*` files.
- Put feature tests under `tests/Feature/<Domain>/...`; avoid new root-level feature tests unless the project already uses that convention.
- Use surface subfolders when helpful: `Api`, `Http`, `Livewire`, `Actions`, `Commands`, `Jobs`, or `Events`.
- Put unit tests under `tests/Unit/<Domain>/<Kind>` or mirror the tested app namespace or technical layer.
- Keep shared test support in `tests/Pest.php`, `tests/TestCase.php`, `tests/Helpers.php`, `tests/Datasets`, and `tests/Fakes`.

## Rules

- Prefer Pest tests unless the project already uses PHPUnit style.
- Use factories instead of hardcoded records.
- Use `route()` in HTTP tests instead of raw URLs.
- Assert outcomes, database state, dispatched jobs/events, notifications, and visible UI state.
- Avoid testing implementation details such as private methods or internal temporary variables.
- Mock external services at the boundary with fakes, null drivers, or explicit mocks.
- Prefer the direct mock style: `$this->mock(Service::class)->shouldReceive('method')`.

## References

- Read `references/testing-conventions.md` for folder layout and route/API test rules.
- Read `references/testing-factories.md` for readable factory state methods.
