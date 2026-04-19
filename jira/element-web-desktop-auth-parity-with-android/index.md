# Auth parity: Element Web/Desktop <- Android custom auth

## Суть задачи
Внедрить в `projects/element-web` (а значит и в `apps/desktop`, который грузит webapp) логику авторизации/регистрации по тому же принципу, что уже реализован в `projects/element-x-android` и описан в задаче `jira/element-x-android-auth-redesign`.

Ключевые ограничения:
- визуально UI/стили в web/exe остаются текущими (без редизайна);
- меняем только бизнес-логику auth-flow и API-взаимодействие;
- сервер по умолчанию в web: `matrix.ibessonniy.ru` (как в Android).

## Документы задачи
- [01-context-and-scope.md](./01-context-and-scope.md) — контекст, границы, требования и non-goals.
- [02-target-auth-flow-web-desktop.md](./02-target-auth-flow-web-desktop.md) — целевой UX/flow для web/desktop с сохранением текущих стилей.
- [03-technical-implementation-plan.md](./03-technical-implementation-plan.md) — техплан внедрения в `apps/web` (файлы, модули, контракты, тесты).
- [04-risks-and-open-questions.md](./04-risks-and-open-questions.md) — риски, зафиксированные решения и эксплуатационные ограничения.
- [tasks.md](./tasks.md) — поэтапный план реализации с чекбоксами.

## Статус
Спецификация зафиксирована. Открытые вопросы закрыты, декомпозиция в `tasks.md` подготовлена.
