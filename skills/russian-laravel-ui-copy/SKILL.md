---
name: russian-laravel-ui-copy
description: Russian product UI copy for Laravel, Blade, Livewire, and Flux interfaces. Use when translating, writing, or reviewing user-facing Russian labels, buttons, validation messages, notifications, empty states, billing/auth text, or admin UI copy.
---

# Russian Laravel UI Copy

## Scope

Write Russian text for user-visible UI:

- Blade and Livewire views.
- Flux labels, placeholders, helper text, errors, and buttons.
- Notifications, dialogs, empty states, filters, table labels, and action text.
- Validation-facing messages.
- Auth, billing, settings, admin, and dashboard copy.
- Enum `label()` or `title()` values that render in the UI.

Keep English for code identifiers, filenames, comments, PHPDoc, tests, logs, console/dev-only messages, API payloads, enum backing values, provider names, model names, product codes, and AI/system prompts unless the user explicitly asks otherwise.

## Voice

- Friendly-neutral product tone.
- Short, clear copy.
- Minimal direct `ты` or `вы`.
- Neutral imperatives for actions and forms.
- Calm, precise wording for billing, auth, security, and errors.

Good examples:

- `Введите email`
- `Сохранить`
- `Продолжить`
- `Не удалось обработать платеж`
- `Ссылка устарела`
- `Подписка восстановлена`

Avoid slang, jokes, excessive friendliness, bureaucratic phrasing, and long explanatory text inside compact UI.

## Implementation Rules

- Use direct Russian UI text when the app is Russian-first.
- Do not introduce Laravel localization helpers like `__()`, `@lang`, `trans()`, or `trans_choice()` unless the project already uses localization files for that surface.
- Preserve placeholders, variables, route names, model/provider names, brands, product codes, and technical IDs.
- Preserve literal template tokens exactly.
- Match the surrounding component density and style.
- Rewrite naturally in Russian instead of preserving English sentence structure.
