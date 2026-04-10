# Tasks: Element X Android Auth Redesign (MVP -> Prod)

## Этап 0. Организация и фиксация baseline
- [ ] T0.1 Зафиксировать текущий `index.md` как baseline спецификации (`draft v4.3`) перед началом реализации.
- [ ] T0.2 Убедиться, что подмодуль `projects/matrix-auth-gateway` инициализирован и указывает на рабочий commit.
- [ ] T0.3 Создать релизную ветку для реализации MVP (backend + Android + docs sync).
- [ ] T0.4 Зафиксировать критерии MVP: без блокировки на финальные PII/SMTP vendor (они post-MVP).

## Этап 1. Backend `matrix-auth-gateway` (MVP)
- [x] T1.1 Поднять каркас сервиса на `Go` с конфигурацией через `app.env`.
- [x] T1.2 Реализовать `POST /auth/registration/start` (login/email validation, уникальность, rate-limit, cooldown, SMTP send, session create).
- [x] T1.3 Реализовать `POST /auth/registration/verify-password` (hash compare, attempts limit, lockout, verified token).
- [x] T1.4 Реализовать `GET /auth/registration/status` для resume-сценария.
- [x] T1.5 Реализовать `POST /auth/registration/avatar/upload` (mime/size checks, session binding).
- [x] T1.6 Реализовать `POST /auth/registration/complete` (display name, phone required, phone normalization, Matrix session return).
- [x] T1.7 Реализовать `POST /auth/login/password` (identifier login/email, internal resolve, anti-enumeration, unified `LOGIN_FAILED`).
- [x] T1.8 Реализовать `POST /auth/password/reset/request` (uniform public response, cooldown/rate-limit, email recovery rules).
- [x] T1.9 Реализовать fail-safe логику SMTP <-> Matrix для registration/reset (без состояния “пароль сменился, письмо не ушло”).
- [x] T1.10 Реализовать хранение флагов `auth_origin`/`email_recovery_enabled` в Matrix account data (`com.ibessonniy.auth_meta`).
- [x] T1.11 Реализовать Redis-reservation для `login/email/phone` с TTL и cleanup.
- [x] T1.12 Включить allowlist managed homeservers и ошибку `CUSTOM_AUTH_NOT_AVAILABLE_FOR_HOMESERVER`.

## Этап 1A. Детализация backend по модулям/файлам (`projects/matrix-auth-gateway`)
- [x] T1A.1 Инициализировать `go.mod` и базовые каталоги проекта.
- [x] T1A.2 Создать точку входа `cmd/auth-gateway/main.go` (bootstrap config, logger, http server, graceful shutdown).
- [x] T1A.3 Реализовать загрузку env в `internal/config/config.go` (`app.env`, обязательные/опциональные параметры, дефолты).
- [x] T1A.4 Добавить валидацию конфига в `internal/config/validate.go` (fatal при критичных пропусках).
- [x] T1A.5 Реализовать HTTP-роутер в `internal/transport/http/router.go` (версионирование, middleware chain).
- [x] T1A.6 Реализовать middleware в `internal/transport/http/middleware/` (`request_id`, recovery, auth-mode check, rate-limit wrapper).
- [x] T1A.7 Добавить handler health/metrics в `internal/transport/http/handlers/system_handler.go`.
- [x] T1A.8 Добавить auth handlers в `internal/transport/http/handlers/auth_handler.go` (`registration/*`, `login/password`, `password/reset/request`).
- [x] T1A.9 Описать request/response DTO в `internal/transport/http/dto/` с единым error-model.
- [x] T1A.10 Реализовать use cases регистрации в `internal/usecase/registration/` (`start`, `verify`, `status`, `complete`, `avatar_upload`).
- [x] T1A.11 Реализовать use cases логина/сброса в `internal/usecase/auth/` (`login_by_identifier`, `reset_request`).
- [x] T1A.12 Реализовать сервис генерации/проверки паролей в `internal/security/password/` (`policy`, `argon2id`, constant-time compare).
- [x] T1A.13 Реализовать сервис нормализации идентификаторов в `internal/domain/identity/` (`login`, `email_norm`, `phone_unique_key`).
- [x] T1A.14 Реализовать Redis-репозиторий в `internal/repository/redis/` (session store, reservation keys, cooldown, TTL cleanup hooks).
- [x] T1A.15 Реализовать интеграцию с Matrix в `internal/integrations/matrix/` (account data flags, user create/update, login/session).
- [x] T1A.16 Реализовать SMTP-клиент в `internal/integrations/smtp/` (timeouts, retry backoff, sanitized logging).
- [x] T1A.17 Реализовать fail-safe orchestration SMTP<->Matrix в `internal/usecase/auth/reset_orchestrator.go` и `internal/usecase/registration/start_orchestrator.go`.
- [x] T1A.18 Реализовать allowlist managed homeservers в `internal/security/homeserver_policy.go`.
- [x] T1A.19 Реализовать унифицированные ошибки в `internal/domain/errors/errors.go` (`LOGIN_FAILED`, `RESET_*`, `CUSTOM_AUTH_NOT_AVAILABLE_FOR_HOMESERVER` и т.д.).
- [x] T1A.20 Реализовать аудит/метрики в `internal/observability/` (`audit_events.go`, `metrics.go`, `logger.go`).
- [x] T1A.21 Добавить unit-тесты usecase-слоя в `internal/usecase/**/**_test.go`.
- [x] T1A.22 Добавить integration-тесты transport+usecase в `tests/integration/` (happy path + негативные кейсы anti-enumeration/fail-safe).
- [x] T1A.23 Подготовить `.env.example` в корне backend-репозитория на базе утвержденного шаблона.
- [x] T1A.24 Обновить `projects/matrix-auth-gateway/README.md` (локальный запуск, env, API overview, ограничения MVP).

## Этап 2. Безопасность и наблюдаемость backend
- [x] T2.1 Убрать хранение plaintext-паролей (только hash, recommended `argon2id`).
- [x] T2.2 Добавить constant-time compare для verify.
- [x] T2.3 Добавить анти-enumeration задержку для негативных login-ответов (`LOGIN_FAILED_MIN_DELAY_MS`).
- [x] T2.4 Включить структурированные логи с редактированием PII/секретов.
- [x] T2.5 Добавить audit events: `start/verify/complete/reset/login-by-identifier`.
- [x] T2.6 Добавить health endpoint и метрики (`registration_*`, `password_reset_*`, `login_identifier_*`).
- [x] T2.7 Настроить аварийный toggle `CUSTOM_AUTH_V1_ENABLED`.

## Этап 3. Android-клиент `element-x-android` (MVP flow)
- [x] T3.1 Реализовать экран `Сервер` с дефолтом `matrix.ibessonniy.ru` и проверкой managed homeserver.
- [x] T3.2 Реализовать экран выбора `Регистрация` / `Авторизация`.
- [x] T3.3 Реализовать подфлоу регистрации R1-R4 по спецификации.
- [x] T3.4 Реализовать persistence незавершенной регистрации (resume/clear draft).
- [x] T3.5 Реализовать авторизацию через backend `login-by-identifier` (без публичного resolve).
- [x] T3.6 Реализовать `Забыл пароль` с одинаковым внешним UX-ответом.
- [x] T3.7 Реализовать phone mask `+7 (999) 999 99 99` и backend-ready нормализацию.
- [x] T3.8 Добавить ссылки на PII/Terms (временные URL для MVP, финальные перед prod).
- [x] T3.9 Убедиться, что старый Matrix login доступен за пределами `custom_auth_v1` режима.

## Этап 4. Инфраструктура и выкладка MVP
- [ ] T4.1 Подготовить DNS `auth.matrix.ibessonniy.ru` (A record на VPS).
- [ ] T4.2 Выпустить TLS-сертификат для `auth.matrix.ibessonniy.ru`.
- [ ] T4.3 Развернуть `auth-gateway` по runbook в `/opt/element-auth-gateway` + `/etc/element-auth-gateway`.
- [ ] T4.4 Настроить `systemd` unit под `element-auth` (не `root`).
- [ ] T4.5 Настроить `nginx` reverse proxy на `127.0.0.1:8091`.
- [ ] T4.6 Подключить Redis и проверить ACL/доступность.
- [ ] T4.7 Настроить journald limits, алерты 5xx/SMTP/disk/service-down.
- [ ] T4.8 Проверить rollback: `current -> prev` + `CUSTOM_AUTH_V1_ENABLED=false`.

## Этап 5. Тестирование MVP (обязательно перед пилотом)
- [ ] T5.1 E2E регистрация: login+email -> письмо -> verify -> профиль -> вход.
- [ ] T5.2 E2E логин по login и по email.
- [ ] T5.3 E2E reset: uniform response, cooldown 2 минуты, rate-limit.
- [ ] T5.4 E2E resume незавершенной регистрации после закрытия приложения.
- [ ] T5.5 Негативные тесты: дубли email/phone/login, невалидный RU phone, истекшая session.
- [ ] T5.6 Тест анти-enumeration: одинаковые внешние ответы/статусы для негативных кейсов.
- [ ] T5.7 Тест обратной совместимости: старые/официальные клиенты логинятся как раньше.
- [ ] T5.8 Тест отказов SMTP/Matrix на reset/register (проверка fail-safe и compensating behavior).

## Этап 6. MVP релиз
- [ ] T6.1 Зафиксировать версии backend submodule + Android commit в релизной заметке.
- [ ] T6.2 Включить `custom_auth_v1` для пилотной группы/ограниченного контура.
- [ ] T6.3 Отслеживать метрики и ошибки первые 48 часов.
- [ ] T6.4 Подготовить решение go/no-go для расширения охвата.

## Этап 7. Post-MVP / Prod hardening (отложено)
- [ ] T7.1 Утвердить финального SMTP-провайдера с заказчиком.
- [ ] T7.2 Настроить PROD почтовый контур (`SPF`, `DKIM`, `DMARC`, SLA/alerts).
- [ ] T7.3 Закрыть юридический блок PII (retention/deletion/consent/DPA + финальные ссылки).
- [ ] T7.4 Выполнить миграционный этап для `legacy/admin_manual` (анализ дублей и точечное включение recovery).
- [ ] T7.5 Пересмотреть лимиты/таймауты по итогам MVP-телеметрии и зафиксировать PROD значения.

## Definition of Done (MVP)
- [ ] D1 Все задачи этапов 1-6 выполнены и отмечены.
- [ ] D2 Нет блокирующих регрессий стандартного Matrix login.
- [ ] D3 Новый сценарий стабильно работает в пилоте с приемлемыми метриками ошибок.
- [ ] D4 Документация синхронизирована с фактической реализацией (API, env, runbook).


