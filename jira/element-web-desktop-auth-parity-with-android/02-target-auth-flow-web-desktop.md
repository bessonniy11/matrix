# 02. Target Auth Flow (Web/Desktop)

## Управляемый homeserver
Минимум: `matrix.ibessonniy.ru`.

При выборе/подтверждении managed homeserver в web:
- вход и восстановление идут через `auth-gateway`;
- регистрация доступна в custom flow;
- юридические ссылки берутся из runtime-конфига gateway (или fallback-конфига).

## Неуправляемый homeserver
- custom flow отключен;
- доступен текущий Matrix login/register/reset (как сейчас).

## Сценарии

### A. Login
1. Пользователь вводит `логин или email` + пароль.
2. Для managed HS клиент вызывает `POST /auth/login/password`.
3. На успехе импортирует выданную Matrix-сессию в web lifecycle.
4. При сбое/недоступности gateway для managed HS legacy fallback не выполняется:
- показывается контролируемая ошибка;
- пользователю предлагается повторить попытку позже.

### B. Forgot Password
1. На экране входа пользователь выбирает "Забыл пароль".
2. Для managed HS вызывается `POST /auth/password/reset/request`.
3. UX-результат всегда одинаковый (без утечки существования аккаунта).
4. Применяется cooldown (минимум 2 минуты) и rate-limit semantics, отдаваемая backend.

### C. Registration
1. `RegistrationStart`: логин (regex `^[a-z]+$`) + email.
2. `RegistrationVerify`: ввод пароля из письма.
3. `RegistrationProfile`: display name, phone (обяз.), avatar (опц.), email readonly.
4. `RegistrationComplete`: импорт Matrix-сессии и вход в приложение.

### D. Resume незавершенной регистрации
- Черновик хранится локально в web storage.
- При новом запуске/возврате пользователь получает выбор:
  - продолжить регистрацию;
  - начать заново (очистить draft).
- При истекшей registration-session клиент отправляет на начало флоу.

## Визуальная политика
- Используются текущие web-компоненты/лейауты.
- Существующие CSS-классы и тема не изменяются.
- Разрешены только точечные текстовые/поведенческие изменения, без визуального редизайна.
