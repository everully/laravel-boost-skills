---
name: laravel-actions
description: Domain action classes for Laravel with explicit handle methods. Use when creating or changing business logic, write workflows, service orchestration, jobs, listeners, controllers, Livewire actions, or domain operations.
---

# Laravel Actions

## Core Rule

Put every domain write or business workflow in an action class with one public `handle()` method.

Use `handle()` as the default because it is explicit, searchable, and comfortable to navigate in IDEs such as PhpStorm.

## Structure

```php
<?php

declare(strict_types=1);

namespace App\Domain\Orders\Actions;

use App\Domain\Orders\Data\CreateOrderData;
use App\Models\Order;
use App\Models\User;
use Illuminate\Support\Facades\DB;

class CreateOrderAction
{
    public function handle(User $user, CreateOrderData $data): Order
    {
        return DB::transaction(function () use ($user, $data): Order {
            $order = $user->orders()->create([
                'status' => $data->status,
                'notes' => $data->notes,
            ]);

            $order->items()->createMany($data->items->toArray());

            return $order->fresh(['items']);
        });
    }
}
```

## Calling Actions

Prefer dependency injection when the caller is container-managed:

```php
public function store(CreateOrderRequest $request, CreateOrderAction $createOrder): RedirectResponse
{
    $order = $createOrder->handle(
        user: $request->user(),
        data: CreateOrderData::from($request->validated()),
    );

    return to_route('orders.show', $order);
}
```

Use `resolve()` when composition is needed inside another action and constructor injection would make the class noisy:

```php
$invoice = resolve(CreateInvoiceAction::class)->handle($order);
```

## Rules

- Use one public method: `handle()`.
- Keep the action single-purpose and name it `{Verb}{Entity}Action`.
- Use strict parameter and return types.
- Wrap database write workflows in `DB::transaction()`.
- Put guard clauses before writes when validating business rules.
- Throw domain exceptions for business rule violations.
- Compose workflows by injecting or resolving other actions.
- Keep formatting, presentation, and HTTP-specific behavior out of actions.

## Private Helpers

Break complex workflows into private methods:

```php
public function handle(User $user, CreateApplicationData $data): Application
{
    return DB::transaction(function () use ($user, $data): Application {
        $application = $this->createApplication($user, $data);
        $this->createContacts($application, $data);
        $this->createDocuments($application, $data);

        return $application->fresh(['contacts', 'documents']);
    });
}
```

## Create An Action When

- A workflow writes to models or external systems.
- A controller, Livewire component, job, listener, or command would otherwise contain business logic.
- Multiple steps must succeed together.
- The behavior needs focused tests.

Do not create an action for pure display formatting, resource transformation, or trivial read-only query composition.
