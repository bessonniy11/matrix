# Element Web/Desktop: группы, папки и пузыри сообщений

## Суть задачи
Применить в `projects/element-web` тот же пользовательский подход, что уже реализован в Android:
- для новых установок по умолчанию использовать вид сообщений `Пузыри`;
- в русской локали переименовать пользовательский термин `Комната/Комнаты` в `Группа/Группы`;
- в русской локали переименовать пользовательский термин `Пространство/Пространства` в `Папка/Папки`;
- создание новых папок (технически `space`) оставить только в приватном режиме.

Логика Matrix-сущностей не меняется: это только UX/терминология и дефолт отображения.

## Файлы задачи
- [01-context-and-goal.md](d:/angular5/matrix/jira/element-web-desktop-folders-and-message-bubbles/01-context-and-goal.md) — контекст, цели, границы и допущения.
- [02-functional-spec.md](d:/angular5/matrix/jira/element-web-desktop-folders-and-message-bubbles/02-functional-spec.md) — функциональные требования и критерии приемки.
- [03-open-questions.md](d:/angular5/matrix/jira/element-web-desktop-folders-and-message-bubbles/03-open-questions.md) — зафиксированные решения по спорным точкам.
- [tasks.md](d:/angular5/matrix/jira/element-web-desktop-folders-and-message-bubbles/tasks.md) — декомпозиция этапов реализации с чекбоксами.

## Статус
Спецификация для web/desktop подготовлена на основе Android-решения и готова к реализации.
