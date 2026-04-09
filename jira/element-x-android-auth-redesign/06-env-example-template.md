# 06. Шаблон `.env.example` для `matrix-auth-gateway`

## Назначение
Этот файл — эталонный шаблон переменных окружения для backend `projects/matrix-auth-gateway`.
Используется как единая заготовка для:
- MVP/пилотных тестов;
- прод-контура (после согласования SMTP-провайдера и SLA).

Важно:
- В репозиторий коммитится только `.env.example`.
- Реальный `.env` с секретами в git не попадает.

## Рекомендуемый шаблон
```dotenv
# =========================
# App / Runtime
# =========================

# Окружение: local | dev | stage | prod
APP_ENV=dev

# Адрес HTTP-сервера auth-gateway
# Рекомендуемо: только localhost за nginx.
HTTP_ADDR=127.0.0.1:8091

# Включение нового auth-сценария.
# MVP: true (для тестов)
# PROD: true только после go-live решения
CUSTOM_AUTH_V1_ENABLED=true

# Список управляемых homeserver через запятую.
# Для вашего кейса минимум: matrix.ibessonniy.ru
MANAGED_HOMESERVERS=matrix.ibessonniy.ru


# =========================
# Matrix Integration
# =========================

# Базовый URL Synapse (локальный)
SYNAPSE_BASE_URL=http://127.0.0.1:8008

# Admin token Synapse (секрет, не хранить в git)
SYNAPSE_ADMIN_TOKEN=__CHANGE_ME__


# =========================
# Redis (sessions, cooldown, rate-limit)
# =========================

REDIS_ADDR=127.0.0.1:6379
REDIS_PASSWORD=
REDIS_DB=0


# =========================
# Registration / Reset Security
# =========================

# Жизнь registration_session_id в секундах.
# Базово: 30 мин.
REGISTRATION_SESSION_TTL_SECONDS=1800

# Жизнь verified_token в секундах.
# Базово: 10 мин.
VERIFIED_TOKEN_TTL_SECONDS=600

# Лимит попыток ввода пароля из письма.
# После превышения — lockout сессии.
VERIFY_MAX_ATTEMPTS=5

# Cooldown на reset (2 минуты по ТЗ)
RESET_COOLDOWN_SECONDS=120

# Ограничения частоты.
RATE_LIMIT_RESET_PER_IP_PER_HOUR=20
RATE_LIMIT_RESET_PER_IDENTIFIER_PER_HOUR=5
RATE_LIMIT_REGISTER_START_PER_IP_PER_HOUR=20
RATE_LIMIT_REGISTER_START_PER_LOGIN_PER_HOUR=5
RATE_LIMIT_REGISTER_START_PER_EMAIL_PER_HOUR=5


# =========================
# Password Policy
# =========================

# Минимальная длина пароля по ТЗ
PASSWORD_MIN_LENGTH=8

# Требования к составу (латиница в разных регистрах + цифры)
PASSWORD_REQUIRE_UPPER=true
PASSWORD_REQUIRE_LOWER=true
PASSWORD_REQUIRE_DIGIT=true

# Алгоритм хэширования временных паролей/секретов (plaintext не хранить)
PASSWORD_HASH_ALGO=argon2id


# =========================
# Phone Policy (RU only)
# =========================

# Разрешен только RU формат +7
PHONE_REGION=RU
PHONE_ALLOWED_COUNTRY_CODE=7

# UI-маска задается на клиенте, но backend валидирует нормализованный формат:
# canonical: +7XXXXXXXXXX
# unique_key: XXXXXXXXXX (10 цифр после кода страны)
PHONE_REQUIRE_E164_RU=true


# =========================
# SMTP (Provider TBD)
# =========================

# Режим отправки:
# - MVP: можно временный SMTP с неполной доставляемостью
# - PROD: внешний transactional SMTP-провайдер обязателен
SMTP_ENABLED=true

SMTP_HOST=__CHANGE_ME__
SMTP_PORT=587
SMTP_SECURITY=starttls
SMTP_USER=__CHANGE_ME__
SMTP_PASS=__CHANGE_ME__

# Адрес отправителя
SMTP_FROM=no-reply@auth.matrix.ibessonniy.ru

# Таймауты и ретраи
SMTP_CONNECT_TIMEOUT_SECONDS=10
SMTP_SEND_TIMEOUT_SECONDS=20
SMTP_RETRY_COUNT=3
SMTP_RETRY_BACKOFF_SECONDS=10,60,300

# Базовые защитные лимиты доставки
SMTP_MAX_ATTEMPTS_PER_ADDRESS_PER_HOUR=5

# Пороговые значения для алертов (можно ужесточить в PROD)
SMTP_ALERT_FAILURE_RATE_PERCENT=5
SMTP_ALERT_QUEUE_AGE_SECONDS=300


# =========================
# PII / Legal Links
# =========================

# Ссылки на юридические страницы.
# Для MVP могут быть временные, но к PROD обязаны быть финальными.
LEGAL_PRIVACY_POLICY_URL=https://example.com/privacy
LEGAL_TERMS_URL=https://example.com/terms


# =========================
# Logging / Audit
# =========================

# Уровень логирования: debug | info | warn | error
LOG_LEVEL=info

# Не логировать чувствительные данные
LOG_REDACT_PII=true
LOG_REDACT_SECRETS=true

# Формат логов: json | text
LOG_FORMAT=json

# Защитная задержка для негативных login-ответов (анти-enumeration/тайминг-атаки)
LOGIN_FAILED_MIN_DELAY_MS=700

# Технический аудит событий auth.
# Текущий этап: log shipper + SIEM (без выделенного Postgres).
AUDIT_ENABLED=true
AUDIT_SINK=siem
AUDIT_INCLUDE_IP_HASH=true
AUDIT_INCLUDE_REQUEST_ID=true


# =========================
# Health / Metrics
# =========================

HEALTH_ENABLED=true
METRICS_ENABLED=true
METRICS_PATH=/metrics
```

## Комментарии по эксплуатации
- Для MVP допускаются временные SMTP-значения и мягкие алерты.
- Для PROD обязательно:
  - финальный SMTP-провайдер;
  - рабочие DNS-записи почты (`SPF`, `DKIM`, `DMARC`);
  - актуальные `LEGAL_*` ссылки;
  - подтвержденные пороги алертов по SMTP и auth-событиям.
