# 03. Backend и API спецификация

## Архитектурная модель
- Дорабатывается backend-слой в вашем контуре рядом с `matrix.ibessonniy.ru`.
- Стандартные Matrix endpoints (`/_matrix/client/*`) не ломаются.
- Новая логика email-паролей активируется только по явному клиентскому признаку (`custom_auth_v1`).
- Без признака нового режима все клиенты работают по старому протоколу Matrix login.

## Принятые бизнес-правила
- Email уникальный.
- Телефон уникальный.
- При регистрации пароль генерируется и отправляется на email.
- Отправленный пароль рабочий до следующего reset-запроса.
- При `Забыл пароль` отправляется новый пароль + логин.
- Ответ на reset наружу одинаковый (защита от перебора аккаунтов).
- Cooldown reset: 2 минуты.
- Rate-limit по email/логину/IP.
- Источник истины по аккаунтам и идентификаторам: Matrix.

## Контракты API (предлагаемый минимум)

### 1) Старт регистрации
`POST /auth/registration/start`
- Вход: `login`, `email`, `homeserver`.
- Проверки:
  - `login` соответствует `^[a-z]+$`;
  - уникальность `login`;
  - уникальность `email`.
- Действие:
  - генерация нового пароля;
  - отправка письма с `login` и `password`;
  - создание `registration_session_id`.
- Выход: `registration_session_id`, `expires_at`.

### 2) Подтверждение пароля из письма
`POST /auth/registration/verify-password`
- Вход: `registration_session_id`, `password`.
- Выход: `verified_token`, `expires_at`.

### 3) Статус регистрации (для resume)
`GET /auth/registration/status?registration_session_id=...`
- Выход: `status` (`pending`, `verified`, `expired`, `completed`), `expires_at`.
- Нужен для корректного восстановления регистрации после закрытия приложения.

### 4) Завершение регистрации
`POST /auth/registration/complete`
- Вход: `verified_token`, `display_name`, `phone`, `avatar_upload_ref?`.
- Важный момент:
  - `login`, `email`, `password` берутся из registration-сессии (не передаются заново клиентом).
- Проверки:
  - уникальность `phone`;
  - обязательность `phone`.
- Выход: Matrix-сессия или exchange-код для входа.

### 5) Resolve логина
`POST /auth/login/resolve`
- Вход: `identifier` (email или login), `homeserver`.
- Выход: `resolved_login`, `identifier_type`.

### 6) Запрос сброса пароля
`POST /auth/password/reset/request`
- Вход: `identifier` (email или login), `homeserver`.
- Поведение:
  - если аккаунт найден, генерируется новый пароль и отправляется письмо с `login + password`;
  - если не найден, наружу возвращается тот же ответ.
- Ограничения:
  - cooldown 2 минуты;
  - rate-limit по email/логину/IP.
- Выход (всегда одинаковый): `accepted=true`, `retry_after_seconds`.

### 7) Логин
- Старые/официальные клиенты: обычный Matrix login.
- Новый клиент:
  - для email сначала `resolve`, затем обычный Matrix login;
  - для login — сразу обычный Matrix login.

## Ошибки (минимум)
- `LOGIN_ALREADY_USED`
- `EMAIL_ALREADY_USED`
- `PHONE_ALREADY_USED`
- `REGISTRATION_SESSION_EXPIRED`
- `REGISTRATION_SESSION_INVALID`
- `RESET_RATE_LIMITED`
- `RESET_COOLDOWN_ACTIVE`

## Флаг нового режима (обратная совместимость)
Рекомендуемые заголовки:
- `X-Client-Auth-Mode: custom_auth_v1`
- `X-Client-App: element-x-android-bessonniy`

Правило:
- если флагов нет — никакой новой логики email-паролей не применяется;
- официальный Android/iOS/Desktop/Web не требует изменений.

## Безопасность и эксплуатация
- Принят осознанный риск: пароль доставляется по email и является рабочим.
- Минимальные обязательные защиты:
  - одинаковый публичный ответ на reset;
  - cooldown + rate-limit;
  - аудит-лог всех операций `start/verify/complete/reset`;
  - уведомление пользователя о каждом reset-событии по email;
  - исключение утечки паролей/PII в логах.

## Интеграция с Matrix
- Все учетные изменения синхронизируются с Matrix как с единственным источником истины.
- Если Matrix-слой не покрывает отдельные проверки напрямую (например, уникальность email/phone в нужной модели), backend использует синхронный индекс с Matrix как master-source.

## Наблюдаемость
- Метрики:
  - `registration_start_sent`
  - `registration_verify_ok/fail`
  - `registration_complete_ok/fail`
  - `registration_resume_attempt`
  - `password_reset_requested`
  - `password_reset_cooldown_blocked`
  - `password_reset_rate_limited`
  - `login_resolve_hit/miss`
  - `custom_auth_flag_on/off`
- Сквозной `request_id` на все auth-операции.
