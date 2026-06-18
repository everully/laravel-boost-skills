# Testing Conventions

## Location

Keep tests in Laravel/Pest suites:

- `tests/Feature`
- `tests/Unit`

Organize tests domain-first inside each suite:

```text
tests/Feature/Billing/Actions/ProcessSubscriptionRenewalActionTest.php
tests/Feature/Billing/Livewire/Subscriptions/SubscriptionListTest.php
tests/Feature/Gateway/Commands/SyncGatewayPaymentsCommandTest.php
tests/Unit/Billing/Support/InvoiceTotalCalculatorTest.php
```

## API And HTTP Tests

- Always use `route()` instead of hardcoded URLs.
- Tests should depend on route names, not paths.
- Put HTTP/API route behavior in `tests/Feature/<Domain>/Api`.
- Put Livewire/UI behavior in `tests/Feature/<Domain>/Livewire`.
- Put DB/auth/event/queue/gateway workflows for actions in `tests/Feature/<Domain>/Actions`.
- Put pure calculations, builders, validators, enum/display behavior, and payload builders in `tests/Unit/<Domain>/<Kind>`.

## Structure

Prefer explicit comments:

```php
// Arrange
// Act
// Assert
```

Use `// Act & Assert` when the operation is an exception expectation or a compact Livewire assertion.

## Datasets

- Prefer reusable datasets over large inline `->with([...])` arrays.
- Put cross-file datasets in `tests/Datasets/*.php`.
- Keep names descriptive, such as `invalid phone payloads` or `order status transitions`.
