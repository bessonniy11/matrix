# 03. Backend и API спецификация

## Архитектурная модель
- Дорабатывается backend-слой в вашем контуре рядом с `matrix.ibessonniy.ru`.
- Стандартные Matrix endpoints (`/_matrix/client/*`) не ломаются.
- Новая логика email-паролей активируется только по явному клиентскому признаку (`custom_auth_v1`).
- Без признака нового режима все клиенты работают по старому протоколу Matrix login.

## Технологическое решение (зафиксировано)
- Новый backend реализуется как отдельный сервис `auth-gateway` (дополнительный слой, не замена Synapse).
- Стек `auth-gateway`: `Go` (основной API), `Redis` (сессии регистрации, cooldown, rate-limit), `SMTP` (почта).
- Режим запуска: отдельный `systemd`-сервис на текущем VPS.
- `Synapse` остается единственным источником истины по пользователям и паролям.

## Границы MVP и прода
- Для MVP/первичных тестов допускается временная почтовая схема с неполной доставляемостью.
- Для прод-запуска обязательны: согласованный SMTP-провайдер, DNS-почтовые записи, финальные SLA/алерты, юридические тексты по PII.
- PII-ссылки в UI обязательны к прод-запуску; для MVP блокирующим условием не являются.

## SMTP-стратегия (финально зафиксировано, provider TBD)
- Для прод-среды используется внешний SMTP-провайдер (transactional email).
- Конкретный провайдер (`Postmark`/`Brevo`/`Mailgun`/`SES` или иной) выбирается отдельно с заказчиком.
- Для пилота/демо допускается временный SMTP-канал с пониженной гарантией доставки.
- В `auth-gateway` SMTP-провайдер должен быть заменяемым через конфигурацию (`app.env`) без изменения бизнес-логики.
- В проде обязательны:
  - `SPF`, `DKIM`, `DMARC` для домена отправки;
  - TLS при отправке (`587 + STARTTLS` или эквивалент провайдера);
  - ретраи отправки и алерты на сбои доставки.

## SMTP/SLA baseline (через env)
- На текущем этапе принимается практичный baseline, который выносится в `.env` и может быть изменен без перекомпиляции:
  - `SMTP_CONNECT_TIMEOUT_SECONDS=10`
  - `SMTP_SEND_TIMEOUT_SECONDS=20`
  - `SMTP_RETRY_COUNT=3`
  - `SMTP_RETRY_BACKOFF_SECONDS=10,60,300`
  - `SMTP_MAX_ATTEMPTS_PER_ADDRESS_PER_HOUR=5`
  - `SMTP_ALERT_FAILURE_RATE_PERCENT=5`
  - `SMTP_ALERT_QUEUE_AGE_SECONDS=300`
- Для MVP можно использовать те же переменные с более мягкими алертами.
- Для прода значения утверждаются отдельно вместе с заказчиком.

## Требование к `.env.example`
- В репозитории backend обязателен `.env.example` с комментариями к каждому параметру.
- Для SMTP/лимитов комментарии должны пояснять:
  - что делает параметр;
  - рекомендуемое значение для MVP;
  - рекомендуемое значение для прода;
  - последствия заниженных/завышенных значений.

## Хранение исходников backend (зафиксировано)
- Backend-исходники ведутся в отдельном репозитории `matrix-auth-gateway`.
- В рамках текущего monorepo он подключен как git submodule: `projects/matrix-auth-gateway`.
- Родительский репозиторий фиксирует конкретный commit submodule (gitlink), что позволяет синхронизировать документацию, Android-клиент и backend-версию.

## Сетевой контракт и изоляция
- Публичный endpoint новой логики: отдельный домен `auth.matrix.ibessonniy.ru` (рекомендуемо).
- Внутренний порт `auth-gateway`: `127.0.0.1:8091`.
- `nginx` проксирует только auth-роуты gateway и не вмешивается в `/_matrix/*`.
- При отказе/отключении `auth-gateway` стандартный Matrix login продолжает работать.

## Область действия нового сценария
- `custom_auth_v1` разрешен только для управляемых homeserver из allowlist (минимум `matrix.ibessonniy.ru`).
- Для любого homeserver вне allowlist backend возвращает `CUSTOM_AUTH_NOT_AVAILABLE_FOR_HOMESERVER`, а клиент использует стандартный Matrix-flow.
- Это обязательное правило, иначе появляется риск SSRF/размывания trust boundary.

## Принятые бизнес-правила
- Email уникальный.
- Телефон уникальный.
- Телефон хранится только в Matrix (без отдельного служебного хранилища телефонов).
- При регистрации пароль генерируется и отправляется на email.
- Отправленный пароль рабочий до следующего reset-запроса.
- При `Забыл пароль` отправляется новый пароль + логин.
- Ответ на reset наружу одинаковый (защита от перебора аккаунтов).
- Cooldown reset: 2 минуты.
- Rate-limit по email/логину/IP.
- Источник истины по аккаунтам и идентификаторам: Matrix.

## Классы пользователей и флаги
- Для каждого аккаунта фиксируется `auth_origin`:
  - `custom_auth_v1` — зарегистрирован через новый сценарий;
  - `admin_manual` — создан вручную администратором;
  - `legacy` — существующий исторический аккаунт.
- Для email-восстановления используется флаг `email_recovery_enabled`:
  - для `custom_auth_v1` по умолчанию `true`;
  - для `admin_manual` и `legacy` по умолчанию `false` до явной привязки/валидации email.
- `reset` не должен работать по аккаунтам без `email_recovery_enabled=true`.
- Вход по email допускается только при единственном валидном соответствии `email -> login`; при отсутствии/неоднозначности используется тот же внешний ответ, что и при неверном пароле.
- Внешний ответ reset при этом остается одинаковым (без утечки наличия/статуса аккаунта).
- Управление ручными пользователями и их атрибутами выполняется через существующий `synapse-admin`; отдельная кастомная админка не требуется.

### Варианты хранения флагов (и выбранный подход)
Варианты:
1. Хранить флаги в Matrix account data пользователя (кастомный namespace, например `com.ibessonniy.auth_meta`).
2. Хранить флаги в отдельной служебной БД backend.
3. Хранить только в Redis.

Решение для проекта:
- Источник истины: вариант 1 (Matrix account data).
- Для ускорения допускается кэш в Redis, но без статуса source-of-truth.
- Варианты 2 и 3 как основной источник отклоняются на текущем этапе.

### Финальная политика хранения флагов (утверждено)
- Флаги хранятся в Matrix account data пользователя в кастомном namespace `com.ibessonniy.auth_meta`.
- Минимальный набор:
  - `auth_origin`: `custom_auth_v1 | admin_manual | legacy`;
  - `email_recovery_enabled`: `true | false`.
- Правила по умолчанию:
  - если запись отсутствует, backend трактует пользователя как `legacy` и `email_recovery_enabled=false`;
  - для новых регистраций через новый flow backend создает запись с `auth_origin=custom_auth_v1` и `email_recovery_enabled=true`.

## Нормализация идентификаторов
- Email сравнивается в нормализованном виде: `trim` + `lowercase` всего адреса, без provider-specific преобразований (без удаления точек/плюс-алиасов).
- Поддерживаются только российские телефоны (`+7`).
- Номер телефона в API принимается в пользовательском формате, затем нормализуется:
  - удаляются нецифровые символы;
  - допускаются формы `+7XXXXXXXXXX`, `7XXXXXXXXXX`, `8XXXXXXXXXX`;
  - все формы приводятся к canonical `+7XXXXXXXXXX`.
- Для проверки уникальности используется `phone_unique_key` = 10 цифр после кода страны (`9636294882`).
- Все проверки уникальности выполняются по нормализованным значениям (`email_norm`, `phone_unique_key`).
- Верификация телефона по SMS/звонку не требуется.

### Варианты обеспечения уникальности phone/email без отдельной БД
Варианты:
1. Только проверка через Matrix API перед созданием пользователя (без блокировок).
2. Redis-reservation + lock + финальная проверка перед commit.
3. Отдельная SQL-таблица уникальности в backend.

Решение для проекта:
- Для MVP/пилота: вариант 2.
- Источник истины по аккаунту остается Matrix, но уникальность защищается от гонок через Redis-reservation:
  - `reserve:login:<login>`
  - `reserve:email:<email_norm>`
  - `reserve:phone:<phone_unique_key>`
- Резервации короткоживущие (TTL), освобождаются при `complete/expire`.

## Миграционная политика для legacy/admin_manual (утверждено)
- Цель: не ломать старых и вручную созданных пользователей при включении новой логики.
- Правило MVP:
  - новый email-reset включается автоматически только для `custom_auth_v1`;
  - для `legacy` и `admin_manual` действует safe-default: `email_recovery_enabled=false`;
  - стандартный вход `login + password` работает без изменений для всех.
- Перед расширением на legacy/admin_manual выполняется отдельная миграционная операция:
  - отчёт по пользователям без email;
  - отчёт по дублям email/phone;
  - точечное включение `email_recovery_enabled=true` только для чистых аккаунтов.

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
  - в registration-session сохраняется только криптостойкий хэш пароля (без plaintext);
  - создание `registration_session_id`.
- Выход: `registration_session_id`, `expires_at`.
- Защиты:
  - rate-limit + cooldown на повторный start по login/email/IP;
  - idempotency-key (рекомендуемо), чтобы не плодить письма при повторной отправке одного и того же запроса;
  - reservation на `login/email` до истечения `registration_session_id`.
- Политика пароля:
  - длина: не менее `8` символов;
  - состав: латинские буквы в разных регистрах + цифры.

### 2) Подтверждение пароля из письма
`POST /auth/registration/verify-password`
- Вход: `registration_session_id`, `password`.
- Выход: `verified_token`, `expires_at`.
- Сравнение пароля: только по хэшу из registration-session и в constant-time режиме.
- Защиты:
  - лимит попыток ввода пароля в рамках registration-session;
  - lockout сессии после исчерпания попыток;
  - rate-limit по IP/сессии.

### 3) Статус регистрации (для resume)
`GET /auth/registration/status?registration_session_id=...`
- Выход: `status` (`pending`, `verified`, `expired`, `completed`), `expires_at`.
- Нужен для корректного восстановления регистрации после закрытия приложения.

### 3b) Загрузка аватара (опционально для UX, поддержано API)
`POST /auth/registration/avatar/upload`
- Вход: `registration_session_id`, файл изображения.
- Выход: `avatar_upload_ref`.
- Ограничения:
  - допустимые mime-type: `image/jpeg`, `image/png`, `image/webp`;
  - ограничение размера файла (например, до `5MB`);
  - `avatar_upload_ref` привязан к конкретной registration-session.

### 4) Завершение регистрации
`POST /auth/registration/complete`
- Вход: `verified_token`, `display_name`, `phone`, `avatar_upload_ref?`.
- Важный момент:
  - `login`, `email`, `password` берутся из registration-сессии (не передаются заново клиентом).
- Проверки:
  - телефон после нормализации должен быть валидным RU-номером;
  - уникальность `phone`;
  - обязательность `phone`.
- Выход: готовая Matrix-сессия (`access_token`, `refresh_token` если включен, `user_id`, `device_id`), чтобы пользователь сразу попадал в приложение без повторного ручного ввода.
- Семантика `verified_token`:
  - одноразовый;
  - короткоживущий;
  - инвалидируется после успешного `complete`.

### 5) Логин по идентификатору (без раскрытия логина)
`POST /auth/login/password`
- Вход: `identifier` (email или login), `password`, `homeserver`.
- Поведение:
  - backend выполняет внутренний resolve `email -> login` (если нужен);
  - при неверном пароле, отсутствии аккаунта, неоднозначном email, отключенном custom-flow или неподдерживаемом homeserver возвращается один и тот же внешний результат ошибки;
  - отдельный публичный endpoint с выдачей `resolved_login` не используется.
- Выход:
  - успех: Matrix-сессия (`access_token`, `refresh_token?`, `user_id`, `device_id`);
  - ошибка: единый `LOGIN_FAILED` без детализации причины.
- Анти-enumeration:
  - одинаковая семантика ошибки для всех негативных кейсов;
  - одинаковый HTTP-статус и близкое время ответа в пределах защитного окна.

### 6) Запрос сброса пароля
`POST /auth/password/reset/request`
- Вход: `identifier` (email или login), `homeserver`.
- Поведение:
  - если аккаунт найден, генерируется новый пароль и отправляется письмо с `login + password`;
  - если не найден, наружу возвращается тот же ответ.
  - если аккаунт найден, но email к аккаунту не привязан, наружу возвращается тот же ответ без отправки письма.
  - если `email_recovery_enabled=false`, наружу возвращается тот же ответ без отправки письма.
- Ограничения:
  - cooldown 2 минуты;
  - rate-limit по email/логину/IP.
- Выход (всегда одинаковый): `accepted=true`, `retry_after_seconds`.
- Поведение сессий:
  - активные сессии на других устройствах не инвалидируются автоматически при reset.

### 7) Совместимость логина
- Старые/официальные клиенты: обычный Matrix login.
- Новый клиент:
  - использует `POST /auth/login/password` для входа по `login/email`;
  - не вызывает публичный `resolve` и не получает логин в явном виде до факта успешной аутентификации.

## Согласованность SMTP <-> Matrix (обязательное поведение)
- Для `registration/start`:
  - если отправка письма не подтверждена SMTP-сервером, registration-session не создается;
  - до `registration/complete` аккаунт/пароль в Matrix не создаются и не меняются.
- Для `password/reset/request`:
  - если SMTP не подтвердил прием письма, пароль в Matrix не меняется;
  - смена пароля в Matrix выполняется только после успешного SMTP accept;
  - если после SMTP accept обновление пароля в Matrix не удалось, запускается компенсирующий процесс (повтор reset с новой парой `login + password` до успешной синхронизации), а инцидент уходит в алертинг.
- Принцип на отказ: не оставлять пользователя в состоянии «пароль в Matrix изменен, но письмо не принято SMTP».

## Lifecycle пароля и хранение секретов
- Plaintext-пароли не сохраняются в Redis/БД/логах.
- В registration-session хранится только `password_hash` (рекомендуемо `argon2id`) + metadata попыток/TTL.
- Сравнение пароля при `verify-password` выполняется в constant-time.
- Секреты и SMTP-креды хранятся только в `app.env`/секрет-хранилище сервера, не в git.
- После `complete`/`expire`/`lockout` временные секретные данные уничтожаются фоновым cleanup-job.

## Ошибки (минимум)
- `LOGIN_ALREADY_USED`
- `EMAIL_ALREADY_USED`
- `PHONE_ALREADY_USED`
- `REGISTRATION_SESSION_EXPIRED`
- `REGISTRATION_SESSION_INVALID`
- `RESET_RATE_LIMITED`
- `RESET_COOLDOWN_ACTIVE`
- `LOGIN_FAILED`
- `CUSTOM_AUTH_NOT_AVAILABLE_FOR_HOMESERVER`
- `VERIFY_ATTEMPTS_EXCEEDED`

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
  - ограничение попыток на `verify-password`;
  - аудит-лог всех операций `start/verify/complete/reset/login-by-identifier`;
  - уведомление пользователя о каждом reset-событии по email;
  - исключение утечки паролей/PII в логах.
- SMTP-операционка:
  - никакие SMTP-секреты не пишутся в логи;
  - ошибки отправки логируются без содержимого пароля/PII;
  - таймауты и ретраи обязательны (минимум 3 попытки с backoff).

## Сроки жизни токенов/сессий (минимальные требования)
- `registration_session_id` живет ограниченное время (рекомендуемо: `30 минут`).
- `verified_token` живет коротко (рекомендуемо: `10 минут`).
- Истекшие сессии/токены очищаются фоновым job.
- TTL резерваций (`login/email/phone`) согласованно меньше или равен `registration_session_id`.

## Интеграция с Matrix
- Все учетные изменения синхронизируются с Matrix как с единственным источником истины.
- Если Matrix-слой не покрывает отдельные проверки напрямую (например, уникальность email/phone в нужной модели), backend использует синхронный индекс с Matrix как master-source.
- `auth-gateway` не вводит вторую master-БД пользователей: допускаются только служебные временные данные (Redis + audit events).

## Эксплуатационная схема релиза
- Выкладка как версионируемый бинарник (`releases/<version>` + симлинк `current`).
- Переключение версии через `systemd restart` после smoke-проверки.
- Откат: возврат симлинка на предыдущий релиз и restart сервиса.
- Отдельный аварийный toggle `custom_auth_v1_enabled=false` для мгновенного отключения новой логики без остановки Synapse.
- Детальный runbook фиксируется в [05-deployment-and-rollback.md](./05-deployment-and-rollback.md).
- Релизный процесс на уровне git: сначала обновляется backend-репозиторий, затем в родителе обновляется указатель submodule на нужный commit.

## Наблюдаемость
- Метрики:
  - `registration_start_sent`
  - `registration_verify_ok/fail`
  - `registration_complete_ok/fail`
  - `registration_resume_attempt`
  - `password_reset_requested`
  - `password_reset_cooldown_blocked`
  - `password_reset_rate_limited`
  - `login_identifier_attempt`
  - `login_identifier_success`
  - `login_identifier_failed_generic`
  - `custom_auth_flag_on/off`
- Сквозной `request_id` на все auth-операции.
