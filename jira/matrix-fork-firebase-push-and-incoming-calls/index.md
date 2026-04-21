# Matrix Fork: Firebase Push + Incoming Calls

## Суть задачи
Подготовить архитектуру и план внедрения для форка `Element X Android` с новым брендом (`applicationId`, название, иконка), чтобы гарантированно работали:
- push-уведомления;
- входящие звонки.

Дополнительное зафиксированное требование:
- официальный `Element X` из Google Play и форкнутое приложение должны работать параллельно по push и звонкам;
- дубли push/входящих при использовании одного аккаунта в двух приложениях допустимы.

Ключевой вопрос: какие параметры Firebase и push-стека допустимо и нужно хранить в backend env (включая `matrix-auth-gateway`), а какие должны оставаться в Android-конфиге/сборке.

## Файлы задачи
- [01-context-and-current-state.md](./01-context-and-current-state.md) - текущий контур и факты по серверу/клиенту.
- [02-firebase-env-and-security-decision.md](./02-firebase-env-and-security-decision.md) - решение по Firebase-параметрам в env backend.
- [03-target-architecture.md](./03-target-architecture.md) - целевая архитектура push + incoming calls.
- [04-implementation-plan.md](./04-implementation-plan.md) - этапный план внедрения.
- [05-risks-and-open-questions.md](./05-risks-and-open-questions.md) - риски, блокеры и вопросы на согласование.

## Статус
Спецификация создана.  
`tasks.md` пока не создается: сначала нужно закрыть открытые инфраструктурные/security-вопросы.
