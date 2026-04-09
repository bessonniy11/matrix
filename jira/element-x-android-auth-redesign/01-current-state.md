# 01. Текущее состояние (as-is)

## Где находится login-flow
- Корневой flow: `features/login/impl/src/main/kotlin/io/element/android/features/login/impl/LoginFlowNode.kt`.
- Onboarding экран: `.../screens/onboarding/OnBoardingPresenter.kt`, `OnBoardingView.kt`.
- Подтверждение/выбор сервера: `.../screens/confirmaccountprovider/*`, `.../screens/changeaccountprovider/*`, `.../screens/searchaccountprovider/*`.
- Парольный вход: `.../screens/loginpassword/*`.
- Регистрация: `.../screens/createaccount/*`.

## Как работает сейчас
1. Пользователь попадает в onboarding.
2. Дальше flow выбирает режим входа через `LoginHelper`:
- OIDC (если homeserver поддерживает OIDC).
- Password login (если homeserver поддерживает парольный вход).
- Web account creation (через external registration helper URL).
- QR login (отдельная ветка).
3. Сервер задается через account provider экраны (или форсирован enterprise-настройками).

## Ограничения текущей реализации
- Дефолтный сервер в non-enterprise fallback: `https://matrix.org`.
  - Источник: `appconfig/.../AuthenticationConfig.kt` + `AccountProviderDataSource.kt`.
- Регистрация через web helper фактически ограничена `matrix.org`.
  - Источник: `WebClientUrlForAuthenticationRetriever.kt` (`AccountCreationNotSupported` для других HS).
- Нативного пошагового registration flow с email/кодом/расширенным профилем нет.
- Поля phone/email/avatar как обязательный этап регистрации в текущем flow отсутствуют.
- Авторизация по email с auto-resolve до логина в явном виде отсутствует.

## Технический вывод
Текущий код авторизации не соответствует требуемому сценарию. Нужна новая ветка flow с отдельными экранами и backend-контрактом, а не только правка строк/кнопок.
