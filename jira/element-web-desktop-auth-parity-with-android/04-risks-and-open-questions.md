# 04. Risks & Open Questions

## Риски
1. Регрессия стандартного Matrix login/register flow.
- Митигация: strict gating по managed homeserver + regression smoke на non-managed.

2. Неполная parity с Android (расхождение UX-сценариев).
- Митигация: принимать Android `custom_auth` как source-of-truth для логики и edge-cases.

3. Протечки информации при reset/login errors.
- Митигация: одинаковый пользовательский ответ и нормализованный error mapping.

4. Состояние незавершенной регистрации в web.
- Митигация: явная модель draft + обработка expired/invalid session.

## Принятые решения (зафиксировано)
1. Значение `X-Client-App` для web:
- `element-web-bessonniy`.

2. Источник managed allowlist:
- первичный: runtime-ответ `GET /auth/public/config`;
- fallback в клиенте: `matrix.ibessonniy.ru`.

3. Политика недоступности gateway:
- для managed homeserver gateway считается обязательным;
- при недоступности gateway legacy Matrix fallback не используется;
- клиент показывает контролируемую ошибку и предлагает повторить попытку.

4. Политика регистрации на non-managed homeserver:
- делаем по логике Android;
- custom registration не активируется;
- стандартный Matrix login/register flow остается доступным.

## Статус
Открытые вопросы закрыты. Документация готова к исполнению по `tasks.md`.
