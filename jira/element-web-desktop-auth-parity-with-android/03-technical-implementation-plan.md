# 03. Technical Implementation Plan (apps/web)

## Общее решение
Добавить в `apps/web` отдельный слой custom auth (по аналогии с Android `CustomAuthService`) и переключать поведение по `isManagedHomeserver(hs)`.

## Конфиг и defaults
1. Проверить/зафиксировать в `apps/web/config.json`:
- `default_server_name = matrix.ibessonniy.ru`;
- `default_server_config.m.homeserver.base_url = https://matrix.ibessonniy.ru`.
2. Добавить runtime-конфиг custom auth (gateway URL, mode, client app, managed allowlist).
3. Политика managed allowlist:
- первичный источник: runtime (`GET /auth/public/config`);
- безопасный fallback в клиенте: `matrix.ibessonniy.ru`.

## Предлагаемая структура новых модулей
- `apps/web/src/custom-auth/config.ts`
- `apps/web/src/custom-auth/managedHomeserver.ts`
- `apps/web/src/custom-auth/api.ts`
- `apps/web/src/custom-auth/service.ts`
- `apps/web/src/custom-auth/draftStore.ts`
- `apps/web/src/custom-auth/types.ts`

## Точки интеграции
1. Login:
- `apps/web/src/Login.ts`
- `apps/web/src/components/structures/auth/Login.tsx`

2. Forgot password:
- `apps/web/src/PasswordReset.ts`
- `apps/web/src/components/structures/auth/ForgotPassword.tsx`

3. Registration:
- `apps/web/src/components/structures/auth/Registration.tsx`
- при необходимости выделить под-шаги в отдельные компоненты без изменения текущей визуальной системы.

## Техправила parity с Android
1. Заголовки gateway-запросов:
- `X-Client-Auth-Mode: custom_auth_v1`
- `X-Client-App: element-web-bessonniy`.

2. API parity:
- `POST /auth/login/password`
- `POST /auth/password/reset/request`
- `POST /auth/registration/start`
- `POST /auth/registration/verify-password`
- `GET /auth/registration/status`
- `POST /auth/registration/avatar/upload`
- `POST /auth/registration/complete`
- `GET /auth/public/config`

3. Совместимость:
- для managed HS gateway обязателен; при его недоступности legacy fallback не используется.
- для non-managed HS поведение остается стандартным Matrix flow.

## Критерии готовности
- Managed HS в web/desktop ведет себя так же, как Android по логике auth.
- Стили auth-экранов визуально не изменились.
- Non-managed HS работает по старому Matrix flow.
- Desktop (exe) автоматически получает новую логику через webapp-сборку.

## Тестирование
1. Unit:
- service-level тесты custom-auth API/error mapping;
- isManagedHomeserver gating;
- draft/resume lifecycle.

2. Integration/E2E (минимум smoke):
- login by email/login;
- forgot password uniform response;
- registration full cycle + resume;
- controlled error при недоступном gateway на managed HS;
- non-managed legacy flow unchanged.
