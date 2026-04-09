# 03. Backend и API спецификация

## Почему backend обязателен
Требуемый сценарий (email-шаг, поиск логина по email, обязательный телефон, анкета профиля) не покрывается текущим клиентским Matrix login API в проекте и требует отдельного backend-контракта.

## Принятое архитектурное решение
- Да, backend дорабатывается на стороне вашего серверного контура, где развернут `matrix.ibessonniy.ru`.
- Базовая Matrix-логика авторизации не меняется и остается полностью совместимой.
- Новый сценарий реализуется как отдельный auth-layer (gateway/service), а не как ломающее изменение стандартного Matrix API.

## Предлагаемый минимальный API-контракт

### 1) Инициация регистрации
`POST /auth/registration/start`
- Вход: `email`, `homeserver`.
- Выход: `registration_session_id`, `delivery_channel`, `expires_at`.
- Действие: отправить одноразовый код/секрет на email.

### 2) Подтверждение email-кода
`POST /auth/registration/verify`
- Вход: `registration_session_id`, `code`.
- Выход: `verified_token`, `expires_at`.

### 3) Проверка логина
`POST /auth/registration/check-login`
- Вход: `verified_token`, `login`.
- Выход: `available: boolean`, `reason`.

### 4) Завершение регистрации
`POST /auth/registration/complete`
- Вход: `verified_token`, `login`, `display_name`, `phone`, `email(read-only from session)`, `password`, `avatar_upload_ref`.
- Выход: либо готовая Matrix-сессия (access token + user id + device id), либо одноразовый обменный код для получения Matrix-сессии.

### 5) Resolve логина по email
`POST /auth/login/resolve`
- Вход: `identifier` (email или login), `homeserver`.
- Выход: `resolved_login`, `identifier_type`.

### 6) Логин
- Для старых и существующих пользователей: стандартный Matrix login по `логин + пароль`.
- Для нового клиента можно использовать resolve-этап перед стандартным Matrix login (если введен email).

## Флаг включения новой логики (обратная совместимость)
- Новая логика регистрации/resolve срабатывает только при явном признаке нового клиента.
- Рекомендуемый механизм:
  - заголовок: `X-Client-Auth-Mode: custom_auth_v1`;
  - заголовок: `X-Client-App: element-x-android-bessonniy`.
- Если флаг не передан:
  - backend не запускает новый registration flow;
  - стандартная авторизация Matrix работает как раньше;
  - официальные клиенты (Android/iOS/Web/другие версии) не затрагиваются.
- Для защиты от случайного/чужого включения режима добавить allowlist client-id или подпись запроса (HMAC/JWT между вашим приложением и auth-layer).

## Поведение для существующих пользователей
- Пользователи, уже зарегистрированные ранее в классическом/официальном приложении, продолжают входить по старой схеме без изменений.
- Миграция credential-flow для старых клиентов не требуется.
- Новый email-код применяется только к новому процессу регистрации.

## Security и compliance требования
- Нельзя отправлять постоянный пароль пользователя по email.
- Одноразовый код/секрет с коротким TTL и ограничением попыток.
- После успешной верификации пользователь задает собственный постоянный пароль.
- Rate-limit на email и IP.
- CAPTCHA или антибот на `start/verify` при аномалиях.
- Логи без утечки PII/секретов.
- Телефон и email — PII: хранение/шифрование/retention-policy и legal-основание.

## Интеграция с Matrix
- Вариант 1: backend создаёт пользователя через админ-контур HS (строго ограниченный сервисный доступ).
- Вариант 2: backend оркестрирует клиентскую регистрацию через Matrix registration API и policy-слой.
- В обоих вариантах нужен аудит и ограничения по правам сервисного токена.
- Важно: стандартные endpoints `/_matrix/client/*` остаются стандартными и обратно совместимыми.

## SLA/наблюдаемость
- Явные коды ошибок для каждого шага.
- Идемпотентность для `start` и `complete`.
- Метрики: `start_sent`, `verify_ok`, `verify_fail`, `complete_ok`, `login_resolve_hit/miss`.
- Отдельные метрики по флагу: `custom_auth_flag_on/off`, `custom_auth_rejected`.
- Трассировка request-id сквозь клиент и backend.
