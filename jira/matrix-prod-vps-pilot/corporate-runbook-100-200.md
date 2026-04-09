# Корпоративный Runbook: Matrix/Element для 100-200 пользователей

## Назначение

Это подробный пошаговый план будущего развёртывания корпоративного Matrix-мессенджера для `100-200` пользователей.

Документ специально написан в двух слоях:

- технический комментарий — что делает команда;
- простыми словами — зачем это нужно даже не программисту.

## Целевой результат

В конце работ заказчик должен получить:

- `Synapse` на отдельном домене;
- `PostgreSQL`;
- `nginx` с `HTTPS`;
- federation;
- `coturn`;
- отдельный `Element Web`;
- отдельный `synapse-admin`;
- регулярные бэкапы;
- документированное восстановление;
- отдельный следующий этап под современные звонки `Matrix RTC / Element Call`.

## Рекомендуемая инфраструктура

### Минимум

- `4 vCPU`
- `8 GiB RAM`
- `160-200 GiB NVMe SSD`
- `Ubuntu 24.04 LTS` или `Debian 12`
- публичный `IPv4`

### Лучше с запасом

- `8 vCPU`
- `16 GiB RAM`
- `250+ GiB NVMe SSD`

Простыми словами:

- для `100-200` пользователей лучше сразу брать сервер с запасом, чтобы он не начал задыхаться на истории, медиа, federation и шифровании.

## Рекомендуемая доменная схема

- `matrix.customer-domain.tld` — Synapse
- `element.customer-domain.tld` — Element Web
- `turn.customer-domain.tld` — coturn
- `admin.customer-domain.tld` — synapse-admin

## Последовательность работ

1. Подготовить DNS.
2. Подготовить сервер.
3. Настроить firewall.
4. Установить и подготовить `PostgreSQL`.
5. Установить `Synapse`.
6. Настроить `nginx` и `HTTPS`.
7. Настроить federation.
8. Настроить `coturn`.
9. Развернуть `Element Web`.
10. Развернуть `synapse-admin`.
11. Настроить бэкапы.
12. Провести проверки.
13. Отдельно запланировать `Matrix RTC / Element Call`.

## Этап 1. DNS

Создать `A`-записи:

- `matrix.customer-domain.tld`
- `element.customer-domain.tld`
- `turn.customer-domain.tld`
- `admin.customer-domain.tld`

Проверка:

```bash
dig +short matrix.customer-domain.tld
dig +short element.customer-domain.tld
dig +short turn.customer-domain.tld
dig +short admin.customer-domain.tld
```

Технический комментарий:

- показывает, на какой IP реально указывает каждый домен.

Простыми словами:

- проверяем, что домены смотрят именно на нужный сервер.

## Этап 2. Базовая подготовка ОС

```bash
apt update
apt install -y curl wget gnupg2 ca-certificates lsb-release apt-transport-https \
  nginx postgresql postgresql-contrib certbot python3-certbot-nginx coturn ufw jq
```

Технический комментарий:

- ставит веб-сервер, базу, сертификаты, TURN, firewall и вспомогательные утилиты.

Простыми словами:

- это базовый набор программ, без которых сервер мессенджера не собрать.

Проверки:

```bash
nproc
free -h
df -h
timedatectl
```

Технический комментарий:

- показывает CPU, RAM, диск и время.

Простыми словами:

- убеждаемся, что сервер живой, нужного размера и с правильным временем.

## Этап 3. Firewall

```bash
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 8448/tcp
ufw allow 3478/tcp
ufw allow 3478/udp
ufw allow 5349/tcp
ufw allow 5349/udp
ufw allow 49160:49200/udp
ufw enable
ufw status verbose
```

Технический комментарий:

- открывает только нужные порты: SSH, веб, federation и TURN.

Простыми словами:

- оставляем серверу только нужные “двери”, остальные закрываем.

## Этап 4. PostgreSQL

Сгенерировать пароль:

```bash
openssl rand -hex 32
```

Технический комментарий:

- создаёт длинный случайный секрет.

Простыми словами:

- это сложный пароль для БД, его нельзя заменять чем-то вроде `123456`.

Создать роль и БД:

```bash
sudo -u postgres psql <<'SQL'
CREATE ROLE synapse_user LOGIN PASSWORD 'PASTE_STRONG_DB_PASSWORD_HERE';
CREATE DATABASE synapse
  ENCODING 'UTF8'
  LC_COLLATE='C'
  LC_CTYPE='C'
  TEMPLATE template0
  OWNER synapse_user;
SQL
```

Технический комментарий:

- создаёт отдельную роль и отдельную БД под Synapse;
- locale `C` соответствует рекомендациям Synapse.

Простыми словами:

- делаем отдельное хранилище именно для мессенджера, чтобы он не смешивался с другими системами.

Проверка:

```bash
sudo -u postgres psql -lqt | cat
```

## Этап 5. Установка Synapse

Подключить официальный репозиторий Matrix и установить пакет:

```bash
wget -O /usr/share/keyrings/matrix-org-archive-keyring.gpg https://packages.matrix.org/debian/matrix-org-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/matrix-org-archive-keyring.gpg] https://packages.matrix.org/debian/ $(lsb_release -cs) main" > /etc/apt/sources.list.d/matrix-org.list
apt update
apt install -y matrix-synapse-py3
```

Во время установки:

- `server name` -> `matrix.customer-domain.tld`
- `report stats` -> `No`

Простыми словами:

- ставим сам сервер Matrix и сразу задаём его основной адрес.

## Этап 6. Конфиг Synapse

Сгенерировать два секрета:

```bash
openssl rand -hex 32
openssl rand -hex 32
```

Один использовать как `macaroon_secret_key`, другой как `registration_shared_secret`.

Конфиг БД:

```bash
cat >/etc/matrix-synapse/conf.d/database.yaml <<'EOF'
database:
  name: psycopg2
  args:
    user: synapse_user
    password: "PASTE_STRONG_DB_PASSWORD_HERE"
    dbname: synapse
    host: 127.0.0.1
    port: 5432
    cp_min: 5
    cp_max: 10
EOF
```

Базовые секреты:

```bash
cat >/etc/matrix-synapse/conf.d/secrets.yaml <<'EOF'
public_baseurl: "https://matrix.customer-domain.tld/"
macaroon_secret_key: "PASTE_MACAROON_SECRET_HERE"
registration_shared_secret: "PASTE_REGISTRATION_SHARED_SECRET_HERE"
enable_registration: false
EOF
```

Подавить trusted key warning:

```bash
cat >/etc/matrix-synapse/conf.d/key-servers.yaml <<'EOF'
suppress_key_server_warning: true
trusted_key_servers:
  - server_name: "matrix.org"
EOF
```

Права и перезапуск:

```bash
chown root:matrix-synapse /etc/matrix-synapse/conf.d/database.yaml /etc/matrix-synapse/conf.d/secrets.yaml /etc/matrix-synapse/conf.d/key-servers.yaml
chmod 640 /etc/matrix-synapse/conf.d/database.yaml /etc/matrix-synapse/conf.d/secrets.yaml /etc/matrix-synapse/conf.d/key-servers.yaml
systemctl restart matrix-synapse
systemctl status matrix-synapse --no-pager
```

Простыми словами:

- сообщаем серверу, где база, какой у него внешний адрес и какие секреты использовать;
- открытую регистрацию сразу выключаем.

## Этап 7. nginx и HTTPS

Подготовить webroot:

```bash
mkdir -p /var/www/matrix.customer-domain.tld/public
printf 'bootstrap\n' >/var/www/matrix.customer-domain.tld/public/index.html
```

HTTP-конфиг для получения сертификата:

```bash
cat >/etc/nginx/sites-available/matrix.customer-domain.tld <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name matrix.customer-domain.tld;

    root /var/www/matrix.customer-domain.tld/public;

    location /.well-known/acme-challenge/ {
        allow all;
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

```bash
ln -s /etc/nginx/sites-available/matrix.customer-domain.tld /etc/nginx/sites-enabled/matrix.customer-domain.tld
nginx -t
systemctl reload nginx
certbot certonly --webroot -w /var/www/matrix.customer-domain.tld/public -d matrix.customer-domain.tld
```

Основной конфиг:

```bash
cat >/etc/nginx/sites-available/matrix.customer-domain.tld <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name matrix.customer-domain.tld;

    root /var/www/matrix.customer-domain.tld/public;

    location /.well-known/acme-challenge/ {
        allow all;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    listen 8448 ssl http2;
    listen [::]:8448 ssl http2;
    server_name matrix.customer-domain.tld;

    ssl_certificate /etc/letsencrypt/live/matrix.customer-domain.tld/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/matrix.customer-domain.tld/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    client_max_body_size 100M;

    location ~ ^(/_matrix|/_synapse/client) {
        proxy_pass http://127.0.0.1:8008;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host:$server_port;
        proxy_http_version 1.1;
    }

    location = / {
        default_type text/plain;
        return 200 "Matrix homeserver is running. Use a Matrix client to connect.\n";
    }
}
EOF
```

```bash
nginx -t
systemctl reload nginx
curl -i https://matrix.customer-domain.tld/_matrix/client/versions
curl -i https://matrix.customer-domain.tld:8448/_matrix/federation/v1/version
```

Простыми словами:

- сначала получаем сертификат;
- потом подключаем защищённый домен и проксируем Matrix API на локальный Synapse.

## Этап 8. coturn

Сначала сертификат для `turn.customer-domain.tld`, затем `TURN_SECRET`, затем конфиг:

```bash
openssl rand -hex 32
```

```bash
install -d -m 750 -o root -g turnserver /etc/turnserver/certs
install -m 640 -o root -g turnserver /etc/letsencrypt/live/turn.customer-domain.tld/fullchain.pem /etc/turnserver/certs/fullchain.pem
install -m 640 -o root -g turnserver /etc/letsencrypt/live/turn.customer-domain.tld/privkey.pem /etc/turnserver/certs/privkey.pem
```

```bash
cat >/etc/turnserver.conf <<'EOF'
use-auth-secret
static-auth-secret=PASTE_TURN_SECRET_HERE
realm=turn.customer-domain.tld
server-name=turn.customer-domain.tld
fingerprint
listening-ip=SERVER_PUBLIC_IP
external-ip=SERVER_PUBLIC_IP
listening-port=3478
tls-listening-port=5349
min-port=49160
max-port=49200
cert=/etc/turnserver/certs/fullchain.pem
pkey=/etc/turnserver/certs/privkey.pem
no-cli
no-tlsv1
no-tlsv1_1
log-file=/var/log/turnserver/turn.log
simple-log
verbose
stale-nonce=600
user-quota=32
total-quota=400
no-multicast-peers
denied-peer-ip=0.0.0.0-0.255.255.255
denied-peer-ip=10.0.0.0-10.255.255.255
denied-peer-ip=100.64.0.0-100.127.255.255
denied-peer-ip=127.0.0.0-127.255.255.255
denied-peer-ip=169.254.0.0-169.254.255.255
denied-peer-ip=172.16.0.0-172.31.255.255
denied-peer-ip=192.168.0.0-192.168.255.255
denied-peer-ip=224.0.0.0-239.255.255.255
denied-peer-ip=240.0.0.0-255.255.255.255
no-tcp-relay
EOF
```

```bash
mkdir -p /var/log/turnserver
chown turnserver:turnserver /var/log/turnserver
systemctl restart coturn
systemctl status coturn --no-pager
```

Подключить TURN к Synapse:

```bash
cat >/etc/matrix-synapse/conf.d/turn.yaml <<'EOF'
turn_uris:
  - "turn:turn.customer-domain.tld:3478?transport=udp"
  - "turn:turn.customer-domain.tld:3478?transport=tcp"
  - "turns:turn.customer-domain.tld:5349?transport=tcp"
turn_shared_secret: "PASTE_TURN_SECRET_HERE"
turn_user_lifetime: 1h
turn_allow_guests: false
EOF
```

```bash
chown root:matrix-synapse /etc/matrix-synapse/conf.d/turn.yaml
chmod 640 /etc/matrix-synapse/conf.d/turn.yaml
systemctl restart matrix-synapse
```

Простыми словами:

- TURN помогает звонкам пробиваться через интернет и NAT, но сам по себе уже не гарантирует работу новых клиентов `Element X`.

## Этап 9. Пользователи

Создать admin:

```bash
register_new_matrix_user \
  -c /etc/matrix-synapse/homeserver.yaml \
  -c /etc/matrix-synapse/conf.d/ \
  http://127.0.0.1:8008
```

Создать второго обычного пользователя — той же командой, но `Make admin [no]`.

Простыми словами:

- первый аккаунт нужен для администрирования;
- второй нужен для проверки логина, комнат и звонков.

## Этап 10. Element Web и synapse-admin

Разворачивать на отдельных поддоменах:

- `element.customer-domain.tld`
- `admin.customer-domain.tld`

Простыми словами:

- web-клиент и админка не должны жить на одном корне с homeserver API.

## Этап 11. Бэкапы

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
  /etc/nginx/sites-available \
  /etc/turnserver.conf \
  /etc/turnserver/certs
tar -czf "$BASE/media/synapse-media-$STAMP.tar.gz" /var/lib/matrix-synapse
find "$BASE/postgres" -type f -mtime +14 -delete
find "$BASE/config" -type f -mtime +14 -delete
find "$BASE/media" -type f -mtime +7 -delete
EOF
```

```bash
chmod 750 /usr/local/bin/backup-matrix.sh
crontab -e
```

Добавить:

```cron
17 3 * * * /usr/local/bin/backup-matrix.sh >/var/log/backup-matrix.log 2>&1
```

Простыми словами:

- сервер будет каждый день сам сохранять базу, настройки и файлы мессенджера.

## Этап 12. Проверки

```bash
systemctl --failed
systemctl status nginx --no-pager
systemctl status postgresql --no-pager
systemctl status matrix-synapse --no-pager
systemctl status coturn --no-pager
ss -tulpn | egrep '22|80|443|8448|3478|5349|8008|5432'
curl -i https://matrix.customer-domain.tld/_matrix/client/versions
curl -i https://matrix.customer-domain.tld:8448/_matrix/federation/v1/version
```

Проверить Federation Tester:

- https://federationtester.matrix.org/#matrix.customer-domain.tld

## Этап 13. Отдельный этап для современных звонков

### Важно

Для современных клиентов `Element X` одного `coturn` может быть недостаточно.

Нужен отдельный этап:

- `Matrix RTC`
- `Element Call`
- `LiveKit`
- `rtc_foci`
- `/.well-known/matrix/client`

Простыми словами:

- современные звонки — это уже отдельная маленькая система поверх базового Matrix-сервера.
