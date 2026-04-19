# Tasks: Element Web/Desktop auth parity with Android

## Этап 0. Фиксация решения и preflight
- [x] T0.1 Зафиксировать архитектурные решения по `X-Client-App`, allowlist, fallback policy и non-managed policy.
- [ ] T0.2 Уточнить runtime-конфигурацию `auth-gateway` для web (`/auth/public/config`) и формат обязательных полей.
- [ ] T0.3 Подтвердить финальный список managed homeserver для fallback-конфига клиента.

## Этап 1. Базовый custom-auth слой в apps/web
- [ ] T1.1 Добавить `apps/web/src/custom-auth/types.ts` (контракты DTO/ошибок).
- [ ] T1.2 Добавить `apps/web/src/custom-auth/config.ts` (gateway URL, mode, app id, fallback allowlist).
- [ ] T1.3 Добавить `apps/web/src/custom-auth/managedHomeserver.ts` (gating логика).
- [ ] T1.4 Добавить `apps/web/src/custom-auth/api.ts` (HTTP-клиент и заголовки `X-Client-Auth-Mode`, `X-Client-App`).
- [ ] T1.5 Добавить `apps/web/src/custom-auth/service.ts` (domain-level методы login/reset/registration/status/legal links).

## Этап 2. Login интеграция
- [ ] T2.1 Обновить `apps/web/src/Login.ts`: для managed HS использовать `POST /auth/login/password`.
- [ ] T2.2 Обновить mapping ошибок login под controlled user-facing messages.
- [ ] T2.3 Для managed HS убрать legacy fallback при недоступности gateway.
- [ ] T2.4 Для non-managed HS оставить текущий Matrix login flow без изменений.

## Этап 3. Forgot Password интеграция
- [ ] T3.1 Обновить `apps/web/src/PasswordReset.ts` и/или `ForgotPassword.tsx` для managed HS на `POST /auth/password/reset/request`.
- [ ] T3.2 Обеспечить uniform UX-ответ без утечки существования аккаунта.
- [ ] T3.3 Реализовать cooldown/retry-after поведение в UI по ответу backend.
- [ ] T3.4 Для non-managed HS сохранить legacy Matrix reset.

## Этап 4. Registration custom flow
- [ ] T4.1 Реализовать шаг `RegistrationStart` (`login + email`) с Android-parity валидациями.
- [ ] T4.2 Реализовать шаг `RegistrationVerify` (`registration_session_id + password from email`).
- [ ] T4.3 Реализовать шаг `RegistrationProfile` (`display_name`, обязательный `phone`, опциональный avatar).
- [ ] T4.4 Реализовать `RegistrationComplete` и импорт Matrix-сессии в web lifecycle.
- [ ] T4.5 Для managed HS отключить legacy регистрацию и использовать только custom registration.
- [ ] T4.6 Для non-managed HS сохранить legacy Matrix registration flow.

## Этап 5. Resume и локальное состояние
- [ ] T5.1 Добавить `apps/web/src/custom-auth/draftStore.ts` (черновик регистрации).
- [ ] T5.2 Добавить проверку `GET /auth/registration/status` при восстановлении.
- [ ] T5.3 Реализовать выбор пользователя: продолжить регистрацию или начать заново.
- [ ] T5.4 Обработать `expired/invalid` registration-session с корректным возвратом на старт.

## Этап 6. Конфиг и совместимость desktop
- [ ] T6.1 Зафиксировать `apps/web/config.json`: default server `matrix.ibessonniy.ru`.
- [ ] T6.2 Проверить, что desktop получает новую auth-логику без изменений в electron-main (через webapp).
- [ ] T6.3 Проверить, что визуальные стили auth-экранов не изменились.

## Этап 7. Тестирование
- [ ] T7.1 Unit-тесты для custom-auth service/gating/error mapping.
- [ ] T7.2 Unit-тесты для draft/resume и `registration/status` обработки.
- [ ] T7.3 Smoke test: managed login by email/login.
- [ ] T7.4 Smoke test: managed forgot password uniform response.
- [ ] T7.5 Smoke test: managed registration full cycle + resume.
- [ ] T7.6 Smoke test: controlled error при недоступном gateway на managed HS.
- [ ] T7.7 Smoke test: non-managed legacy login/register/reset unchanged.

## Этап 8. Финализация
- [ ] T8.1 Обновить README (разделы по запуску web/desktop auth сценариев).
- [ ] T8.2 Подготовить короткий release note по изменению auth-flow.
- [ ] T8.3 Сформировать checklist ручной приемки для QA/PO.
