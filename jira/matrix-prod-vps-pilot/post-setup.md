# Пост-настройки текущего VPS

## Цель

После базового запуска сервер уже умеет:

- принимать вход пользователей;
- работать по `HTTPS`;
- федератиться по `8448`;
- хранить данные в `PostgreSQL`;
- отдавать `TURN` через `coturn`.

На текущем пилоте этот этап уже фактически выполнен:

- warning `trusted_key_servers` убран;
- на корне `matrix.ibessonniy.ru` стоит аккуратная заглушка;
- backup'ы автоматизированы;
- federation tester успешно проходит;
- отдельный `synapse-admin` развёрнут на `admin.matrix.ibessonniy.ru`.

Ниже перечислены оставшиеся полезные доработки, которые имеет смысл сделать на текущем пилотном VPS, не ломая работающие сервисы.

## 1. Убрать warning `trusted_key_servers`

### Что это такое

Synapse предупреждает, что использует `matrix.org` как доверенный key server для проверки federation-ключей.

### Это опасно?

Нет. Это не ошибка, а warning. Если тебя устраивает `matrix.org` как trusted key server, предупреждение можно просто подавить.

### Что сделать

Создать отдельный override-конфиг:

```bash
cat >/etc/matrix-synapse/conf.d/key-servers.yaml <<'EOF'
suppress_key_server_warning: true
trusted_key_servers:
  - server_name: "matrix.org"
EOF
```

Технический комментарий:

- создаёт отдельный YAML-файл для Synapse;
- явно фиксирует trusted key server и отключает warning.

Простыми словами:

- мы говорим серверу: “да, я осознанно разрешаю использовать `matrix.org` для проверки ключей других Matrix-серверов, хватит меня об этом предупреждать”.

Применение:

```bash
chown root:matrix-synapse /etc/matrix-synapse/conf.d/key-servers.yaml
chmod 640 /etc/matrix-synapse/conf.d/key-servers.yaml
systemctl restart matrix-synapse
systemctl status matrix-synapse --no-pager
```

## 2. Аккуратная заглушка на корне `matrix.ibessonniy.ru/`

### Зачем

`matrix.ibessonniy.ru` — это homeserver API, а не сайт для пользователей. На корне домена браузер может видеть `403`, `404` или техничный текст. Это нормально, но выглядит сыро.

### Что сделать

В `nginx` root-location для `matrix.ibessonniy.ru` лучше заменить на короткую понятную заглушку.

Пример:

```nginx
location = / {
    default_type text/plain;
    return 200 "Matrix homeserver is running. Use a Matrix client to connect.\n";
}
```

Технический комментарий:

- возвращает обычный текст на корне домена;
- не вмешивается в `/_matrix` и federation endpoints.

Простыми словами:

- если человек откроет домен в браузере, он увидит понятное сообщение, а не странную ошибку.

Применение после правки конфига:

```bash
nginx -t
systemctl reload nginx
curl -i https://matrix.ibessonniy.ru/
```

## 3. Регулярные бэкапы

### Что нужно сохранять

Обязательный минимум:

- дамп БД `synapse`;
- каталог media store;
- конфиги `Synapse`, `nginx`, `coturn`;
- signing key и секреты Synapse.

### Рекомендуемая структура

```bash
mkdir -p /opt/backups/matrix
mkdir -p /opt/backups/matrix/postgres
mkdir -p /opt/backups/matrix/media
mkdir -p /opt/backups/matrix/config
```

Технический комментарий:

- создаёт отдельные каталоги для бэкапов;
- упрощает дальнейшую автоматизацию и очистку старых архивов.

Простыми словами:

- заранее раскладываем будущие резервные копии по понятным папкам.

### Скрипт бэкапа

Создать файл `/usr/local/bin/backup-matrix.sh`:

```bash
cat >/usr/local/bin/backup-matrix.sh <<'EOF'
#!/bin/sh
set -eu

STAMP="$(date +%F-%H%M%S)"
BASE="/opt/backups/matrix"

mkdir -p "$BASE/postgres" "$BASE/media" "$BASE/config"

sudo -u postgres pg_dump synapse | gzip > "$BASE/postgres/synapse-$STAMP.sql.gz"
tar -czf "$BASE/config/matrix-config-$STAMP.tar.gz" \
  /etc/matrix-synapse \
  /etc/nginx/sites-available/matrix.ibessonniy.ru \
  /etc/nginx/sites-available/turn.ibessonniy.ru \
  /etc/turnserver.conf \
  /etc/turnserver/certs

tar -czf "$BASE/media/synapse-media-$STAMP.tar.gz" /var/lib/matrix-synapse

find "$BASE/postgres" -type f -mtime +14 -delete
find "$BASE/config" -type f -mtime +14 -delete
find "$BASE/media" -type f -mtime +7 -delete
EOF
```

Сделать исполняемым:

```bash
chmod 750 /usr/local/bin/backup-matrix.sh
```

Технический комментарий:

- делает dump PostgreSQL;
- архивирует конфиги;
- архивирует данные Synapse;
- чистит слишком старые резервные копии.

Простыми словами:

- команда создаёт “страховочную копию” базы, настроек и файлов сервера, чтобы можно было восстановиться после ошибки или поломки.

Пробный запуск:

```bash
/usr/local/bin/backup-matrix.sh
ls -lah /opt/backups/matrix/postgres
ls -lah /opt/backups/matrix/config
ls -lah /opt/backups/matrix/media
```

### Автоматизация через cron

Открыть crontab:

```bash
crontab -e
```

Добавить:

```cron
17 3 * * * /usr/local/bin/backup-matrix.sh >/var/log/backup-matrix.log 2>&1
```

Технический комментарий:

- запускает бэкап каждый день в `03:17`;
- пишет лог в `/var/log/backup-matrix.log`.

Простыми словами:

- сервер сам будет делать резервную копию раз в день без ручного запуска.

## 4. Проверка Federation Tester

### Зачем

Даже если локально всё работает, federation может быть сломана из-за TLS, `8448`, прокси или DNS.

### Что проверить

Открыть:

- https://federationtester.matrix.org/#matrix.ibessonniy.ru

Технический комментарий:

- сервис matrix.org проверяет, может ли другой homeserver достучаться до твоего сервера как по federation.

Простыми словами:

- это внешний тест: “видит ли интернет твой Matrix-сервер так, как его должны видеть другие серверы”.

## 5. Отдельный `synapse-admin`

### Зачем

Сервер уже работает, но штатной красивой web-admin панели у Synapse нет. Если нужен удобный интерфейс для:

- просмотра пользователей;
- комнат;
- жалоб;
- registration tokens;
- федерации,

то обычно ставят отдельный `synapse-admin`.

### Рекомендация по домену

Не вешать админку на `matrix.ibessonniy.ru/`. Лучше отдельный поддомен:

- `admin.matrix.ibessonniy.ru`

или:

- `synapse-admin.ibessonniy.ru`

### Почему не на тот же домен

- чище архитектурно;
- проще контролировать доступ;
- меньше шанс сломать homeserver API;
- легче потом вынести или закрыть по IP/VPN/basic auth.

### Минимальный план

1. Выдать отдельный `A`-record на VPS.
2. Развернуть `synapse-admin` как отдельный статический фронт.
3. Настроить `nginx` на новый домен.
4. Входить в него под существующим admin-пользователем `@bessonniy:matrix.ibessonniy.ru`.

## 6. Что НЕ закрыто на текущем этапе

### Современные звонки в Element X

Этот пункт уже закрыт отдельным этапом `Matrix RTC / Element Call`.

Итоговое состояние:

- `LiveKit`
- `lk-jwt-service`
- `/.well-known/matrix/client`
- подтверждённые голосовые и видеозвонки в `Element X`

Детали зафиксированы в отдельном документе [matrix-rtc-element-call.md](./matrix-rtc-element-call.md).
