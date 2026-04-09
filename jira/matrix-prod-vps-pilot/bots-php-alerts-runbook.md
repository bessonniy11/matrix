# Runbook: Matrix-боты для алертов и заявок (PHP)

## Цель

Сделать технического бота, который будет отправлять уведомления в Matrix-комнату:

- алерты по заказам,
- ошибки интеграций,
- уведомления по cron/очередям,
- любые сервисные сообщения.

Сценарий рассчитан на ваш self-hosted сервер (`matrix.ibessonniy.ru`) и текущий стек с `synapse-admin`.

---

## Что важно понимать заранее

1. Токен не задается в форме создания пользователя в `synapse-admin`.
2. Токен выдается при логине пользователя через Matrix Client API.
3. Для простого PHP-бота лучше использовать отдельную незашифрованную комнату алертов.
4. Если комната E2EE, нужен бот с поддержкой шифрования (для базового `curl/PHP` без crypto это плохой вариант).

---

## Архитектура (простая и рабочая)

`Сервис (PHP)` -> `Matrix Client API` -> `Комната #alerts` -> `Пользователи`

Бот = обычный Matrix-пользователь (`@alerts:matrix.ibessonniy.ru`) с отдельным токеном.

---

## Шаг 1. Создать бота в админке

В `synapse-admin`:

1. `Пользователи` -> `Создать`.
2. `ID`: `alerts`
3. `Тип пользователя`: `bot`
4. Пароль: сгенерировать надежный.
5. Сохранить.

Результат: появится пользователь `@alerts:matrix.ibessonniy.ru`.

---

## Шаг 2. Создать комнату для алертов

В клиенте (`Element`/ваш Android-клиент):

1. Создать комнату, например `Hati Alerts`.
2. Лучше сделать комнату отдельной и не публичной.
3. Пригласить в комнату:
   - людей, кто должен получать алерты,
   - бота `@alerts:matrix.ibessonniy.ru`.

Рекомендуется:

- оставить комнату незашифрованной для простого интеграционного бота;
- запретить обычным участникам менять настройки комнаты.

---

## Шаг 3. Получить токен бота

На любой машине с `curl` выполнить логин ботом:

```bash
HS="https://matrix.ibessonniy.ru"
USER="@alerts:matrix.ibessonniy.ru"
PASS="СЮДА_ПАРОЛЬ_БОТА"

curl -sS -X POST "$HS/_matrix/client/v3/login" \
  -H "Content-Type: application/json" \
  -d "{
    \"type\":\"m.login.password\",
    \"identifier\":{\"type\":\"m.id.user\",\"user\":\"$USER\"},
    \"password\":\"$PASS\",
    \"initial_device_display_name\":\"alerts-bot\"
  }"
```

В ответе будет:

- `access_token`
- `device_id`
- `user_id`

Сохранить `access_token` как секрет.

---

## Шаг 4. Бот должен войти в комнату

Если боту отправили инвайт, но он еще не в комнате:

```bash
TOKEN="СЮДА_ACCESS_TOKEN"
ROOM_ID_ENC="%21maTFEBeZoQUNgUaykX%3Amatrix.ibessonniy.ru"

curl -sS -X POST "$HS/_matrix/client/v3/rooms/$ROOM_ID_ENC/join" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

Проверка:

```bash
curl -sS "$HS/_matrix/client/v3/joined_rooms" \
  -H "Authorization: Bearer $TOKEN"
```

---

## Шаг 5. Тест отправки сообщения (ручной)

Важно: для отправки использовать `PUT`, не `POST`.

```bash
curl -sS -X PUT "$HS/_matrix/client/v3/rooms/$ROOM_ID_ENC/send/m.room.message/$(date +%s)" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"msgtype":"m.text","body":"[alerts] test"}'
```

Успех: ответ с `event_id`.

---

## Шаг 6. PHP-реализация (готовый минимальный класс)

Создайте файл `MatrixNotifier.php` в вашем сервисе:

```php
<?php

declare(strict_types=1);

final class MatrixNotifier
{
    public function __construct(
        private string $homeserverBaseUrl,
        private string $accessToken,
        private string $roomId
    ) {}

    public function sendText(string $text): array
    {
        $txnId = (string) time() . '-' . bin2hex(random_bytes(4));
        $roomIdEnc = rawurlencode($this->roomId); // !room:id -> %21room%3Aid
        $url = rtrim($this->homeserverBaseUrl, '/') .
            "/_matrix/client/v3/rooms/{$roomIdEnc}/send/m.room.message/{$txnId}";

        $payload = [
            'msgtype' => 'm.text',
            'body' => $text,
        ];

        return $this->request('PUT', $url, $payload);
    }

    public function joinRoomIfInvited(): array
    {
        $roomIdEnc = rawurlencode($this->roomId);
        $url = rtrim($this->homeserverBaseUrl, '/') .
            "/_matrix/client/v3/rooms/{$roomIdEnc}/join";

        return $this->request('POST', $url, new stdClass());
    }

    private function request(string $method, string $url, object|array $payload): array
    {
        $ch = curl_init($url);
        curl_setopt_array($ch, [
            CURLOPT_CUSTOMREQUEST => $method,
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_HTTPHEADER => [
                'Authorization: Bearer ' . $this->accessToken,
                'Content-Type: application/json',
            ],
            CURLOPT_POSTFIELDS => json_encode($payload, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES),
            CURLOPT_TIMEOUT => 10,
        ]);

        $response = curl_exec($ch);
        $httpCode = (int) curl_getinfo($ch, CURLINFO_HTTP_CODE);

        if ($response === false) {
            $error = curl_error($ch);
            curl_close($ch);
            throw new RuntimeException('Matrix request failed: ' . $error);
        }

        curl_close($ch);
        $data = json_decode($response, true);

        if (!is_array($data)) {
            throw new RuntimeException('Matrix response is not JSON: ' . $response);
        }

        if ($httpCode >= 400) {
            $err = $data['error'] ?? 'unknown';
            $code = $data['errcode'] ?? 'unknown';
            throw new RuntimeException("Matrix API error {$httpCode} ({$code}): {$err}");
        }

        return $data;
    }
}
```

Пример использования:

```php
<?php

require_once __DIR__ . '/MatrixNotifier.php';

$notifier = new MatrixNotifier(
    homeserverBaseUrl: getenv('MATRIX_HS') ?: 'https://matrix.ibessonniy.ru',
    accessToken: getenv('MATRIX_TOKEN') ?: '',
    roomId: getenv('MATRIX_ROOM_ID') ?: '!maTFEBeZoQUNgUaykX:matrix.ibessonniy.ru'
);

try {
    // На старте можно один раз дернуть joinRoomIfInvited()
    // $notifier->joinRoomIfInvited();
    $notifier->sendText('[orders] Не создан заказ #12453');
    echo "Message sent\n";
} catch (Throwable $e) {
    error_log('Matrix notify failed: ' . $e->getMessage());
}
```

---

## Шаг 7. Переменные окружения

Для сервиса (например `.env`):

```dotenv
MATRIX_HS=https://matrix.ibessonniy.ru
MATRIX_TOKEN=xxxx
MATRIX_ROOM_ID=!maTFEBeZoQUNgUaykX:matrix.ibessonniy.ru
```

Не хранить токен в git.

---

## Шаг 8. Интеграция с вашими сервисами (заявки/алерты)

Встраивать отправку в места, где сейчас идет Telegram-уведомление:

- ошибка создания заказа,
- timeout внешнего API,
- падение cron-задачи,
- превышение SLA по очереди.

Практика:

1. Сначала оставить Telegram как fallback.
2. Параллельно отправлять в Matrix.
3. После стабилизации сделать Matrix основным каналом.

---

## Шаг 9. Эксплуатация и безопасность

1. Отдельный бот-аккаунт только для алертов.
2. Минимальные права в комнате.
3. Регулярная ротация токена (создать новый сеанс, старый удалить).
4. Логи ошибок отправки в отдельный файл/метрику.
5. Ретраи с backoff (например 3 попытки: 1s, 3s, 10s).

---

## Типовые ошибки и что делать

### `M_UNRECOGNIZED`

Часто:

- неправильный URL,
- не тот HTTP-метод.

Для отправки события нужен `PUT`.

### `M_FORBIDDEN: not in room`

Бот не в комнате. Сделать `join` ботом через API.

### `bash: !room... event not found`

Для `ROOM_ID` в bash использовать одинарные кавычки или URL-encoding.

### Сообщения не видны в E2EE-комнате

Бот без crypto в зашифрованной комнате. Использовать незашифрованную комнату или E2EE-бота.

---

## Быстрый чеклист

1. Пользователь `@alerts` создан.
2. Токен получен через `/login`.
3. Бот приглашен в комнату и выполнил `join`.
4. Ручной `curl`-тест успешен (`event_id`).
5. PHP-скрипт отправляет сообщение.
6. Токен хранится в env, не в репозитории.

