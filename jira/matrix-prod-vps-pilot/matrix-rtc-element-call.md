# Matrix RTC / Element Call

## Зачем нужен этот этап

Базовый стек:

- `Synapse`
- `PostgreSQL`
- `nginx`
- `coturn`

уже работает. Этого достаточно для чатов, federation и legacy-VoIP сценариев.

Но современные клиенты `Element X` используют новый стек звонков `Matrix RTC / Element Call`. Для него одного `TURN` недостаточно. Нужен ещё отдельный `RTC focus / transport`, обычно на базе `LiveKit`.

## Что подтверждено официальной документацией

Из актуальной документации Element следует:

- клиент ожидает найти `rtc_foci` в `https://<server_name>/.well-known/matrix/client`;
- `livekit_service_url` должен указывать на отдельный Matrix RTC / LiveKit endpoint;
- для `Element Call` используются отдельные домены и дополнительные открытые порты;
- для self-hosted схемы нужен отдельный SFU (Selective Forwarding Unit).

Официальные источники:

- `Setting up Element Call`: https://docs.element.io/latest/element-server-suite-classic/integrations/setting-up-element-call/
- `Configuring Matrix RTC`: https://docs.element.io/latest/element-server-suite-pro/configuring-components/configuring-matrix-rtc/
- `LiveKit deploy to VM`: https://docs.livekit.io/home/self-hosting/vm

## Итог для текущего пилота

Этап успешно реализован на текущем VPS `5.8.76.233`.

Подтверждено:

- `Element X` видит `rtc_foci`;
- `lk-jwt-service` получает запросы от клиента;
- `LiveKit` поднимается и используется как SFU;
- голосовые звонки работают;
- видеозвонки работают.

## Фактическая доменная схема

- `matrix.ibessonniy.ru` — Synapse
- `turn.ibessonniy.ru` — coturn
- `admin.matrix.ibessonniy.ru` — synapse-admin
- `rtc.matrix.ibessonniy.ru` — LiveKit SFU / Matrix RTC ingress и JWT service

На этом пилоте отдельный `Element Call` web client не развёртывался, потому что цель была не web-call UI, а современный звонковый transport для `Element X`.

## Фактические порты

- `443/tcp` — web / HTTPS
- `7881/tcp` — LiveKit WebRTC over TCP
- `50000-50100/udp` — LiveKit media UDP range на пилоте

Дополнительно уже используются:

- `3478/tcp+udp`
- `5349/tcp+udp`
- relay range `49160-49200/udp` для `coturn`

## Реально применённая схема

### `rtc.matrix.ibessonniy.ru`

`nginx` публикует:

- `/livekit/jwt/` -> `127.0.0.1:8080` (`lk-jwt-service`)
- `/livekit/sfu/` -> `127.0.0.1:7880/` (`LiveKit`)

### `matrix.ibessonniy.ru`

Через `/.well-known/matrix/client` опубликовано:

```json
{
  "m.homeserver": {
    "base_url": "https://matrix.ibessonniy.ru"
  },
  "org.matrix.msc4143.rtc_foci": [
    {
      "type": "livekit",
      "livekit_service_url": "https://rtc.matrix.ibessonniy.ru/livekit/jwt"
    }
  ]
}
```

## Почему это был отдельный этап

Потому что здесь появляется ещё один слой:

- отдельный web client для звонков;
- отдельный SFU;
- отдельная публикация `rtc_foci`;
- дополнительные публичные порты;
- дополнительная диагностика real-time медиа.

Простыми словами:

- это уже не просто “сервер чата”, а маленькая отдельная система для современных звонков.

## Практическая оценка для текущего VPS `2 vCPU / 4 GiB`

На текущем сервере это реально удалось поднять:

- для пилота;
- для технической обкатки;
- для 1:1 голосовых и видеозвонков;
- для проверки современной схемы `Element X`.

Но это всё ещё не уровень “уверенный корпоративный прод”.

## Что было важно технически

### 1. Подготовить DNS

Создать `A`-записи:

- `rtc.matrix.ibessonniy.ru -> 5.8.76.233`

### 2. Выбрать способ запуска LiveKit

Для текущего VPS был выбран путь:

- `livekit-server` как отдельный systemd-сервис;
- `lk-jwt-service` как отдельный systemd-сервис;
- существующий `nginx` как точка TLS-терминации и reverse proxy.

### 3. Открыть дополнительные порты

Были разрешены:

- `7881/tcp`
- `50000-50100/udp`

### 4. Поднять LiveKit

Практически сработала конфигурация:

- `127.0.0.1:7880` — внутренний HTTP / WS ingress `LiveKit`
- `*:7881` — WebRTC over TCP
- `50000-50100/udp` — media range
- `127.0.0.1:6379` — `redis-server`

### 5. Настроить `/.well-known/matrix/client`

На `matrix.ibessonniy.ru` опубликован JSON, содержащий:

```json
{
  "m.homeserver": {
    "base_url": "https://matrix.ibessonniy.ru"
  },
  "org.matrix.msc4143.rtc_foci": [
    {
      "type": "livekit",
      "livekit_service_url": "https://rtc.matrix.ibessonniy.ru/livekit/jwt"
    }
  ]
}
```

### 6. Важная найденная тонкость

Критичная деталь была в `nginx`-маршрутизации `LiveKit`:

- `lk-jwt-service` создаёт комнаты через путь вида `/twirp/livekit.RoomService/...`
- если проксировать `/livekit/sfu` без корректного переписывания пути, `LiveKit` отдаёт `404`
- рабочий вариант:
  - `location = /livekit/sfu { return 301 /livekit/sfu/; }`
  - `location /livekit/sfu/ { proxy_pass http://127.0.0.1:7880/; ... }`

Простыми словами:

- важно было не просто “доставить запрос в LiveKit”, а ещё и убрать лишний префикс из URL.

## Признаки, что всё заработало

- `Element X` перестал упираться в `MISSING_MATRIX_RTC_TRANSPORT`
- в `nginx access.log` появились запросы:
  - `GET /.well-known/matrix/client`
  - `POST /livekit/jwt/sfu/get`
- в `lk-jwt-service` появились запросы от клиента и успешная обработка
- фактический тест голосового и видеозвонка прошёл успешно

## Риски

- дополнительная реальная нагрузка на CPU/RAM;
- конфликт по `nginx`/сертификатам при неаккуратной интеграции;
- ошибки в `/.well-known`, из-за которых клиент не увидит RTC focus;
- звонки могут заработать не с первого раза из-за особенностей NAT, SFU и сертификатов.

## Вывод

На текущем VPS `MatrixRTC` уже реально работает. Это подтверждено не только конфигами, но и фактическим тестом звонков и видео в `Element X`.
