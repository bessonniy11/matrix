# Element Web/Desktop: сжатие медиа (parity с Android)

## Суть задачи
В `projects/element-web` нужно внедрить предобработку медиа перед отправкой сообщений, аналогичную Android-подходу:
- сжатие/оптимизация изображений до upload;
- сжатие (транскодинг) видео до upload;
- сохранение текущей Matrix-логики отправки и E2EE;
- одинаковое поведение для web и desktop (Windows/macOS, так как desktop собирается из web-кода через Electron).

Отдельно фиксируем future-направление: проверить iOS и при необходимости сделать аналогичный подход там, но не в рамках текущей реализации.

## Файлы задачи
- [01-context-and-scope.md](D:\angular5\matrix\jira\element-web-desktop-media-compression-parity-with-android\01-context-and-scope.md) - контекст, цель, границы.
- [02-functional-spec.md](D:\angular5\matrix\jira\element-web-desktop-media-compression-parity-with-android\02-functional-spec.md) - функциональные требования и критерии приемки.
- [03-technical-implementation-plan.md](D:\angular5\matrix\jira\element-web-desktop-media-compression-parity-with-android\03-technical-implementation-plan.md) - технический план внедрения.
- [04-risks-and-open-questions.md](D:\angular5\matrix\jira\element-web-desktop-media-compression-parity-with-android\04-risks-and-open-questions.md) - риски и открытые вопросы.
- [tasks.md](D:\angular5\matrix\jira\element-web-desktop-media-compression-parity-with-android\tasks.md) - этапы реализации с чекбоксами.

## Статус
Спецификация создана, готова к реализации.
