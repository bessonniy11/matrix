# Инцидент 2026-04-03: недоступность Matrix/Synapse (500/502)

## Кратко

Утром 3 апреля 2026 `admin.matrix.ibessonniy.ru` и `matrix.ibessonniy.ru` стали недоступны:

- в админке Synapse Admin были ошибки `500`;
- клиентские запросы к Matrix через nginx отдавали `502 Bad Gateway`.

Основная причина: заполнение корневого диска `/` до `100%`, из-за чего Synapse не мог стабильно стартовать и писать логи.

## Симптомы

- `systemctl restart matrix-synapse` завершался ошибкой;
- `curl http://127.0.0.1:8008/_matrix/client/versions` -> `Connection refused`;
- `curl https://matrix.ibessonniy.ru/_matrix/client/versions` -> `502`;
- в `journalctl -xeu matrix-synapse.service`:
  - `OSError: [Errno 28] No space left on device`
  - `psycopg2.OperationalError ... 127.0.0.1:5432 failed: Connection refused`.

## Что показала диагностика

Проверка места:

- `/dev/sda1` (`/`) был заполнен на `100%`.
- Основные потребители:
  - `/var/lib/matrix-synapse/media/local_content` ~ `31G`
  - `/var/log/journal` ~ `1.4G`.

Критичный вывод: проблема была не в конфигурации `server_notices`, а в нехватке места и нестабильном старте зависимостей при full disk.

## Что сделано для восстановления

1. Остановлен Synapse:
   - `systemctl stop matrix-synapse`
2. Собрана диагностика:
   - `df -h`
   - `df -i`
   - `du -xh /var | sort -h | tail -n 30`
   - `du -xh /var/log | sort -h | tail -n 30`
3. Освобождено место:
   - `journalctl --vacuum-time=3d`
   - `apt-get clean`
   - `find /var/log -type f -name "*.gz" -delete`
   - `find /var/log -type f -name "*.1" -delete`
4. Проверен PostgreSQL:
   - `systemctl status postgresql`
   - `systemctl restart postgresql`
   - `pg_isready -h 127.0.0.1 -p 5432`
5. Запущен Synapse:
   - `systemctl restart matrix-synapse`
   - `systemctl status matrix-synapse --no-pager -l`
6. Проверена доступность API:
   - `curl -i http://127.0.0.1:8008/_matrix/client/versions`
   - `curl -i https://matrix.ibessonniy.ru/_matrix/client/versions`

Сервис восстановлен.

## Нужно ли повторять вручную

Иногда вручную придется, если не сделать профилактику. Правильный путь: настроить автоматические лимиты логов и регулярную очистку медиа.

## Профилактика (рекомендуется)

### 1) Ограничить рост systemd-journald

Файл `/etc/systemd/journald.conf`:

```ini
[Journal]
SystemMaxUse=500M
SystemKeepFree=1G
SystemMaxFileSize=100M
MaxRetentionSec=7day
```

Применить:

```bash
systemctl restart systemd-journald
journalctl --disk-usage
```

### 2) Регулярная очистка media в Synapse

Периодически удалять неиспользуемый медиа-контент через штатные admin-утилиты Synapse (с учетом retention-политики компании).  
Перед массовой очисткой обязательно делать бэкап.

### 3) Мониторинг заполнения диска

Минимум: алерт на пороги `80%`, `90%`, `95%` по `/`.

## Быстрые команды проверки свободного места

```bash
# Общая картина по разделам
df -h

# Свободные inode (важно при большом числе мелких файлов)
df -i

# Топ "тяжелых" директорий в /var
du -xh /var | sort -h | tail -n 30

# Размер системного журнала
journalctl --disk-usage
```

## Чек-лист при повторении инцидента

1. `systemctl stop matrix-synapse`
2. `df -h` и `journalctl --disk-usage`
3. Освободить место (журналы/кэш/старые ротации)
4. `pg_isready -h 127.0.0.1 -p 5432`
5. `systemctl restart matrix-synapse`
6. Проверка `/_matrix/client/versions` локально и через nginx
