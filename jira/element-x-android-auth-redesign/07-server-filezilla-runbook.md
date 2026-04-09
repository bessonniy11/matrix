# 07. Пошаговый runbook: сервер + FileZilla

## Зачем этот документ
Это практический план для запуска `matrix-auth-gateway` на сервере, если основной способ выкладки файлов — через FileZilla.

Документ отвечает на вопросы:
- как устроен backend;
- какие файлы где должны лежать;
- что именно загружать на сервер;
- как запускать и проверять;
- как откатываться.

## Как устроен backend (простыми словами)
1. `matrix-auth-gateway` — отдельный сервис, не часть Synapse.
2. Он работает как HTTP API на сервере (локально, например `127.0.0.1:8091`).
3. `nginx` принимает внешний запрос на `auth.matrix.ibessonniy.ru` и проксирует в gateway.
4. Gateway:
- читает/пишет временные данные в `Redis`;
- вызывает Matrix/Synapse API (`127.0.0.1:8008`) для операций с аккаунтами;
- отправляет письма через SMTP.
5. Старый Matrix login (`/_matrix/*`) остается как есть.

Итог: это отдельная папка/сервис, который "стучится" в Matrix API и SMTP, но не заменяет Matrix.

## Что нужно подготовить локально перед заливкой
1. Репозиторий `projects/matrix-auth-gateway`.
2. Linux-бинарник gateway (важно: не Windows `.exe`).
3. Файл конфигурации окружения `.env` (на основе `06-env-example-template.md`).
4. Шаблон `systemd` unit.
5. Шаблон `nginx` vhost для `auth.matrix.ibessonniy.ru`.

## Что именно загружаем через FileZilla
Через FileZilla загружаются только артефакты релиза:
1. `auth-gateway` (Linux binary) -> `/opt/element-auth-gateway/releases/<version>/auth-gateway`
2. `app.env` -> `/etc/element-auth-gateway/app.env`

Обычно НЕ загружаем через FileZilla:
1. `/etc/systemd/system/element-auth-gateway.service`
2. `/etc/nginx/sites-available/auth.matrix.ibessonniy.ru`

Их лучше создавать на сервере вручную (ssh + editor), чтобы не сломать права и владельца.

## Рекомендуемая структура на сервере
```text
/opt/element-auth-gateway/
  releases/
    2026-04-10_01/
      auth-gateway
  current -> /opt/element-auth-gateway/releases/2026-04-10_01

/etc/element-auth-gateway/
  app.env

/etc/systemd/system/
  element-auth-gateway.service

/etc/nginx/sites-available/
  auth.matrix.ibessonniy.ru
```

## Шаги развёртывания (первый запуск)

### Шаг 0. DNS и TLS (обязательный pre-step)
1. Создать DNS-запись:
   - `auth.matrix.ibessonniy.ru -> A -> <IP вашего VPS>`.
2. Проверить резолв:
```bash
dig +short auth.matrix.ibessonniy.ru
```
3. Выпустить сертификат для `auth.matrix.ibessonniy.ru` (Let's Encrypt / ваш способ).
4. Убедиться, что на сервере есть:
   - `/etc/letsencrypt/live/auth.matrix.ibessonniy.ru/fullchain.pem`
   - `/etc/letsencrypt/live/auth.matrix.ibessonniy.ru/privkey.pem`

### Шаг 1. Подготовить каталоги и права
```bash
sudo mkdir -p /opt/element-auth-gateway/releases/2026-04-10_01
sudo mkdir -p /etc/element-auth-gateway
sudo useradd --system --no-create-home --shell /usr/sbin/nologin element-auth || true
sudo chown -R element-auth:element-auth /opt/element-auth-gateway
```

### Шаг 2. Залить файлы через FileZilla
1. Загрузить бинарник в `/opt/element-auth-gateway/releases/2026-04-10_01/auth-gateway`.
2. Загрузить env в `/etc/element-auth-gateway/app.env`.

### Шаг 3. Выставить права
```bash
sudo chmod 750 /opt/element-auth-gateway/releases/2026-04-10_01/auth-gateway
sudo chmod 600 /etc/element-auth-gateway/app.env
sudo chown element-auth:element-auth /opt/element-auth-gateway/releases/2026-04-10_01/auth-gateway
```

### Шаг 4. Создать symlink `current`
```bash
sudo ln -sfn /opt/element-auth-gateway/releases/2026-04-10_01 /opt/element-auth-gateway/current
```

### Шаг 5. Создать `systemd` unit
Файл: `/etc/systemd/system/element-auth-gateway.service`

```ini
[Unit]
Description=Element Matrix Auth Gateway
After=network.target

[Service]
Type=simple
User=element-auth
WorkingDirectory=/opt/element-auth-gateway/current
EnvironmentFile=/etc/element-auth-gateway/app.env
ExecStart=/opt/element-auth-gateway/current/auth-gateway
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Варианты запуска сервиса:
1. Отдельный системный пользователь, например `element-auth` (рекомендуемо и для MVP, и для PROD).
2. `User=root` только как аварийный временный обходной путь.
3. Контейнерный запуск (позже, при усложнении эксплуатации).

Решение для проекта:
- MVP: запускать сразу под отдельным service-user (`element-auth`).
- PROD: тот же подход, дополнительно ужесточить sandbox-параметры systemd (`NoNewPrivileges`, `PrivateTmp`, `ProtectSystem` и т.д.).

### Шаг 6. Запустить сервис
```bash
sudo systemctl daemon-reload
sudo systemctl enable element-auth-gateway
sudo systemctl restart element-auth-gateway
sudo systemctl status element-auth-gateway --no-pager
```

### Шаг 7. Настроить `nginx` vhost
Файл: `/etc/nginx/sites-available/auth.matrix.ibessonniy.ru`

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name auth.matrix.ibessonniy.ru;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name auth.matrix.ibessonniy.ru;

    # Пути сертификатов подставить свои
    ssl_certificate /etc/letsencrypt/live/auth.matrix.ibessonniy.ru/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/auth.matrix.ibessonniy.ru/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass http://127.0.0.1:8091;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Активировать конфиг:
```bash
sudo ln -sfn /etc/nginx/sites-available/auth.matrix.ibessonniy.ru /etc/nginx/sites-enabled/auth.matrix.ibessonniy.ru
sudo nginx -t
sudo systemctl reload nginx
```

## Проверка после запуска
1. Сервис поднялся:
```bash
systemctl status element-auth-gateway --no-pager
```
2. Логи:
```bash
journalctl -u element-auth-gateway -n 100 --no-pager
```
3. Проверка endpoint:
```bash
curl -i https://auth.matrix.ibessonniy.ru/health
```
4. Проверка тестового запроса регистрации/reset с тестовым аккаунтом.

## Как выкладывать новую версию (через FileZilla)
1. Создать новый релиз-каталог: `/opt/element-auth-gateway/releases/<new_version>`.
2. Залить новый бинарник туда.
3. Если нужно — обновить `/etc/element-auth-gateway/app.env`.
4. Переключить symlink:
```bash
sudo ln -sfn /opt/element-auth-gateway/releases/<new_version> /opt/element-auth-gateway/current
sudo systemctl restart element-auth-gateway
```
5. Smoke-check (`status`, `health`, тест reset/register).

## Откат (быстро)
1. Вернуть symlink на предыдущую версию:
```bash
sudo ln -sfn /opt/element-auth-gateway/releases/<prev_version> /opt/element-auth-gateway/current
sudo systemctl restart element-auth-gateway
```
2. Если проблема в новой логике:
- в `app.env` выставить `CUSTOM_AUTH_V1_ENABLED=false`;
- restart сервиса.

Это отключит новый сценарий без влияния на стандартный Matrix login.

## Что важно не делать
1. Не складывать прод-артефакты в `/root`.
2. Не заменять существующие `matrix.ibessonniy.ru` nginx-правила.
3. Не трогать `/_matrix/*` маршруты.
4. Не загружать Windows-бинарник на Linux сервер.
