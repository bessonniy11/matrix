# 02. Решение: Firebase-параметры в env backend

## Вопрос
Можно ли вывести параметры Firebase project в env backend (`matrix-auth-gateway` и/или соседние сервисы)?

## Короткий ответ
Да, но только для части параметров.  
Если вынести в backend env вообще все и надеяться, что этого достаточно для клиента, push не станет надежным.

## Декомпозиция параметров

### 1) Серверные секреты (должны быть только в backend env/secret store)
- FCM server credentials для push gateway (Sygnal/аналог).
- Любые private key / service account данные.

Статус: обязательно хранить на сервере, не в Android-клиенте.

### 2) Клиентские параметры Firebase (нужны Android SDK)
- `google_app_id`
- `gcm_defaultSenderId`
- `project_id`
- `google_api_key`
- package-specific привязка к `applicationId`

Статус: должны корректно присутствовать в Android-конфиге сборки форка.  
Backend env не заменяет этот слой.

### 3) Операционный runtime config (можно отдавать из backend)
- не секретные параметры для UX/диагностики;
- feature flags;
- URL/метаданные контуров.

Статус: допустимо через `GET /auth/public/config` (или `v2` endpoint), но без секретов.

## Решение для проекта
Принять hybrid-модель:
1. Серверные push credentials держать в env/secret store серверных сервисов (Sygnal/infra).
2. Android Firebase client config держать в Android-проекте форка.
3. `matrix-auth-gateway` расширять только для non-secret runtime-метаданных (если это реально нужно клиентам/поддержке).

## Что не делать
- Не отдавать через публичный endpoint backend:
  - приватные ключи;
  - access tokens;
  - сырые FCM credentials;
  - любые секреты инфраструктуры.
