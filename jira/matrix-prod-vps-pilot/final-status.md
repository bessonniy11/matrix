# Финальный статус

## Что в итоге поднято

На VPS `5.8.76.233` успешно работает полный пилотный Matrix-контур:

- `Synapse`
- `PostgreSQL`
- `nginx`
- `HTTPS`
- federation
- `coturn`
- `synapse-admin`
- `redis-server`
- `livekit-server`
- `lk-jwt-service`

Подтверждены:

- вход пользователей;
- обмен сообщениями;
- federation;
- административный web-интерфейс;
- голосовые звонки;
- видеозвонки в `Element X`.

## Домены

- `matrix.ibessonniy.ru` — основной Matrix homeserver
- `turn.ibessonniy.ru` — `coturn`
- `admin.matrix.ibessonniy.ru` — `synapse-admin`
- `rtc.matrix.ibessonniy.ru` — MatrixRTC / LiveKit backend

## Что за что отвечает

### `matrix.ibessonniy.ru`

Технически:

- клиентский API `/_matrix/...`
- federation на `8448`
- `.well-known/matrix/client`
- `.well-known/matrix/server`

Простыми словами:

- это главный адрес твоего Matrix-сервера;
- к нему подключаются клиенты;
- через него твой сервер общается с другими Matrix-серверами.

### `turn.ibessonniy.ru`

Технически:

- `coturn`
- TLS для TURN
- `3478`, `5349`

Простыми словами:

- это сервер, который помогает звонкам проходить через NAT, мобильные сети и сложные интернет-сценарии.

### `admin.matrix.ibessonniy.ru`

Технически:

- отдельный `synapse-admin`
- reverse proxy в `Synapse Admin API`

Простыми словами:

- это административная панель, где видно пользователей, комнаты, федерацию и другие служебные вещи.

### `rtc.matrix.ibessonniy.ru`

Технически:

- `livekit-server`
- `lk-jwt-service`
- endpoints `/livekit/jwt/` и `/livekit/sfu/`

Простыми словами:

- это отдельный backend для современных звонков и видео в `Element X`.

## Сервисы

- `matrix-synapse.service`
- `postgresql@14-main.service`
- `nginx.service`
- `coturn.service`
- `redis-server.service`
- `livekit.service`
- `lk-jwt-service.service`

## Порты

### Публичные

- `22/tcp` — SSH
- `80/tcp` — HTTP / ACME
- `443/tcp` — HTTPS
- `8448/tcp` — Matrix federation
- `3478/tcp+udp` — TURN / STUN
- `5349/tcp+udp` — TURN/TLS
- `49160-49200/udp` — relay range `coturn`
- `7881/tcp` — LiveKit WebRTC over TCP
- `50000-50100/udp` — LiveKit media UDP

### Локальные

- `127.0.0.1:5432` — PostgreSQL
- `127.0.0.1:8008` — Synapse
- `127.0.0.1:8080` — `lk-jwt-service`
- `127.0.0.1:7880` — `LiveKit` HTTP API / WS ingress

## Пользователи

- `@bessonniy:matrix.ibessonniy.ru` — основной admin
- `@ulyana:matrix.ibessonniy.ru` — обычный пользователь для тестов

## Backup

Сделано:

- скрипт `/usr/local/bin/backup-matrix.sh`
- ежедневный запуск через `cron`
- лог backup'ов в `/var/log/backup-matrix.log`

Что сохраняется:

- dump базы `synapse`
- конфиги `Synapse`
- конфиги `nginx`
- конфиг `coturn`
- сертификаты для `coturn`
- данные `/var/lib/matrix-synapse`

## Важные конфигурационные точки

### `.well-known`

На `matrix.ibessonniy.ru` настроены:

- `/.well-known/matrix/client`
- `/.well-known/matrix/server`

В `client` опубликован `org.matrix.msc4143.rtc_foci` с адресом:

- `https://rtc.matrix.ibessonniy.ru/livekit/jwt`

### MatrixRTC

Практически рабочая связка получилась такой:

- клиент получает `rtc_foci` из `/.well-known`
- Element X запрашивает OpenID token у `Synapse`
- клиент идёт в `POST /livekit/jwt/sfu/get`
- `lk-jwt-service` создаёт комнату и выдаёт JWT
- медиа идёт через `LiveKit`

## Что не сделано

- не развёрнут `Element Web`
- `admin.matrix.ibessonniy.ru` пока не закрыт дополнительной защитой вроде `basic auth` или IP allowlist
- нет отдельной полной инструкции disaster recovery именно для MatrixRTC-части

## Что стоит сделать потом

- вынести финальную корпоративную установку на более мощный сервер
- добавить дополнительную защиту для `admin.matrix.ibessonniy.ru`
- при росте нагрузки расширить backup и мониторинг
- подготовить отдельный restore-runbook

## Короткий вывод

Текущий пилотный сервер уже можно считать полноценным рабочим self-hosted Matrix-стендом:

- чат работает;
- federation работает;
- admin UI работает;
- современные звонки и видео в `Element X` работают.
