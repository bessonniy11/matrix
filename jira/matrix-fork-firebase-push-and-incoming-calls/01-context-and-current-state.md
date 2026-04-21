# 01. Контекст и текущее состояние

## Контекст
Нужно выпустить форк `Element X Android` в Google Play с новым брендом и новым `applicationId`, при этом сохранить рабочие:
- push-уведомления;
- входящие звонки.

В контуре уже есть:
- homeserver `matrix.ibessonniy.ru`;
- `coturn` (`turn.ibessonniy.ru`);
- MatrixRTC/LiveKit (`rtc.matrix.ibessonniy.ru`);
- backend-надстройка `projects/matrix-auth-gateway`.

## Подтвержденные факты по текущему серверу
- Современные звонки через MatrixRTC/LiveKit уже подняты и протестированы.
- TURN и MatrixRTC зафиксированы в документации пилота.

Основание: `jira/matrix-prod-vps-pilot/final-status.md`, `jira/matrix-prod-vps-pilot/matrix-rtc-element-call.md`.

## Подтвержденные факты по текущему Android push
- В `element-x-android` зашиты текущие `APPLICATION_ID` и `GOOGLE_APP_ID_*`.
- В Firebase push provider по умолчанию используется gateway `https://matrix.org/_matrix/push/v1/notify`.
- В ресурсах модуля Firebase зашиты `gcm_defaultSenderId`, `project_id`, `google_api_key`.
- `PUSHER_APP_ID` в appconfig отдельный и не равен `applicationId`.

Основание:
- `projects/element-x-android/plugins/src/main/kotlin/config/BuildTimeConfig.kt`
- `projects/element-x-android/libraries/pushproviders/firebase/src/main/kotlin/.../FirebaseConfig.kt`
- `projects/element-x-android/libraries/pushproviders/firebase/src/main/res/values/firebase.xml`
- `projects/element-x-android/appconfig/src/main/kotlin/.../PushConfig.kt`

## Подтвержденные факты по matrix-auth-gateway
- Gateway уже умеет читать env и отдавать публичный runtime config через `GET /auth/public/config`.
- Сейчас этот endpoint отдает только homeserver и policy-ссылки, не push/RTC конфиг.

Основание:
- `projects/matrix-auth-gateway/internal/config/config.go`
- `projects/matrix-auth-gateway/internal/transport/http/handlers/system_handler.go`
- `projects/matrix-auth-gateway/internal/transport/http/router.go`
- `projects/matrix-auth-gateway/.env.example`, `projects/matrix-auth-gateway/README.md`

## Критичный вывод
Идея "просто вынести Firebase параметры в env backend" частично верная, но неполная:
- для Android FCM-токена клиенту все равно нужен корректный Firebase client config;
- для доставки push от homeserver к FCM нужен отдельный push gateway (обычно Sygnal) с серверными credentials.
