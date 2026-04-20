# Element Web/Desktop: улучшение UX упоминаний (`@`)

## Суть задачи
В `projects/element-web` нужно улучшить пользовательский сценарий упоминаний в сообщениях:
- в списке автодополнения после `@` убрать серверный суффикс (`:homeserver`) из отображаемого текста пользователей;
- показывать список пользователей сразу после ввода `@`, без обязательного ввода первого символа имени;
- сохранить текущую Matrix-логику упоминаний (идентификация по MXID, корректные pills/mentions в отправленном сообщении).

Изменения должны работать одинаково в web и desktop (exe), так как используется общий фронтенд-код.

## Файлы задачи
- [01-context-and-scope.md](D:\angular5\matrix\jira\element-web-desktop-mentions-ux-improvements\01-context-and-scope.md) - контекст, цель, границы и допущения.
- [02-functional-spec.md](D:\angular5\matrix\jira\element-web-desktop-mentions-ux-improvements\02-functional-spec.md) - функциональные требования и критерии приемки.
- [03-open-questions.md](D:\angular5\matrix\jira\element-web-desktop-mentions-ux-improvements\03-open-questions.md) - решения по спорным точкам и риски.
- [tasks.md](D:\angular5\matrix\jira\element-web-desktop-mentions-ux-improvements\tasks.md) - этапы реализации с чекбоксами.

## Статус
Спецификация подготовлена, реализация завершена, чекбоксы закрыты.
