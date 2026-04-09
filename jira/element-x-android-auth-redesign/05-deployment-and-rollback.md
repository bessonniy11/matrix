# 05. Деплой и откат backend на VPS

## Ключевой ответ
- Да, это **дополнительный backend**, а не замена `Synapse`.
- Физически на сервер нужно заливать только артефакты `auth-gateway` (бинарник + конфиг + unit/nginx-конфиг).
- Текущий Matrix-контур (`Synapse`, `PostgreSQL`, `nginx`, `coturn`, `livekit`) остается как есть.
- Исходники backend хранятся в `projects/matrix-auth-gateway` как git submodule.

## Модель работы с подмодулем
1. Разработка backend ведется в репозитории `matrix-auth-gateway` (внутри `projects/matrix-auth-gateway`).
2. После готовности версии в родительском репозитории обновляется указатель submodule на нужный commit.
3. Документация в `jira/element-x-android-auth-redesign` фиксирует, какая версия backend ожидается в релизе.
4. На VPS выкладывается бинарник, собранный из зафиксированного commit подмодуля.

## Preflight перед первой выкладкой (обязательно)
- Подтвердить фактические пути конфигов `nginx` на VPS (они могут отличаться от `sites-available`).
- Подтвердить способ запуска сервисов (`systemd`), пользователя сервиса и права на каталоги.
- Зафиксировать отдельного service-user для gateway (не `root` в штатном режиме).
- Подтвердить, что порт `127.0.0.1:8091` свободен.
- Подтвердить, что `redis-server` доступен локально и не конфликтует по ACL/паролю.
- Сделать бэкап текущих `nginx`-конфигов перед добавлением `auth.matrix.ibessonniy.ru`.

## Рекомендуемая структура на сервере
Важно: не раскладывать прод-артефакты в `/root` (по скриншоту там рабочая зона админа, а не стабильный путь деплоя).

```text
/opt/element-auth-gateway/
  releases/
    2026-04-09_01/
      auth-gateway            # бинарник Go
  current -> /opt/element-auth-gateway/releases/2026-04-09_01

/etc/element-auth-gateway/
  app.env                     # секреты и флаги

/etc/systemd/system/
  element-auth-gateway.service

/etc/nginx/sites-available/
  auth.matrix.ibessonniy.ru
```

Примечание:
- путь `sites-available` указан как типовой для Debian/Ubuntu;
- если на вашем VPS другая схема (`conf.d`, панельный шаблон, кастомные include), использовать фактическую структуру сервера.

## Что именно нужно заливать
1. Новый бинарник `auth-gateway` в новую папку `releases/<version>`.
2. Обновленный `app.env` только при изменении конфигурации/секретов.
3. `systemd` unit обычно заливается один раз, затем меняется редко.
4. `nginx`-конфиг для `auth.matrix.ibessonniy.ru` обычно заливается один раз.

## Минимальная схема конфигурации (`app.env`)
- `HTTP_ADDR=127.0.0.1:8091`
- `CUSTOM_AUTH_V1_ENABLED=true`
- `REDIS_ADDR=127.0.0.1:6379`
- `RESET_COOLDOWN_SECONDS=120`
- `SMTP_HOST=...`
- `SMTP_PORT=587`
- `SMTP_USER=...`
- `SMTP_PASS=...`
- `SMTP_FROM=...`
- `SYNAPSE_BASE_URL=http://127.0.0.1:8008`
- `SYNAPSE_ADMIN_TOKEN=...`

## Как выкладывать новую версию (безопасно)
1. Залить бинарник в новую версионную папку `releases/<version>`.
2. Проверить права на запуск (`chmod 750 auth-gateway`).
3. Переключить симлинк `current` на новую версию.
4. `systemctl restart element-auth-gateway`.
5. Проверить health endpoint и 1-2 auth-метода в smoke-тесте.
6. Проверить, что обычный Matrix login по-прежнему работает.

## Как делать откат (если что-то пошло не так)
1. Переключить симлинк `current` на предыдущую версию.
2. `systemctl restart element-auth-gateway`.
3. Если нужно мгновенно отключить новую логику: `CUSTOM_AUTH_V1_ENABLED=false` и restart.
4. Убедиться, что старый вход через Matrix работает (он не должен ломаться в любом случае).

## Почему откат простой
- `auth-gateway` изолирован от `/_matrix/*`.
- У него нет второй master-БД пользователей.
- Временное состояние (`registration_session`, cooldown/rate-limit) живет в `Redis` и не критично для восстановления.

## Обязательные операционные меры
- Логи сервиса хранить через `journald` с лимитом размера.
- Запускать `element-auth-gateway` под выделенным системным пользователем с минимальными правами.
- Алерты на:
  - падение `element-auth-gateway.service`;
  - рост ошибок `5xx`;
  - проблемы SMTP;
  - заполнение диска `/` (учитывая инцидент 2026-04-03).
- Перед каждым релизом сохранять текущие копии:
  - `/etc/element-auth-gateway/app.env`
  - `/etc/nginx/sites-available/auth.matrix.ibessonniy.ru`
  - `systemd` unit.

## Граница обратной совместимости
- Старые клиенты и официальные приложения идут напрямую по стандартному Matrix login.
- Новая логика email-паролей активируется только при `X-Client-Auth-Mode: custom_auth_v1` и включенном server-side toggle.
