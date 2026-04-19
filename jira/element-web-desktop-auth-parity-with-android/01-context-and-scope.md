# 01. Context & Scope

## Контекст
- Android уже использует `custom_auth_v1` + `auth-gateway` для managed homeserver.
- Desktop-приложение использует webapp (`vector://vector/webapp`), поэтому реализация должна быть в `projects/element-web/apps/web`.
- Текущий web auth-flow работает через стандартные Matrix endpoint (`/login`, `/register`, password reset через matrix-js-sdk).

## Цель
Сделать для web/desktop такую же auth-модель, как в Android:
- managed homeserver -> custom auth через gateway;
- non-managed homeserver -> старый Matrix flow без изменений.

## Обязательные требования
1. Логика входа/регистрации должна соответствовать Android-реализации и спецификации `jira/element-x-android-auth-redesign`.
2. Стили и визуальная структура экранов web/exe не меняются.
3. Дефолтный сервер в web-конфиге: `matrix.ibessonniy.ru`.
4. Для managed homeserver:
- login через `POST /auth/login/password` (identifier = login или email);
- forgot password через `POST /auth/password/reset/request` с одинаковым публичным результатом;
- регистрация в несколько шагов: `start -> verify-password -> profile -> complete`;
- поддержка resume незавершенной регистрации.
5. Для non-managed homeserver:
- стандартный Matrix auth-flow сохраняется полностью.

## Non-goals
- Редизайн/рестайлинг auth-экранов.
- Изменения backend-контрактов `auth-gateway`.
- Переписывание существующей архитектуры приложения вне auth-домена.

## Инварианты совместимости
- Не ломаем SSO/OIDC и текущие login-flows для серверов вне managed allowlist.
- Не ломаем существующие пользовательские сценарии в web/desktop вне auth.
- Не ослабляем анти-enumeration требования и ограничения rate-limit/cooldown.
