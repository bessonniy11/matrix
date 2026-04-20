# matrix

## Submodules setup

### Псевдоплан

1. Клонировать репозиторий вместе с сабмодулями (или инициализировать их в уже существующем клоне).
2. Синхронизировать настройки из `.gitmodules` в локальный `.git/config`.
3. Скачать все сабмодули рекурсивно.
4. Проверить, что все сабмодули зафиксированы и находятся в корректном состоянии.

### Первый клон проекта (рекомендуется)

```powershell
git clone --recurse-submodules https://github.com/<org-or-user>/matrix.git
cd matrix
git submodule status --recursive
```

### Если репозиторий уже клонирован

```powershell
git submodule sync --recursive
git submodule update --init --recursive
git submodule status --recursive
```

### Текущие сабмодули проекта

- `projects/element-desktop`
- `projects/element-ios`
- `projects/element-android`
- `projects/element-x-android` (Element X для Android; Play — `io.element.android.x`)
- `projects/element-web`

### Важно: ZIP-архивы и Git LFS

Для `element-ios`/`element-android` (и потенциально других репозиториев с LFS) нельзя использовать подход "скачал ZIP -> `git init` -> push" как основной.

Причина:
- ZIP не содержит git-историю и полноценные LFS-объекты.
- При пуше могут появляться ошибки вида:
  - `missing or corrupt local objects`
  - `Object does not exist on the server: [404]`

Рекомендуемый путь: всегда начинать с полноценного `git clone`.

### Принятая схема remotes для сабмодулей

Для каждого сабмодуля:
- `origin` -> личный форк (`https://github.com/<your-user>/<repo>.git`)
- `upstream` -> официальный репозиторий (`https://github.com/element-hq/<repo>.git`)

Рекомендуется сразу запретить push в upstream:

```powershell
git remote set-url --push upstream DISABLED
git remote -v
```

### Как корректно подготовить сабмодуль "по-взрослому"

Пример для любого репозитория `<repo-name>` в папке `projects/<repo-name>`:

```powershell
cd projects
git clone https://github.com/element-hq/<repo-name>.git <repo-name>
cd <repo-name>

git remote rename origin upstream
git remote add origin https://github.com/<your-user>/<repo-name>.git
git remote set-url --push upstream DISABLED
git remote -v

git lfs install
git lfs fetch upstream --all
git lfs push origin --all

git push -u origin --all
git push origin --tags
```

### Как обновить сабмодули до удаленных веток

```powershell
git submodule update --remote --recursive
git status
```

После обновления нужно закоммитить новые gitlink-указатели в родительском репозитории:

```powershell
git add .gitmodules projects/element-desktop projects/element-ios projects/element-android projects/element-x-android projects/element-web
git commit -m "chore: update submodule pointers"
```

### Как добавить новый сабмодуль

```powershell
git submodule add <repo-url> <path>
git submodule sync --recursive
git submodule status --recursive
git add .gitmodules <path>
git commit -m "chore: add submodule <name>"
```

### Частые проблемы

- Если папка сабмодуля пустая: выполни `git submodule update --init --recursive`.
- Если изменили URL/путь в `.gitmodules`: выполни `git submodule sync --recursive`, затем `git submodule update --init --recursive`.
- Если push упал на LFS: выполни `git lfs fetch upstream --all`, затем `git lfs push origin --all`.
- Если завис `git lfs push origin --all`: подожди, операция может идти долго на больших репозиториях; при необходимости пушь сначала рабочую ветку, затем теги.
- Если CI использует этот репозиторий: обязательно включи шаг `git submodule update --init --recursive`.

### element-android: один debug APK под телефон (arm64), без пяти сплитов

По умолчанию `vector-app` собирает **несколько** APK по ABI плюс **universal**. Для локальных итераций на реальном смартфоне обычно достаточно **`vector-gplay-arm64-v8a-debug.apk`**.

#### Команда (из каталога `projects/element-android`)

```powershell
.\gradlew.bat :vector-app:assembleGplayDebug -PtargetAbi=arm64-v8a
```

Установка на подключённое устройство:

```powershell
.\gradlew.bat :vector-app:installGplayDebug -PtargetAbi=arm64-v8a
```

**Важно:** параметр **`-PtargetAbi=...`** сам по себе ничего не меняет, если в `vector-app/build.gradle` **нет** логики, которая его читает. Без неё Gradle по-прежнему соберёт все варианты.

#### Где лежит артефакт

`projects/element-android/vector-app/build/outputs/apk/gplay/debug/vector-gplay-arm64-v8a-debug.apk`

Допустимые значения: `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` (эмулятор x86_64 — `x86_64`).

#### Быстрые локальные правки в `vector-app/build.gradle` (не обязательно коммитить)

Если на текущей ветке **нет** поддержки `targetAbi`, добавь **сразу после** блока с `ext.abiVersionCodes = [...]` и **перед** `android {`:

```gradle
ext.supportedAbis = ["armeabi-v7a", "x86", "arm64-v8a", "x86_64"]

// Локально: -PtargetAbi=arm64-v8a — один APK и быстрее упаковка. Без параметра — как в CI (все ABI + universal).
def requestedAbi = project.findProperty("targetAbi")?.toString()
if (requestedAbi && !project.ext.supportedAbis.contains(requestedAbi)) {
    throw new GradleException("Unsupported targetAbi '${requestedAbi}'. Supported values: ${project.ext.supportedAbis.join(', ')}")
}
def selectedAbis = requestedAbi ? [requestedAbi] : project.ext.supportedAbis
def buildUniversalApk = !requestedAbi
```

Внутри `defaultConfig { ... }` **замени** жёстко прошитые `ndk { abiFilters ... }` и список `include` / `universalApk` в `splits.abi` на использование переменных:

```gradle
        // Keep abiFilter aligned with selectedAbis; universal только без -PtargetAbi.
        ndk {
            if (buildUniversalApk) {
                abiFilters(*selectedAbis as String[])
            }
        }

        splits {
            abi {
                enable true
                reset()
                include(*selectedAbis as String[])
                universalApk buildUniversalApk
            }
        }
```

Типичный **исходный** фрагмент (который нужно заменить) выглядит так:

```gradle
        ndk {
            abiFilters "armeabi-v7a", "x86", 'arm64-v8a', 'x86_64'
        }

        splits {
            abi {
                enable true
                reset()
                include "armeabi-v7a", "x86", "arm64-v8a", "x86_64"
                universalApk true
            }
        }
```

#### Альтернатива флагу в командной строке

Можно один раз прописать в **`projects/element-android/gradle.properties`** строку `targetAbi=arm64-v8a` — **не коммить**, если CI или другие разработчики ожидают полный набор APK.

#### Про название «Element X» в Google Play

Клиент в Play называется **Element X**, а в **`element-android`** (**Classic**) **gplay debug** часто выставляет имя вроде **Element Classic - dbg** (`vector-app/build.gradle`). Репозиторий **`element-x-android`** — это как раз клиент уровня **Element X** (Compose, Rust SDK); сабмодуль: `projects/element-x-android`.

### element-x-android: один debug APK (arm64), быстрее упаковки

Модуль приложения — **`app`**, flavor по умолчанию — **`gplay`**. Без параметра Gradle собирает **несколько** APK по ABI и **universal**. Для телефона обычно достаточно **arm64-v8a**.

В **`projects/element-x-android/app/build.gradle.kts`** уже заложена поддержка **`-PtargetAbi`** (тот же смысл, что и в `element-android`).

#### Команда (из каталога `projects/element-x-android`)

```powershell
.\gradlew.bat :app:assembleGplayDebug -PtargetAbi=arm64-v8a
```

Установка на устройство:

```powershell
.\gradlew.bat :app:installGplayDebug -PtargetAbi=arm64-v8a
```

#### Где лежит артефакт

`projects/element-x-android/app/build/outputs/apk/gplay/debug/` — файл вида **`app-gplay-arm64-v8a-debug.apk`** (префикс модуля `app`).

Допустимые значения **`targetAbi`**: `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`.

У **element-x-android** при **`-PtargetAbi`** в `app/build.gradle.kts` **не** выставляются **`ndk.abiFilters`** (только **splits**), иначе AGP падает с *Conflicting configuration … ndk abiFilters … splits abi filters*.

#### Локально без `-P` в командной строке

В **`projects/element-x-android/gradle.properties`** можно временно добавить **`targetAbi=arm64-v8a`** — **не коммить**, если это сломает ожидания CI.

### Ежедневный workflow (коротко)

1. Работай в нужном сабмодуле, ветвись от целевой ветки (`develop`/`dev`):
   ```powershell
   git checkout -b feature/<task-name>
   ```
2. Коммить и пушь в личный `origin` сабмодуля:
   ```powershell
   git push -u origin feature/<task-name>
   ```
3. Перейди в корень `matrix`, зафиксируй обновленный указатель сабмодуля:
   ```powershell
   cd ../../
   git add projects/<repo-name>
   git commit -m "chore: update <repo-name> submodule pointer"
   git push origin dev
   ```

### element-x-android: краткий вывод по «ломается вход / вылет при выборе сервера» (разобрать позже)

На одной и той же машине **официальный Element X с Play работал**, а **самосбор** давал вылет при выборе своего homeserver и «вечную» загрузку на matrix.org. После **пересборки всё стало нормально**.

**Что имело смысл в такой ситуации (зафиксировать для расследования):**

1. **Локальный Rust SDK** — если существует файл `projects/element-x-android/libraries/rustsdk/matrix-rust-sdk.aar`, то в **debug** Gradle подменяет Maven-артефакт (`libraries/matrix/impl/build.gradle.kts`); возможна рассинхронизация нативных `.so` и Kotlin/Rust FFI относительно кода приложения. Для проверки: удалить `.aar`, `gradlew clean`, собрать снова.
2. **Release vs debug** — в магазине стоит **release**; для сравнения с Play удобнее **`.\gradlew.bat :app:assembleGplayRelease`** (в FOSS-сборке release часто подписан debug-keystore из репо). Пакет совпадает с Play: `io.element.android.x`.
3. **Какой APK ставить** — артефакты в `app/build/outputs/apk/gplay/<debug|release>/`; при splits не перепутать **universal** и split по ABI с архитектурой телефона.

**Итог для последующего разбора:** первичные кандидаты на причину — **наличие/содержимое `matrix-rust-sdk.aar` + тип сборки (debug/release) + выбранный APK**, а не правки имени приложения или `targetAbi` сами по себе. Точную причину без сохранённого `adb logcat` и истории «какая команда gradle и какой файл ставили» не закрыть.

## Лимит загрузки файлов (Matrix/Synapse + nginx)

Ниже зафиксирован рабочий порядок, как увеличить лимит загрузки, например до **1 ГБ**.

Важно: фактический лимит определяется минимумом из:
- `max_upload_size` в Synapse;
- `client_max_body_size` в nginx (reverse proxy).

Если в одном месте `1G`, а в другом `100M`, итогом будет `100M`.

### 1. Выставить лимит в Synapse

```bash
sudo cp /etc/matrix-synapse/homeserver.yaml /etc/matrix-synapse/homeserver.yaml.bak.$(date +%F-%H%M%S)

if grep -qE '^[[:space:]]*max_upload_size:' /etc/matrix-synapse/homeserver.yaml; then
  sudo sed -i -E 's/^[[:space:]]*max_upload_size:.*/max_upload_size: 1G/' /etc/matrix-synapse/homeserver.yaml
else
  echo 'max_upload_size: 1G' | sudo tee -a /etc/matrix-synapse/homeserver.yaml >/dev/null
fi

sudo systemctl restart matrix-synapse
```

Проверка:

```bash
grep -n '^max_upload_size:' /etc/matrix-synapse/homeserver.yaml
sudo systemctl status matrix-synapse --no-pager
```

### 2. Выставить лимит в nginx

```bash
sudo cp /etc/nginx/sites-available/matrix.ibessonniy.ru /etc/nginx/sites-available/matrix.ibessonniy.ru.bak.$(date +%F-%H%M%S)
sudo sed -i -E 's/client_max_body_size[[:space:]]+[0-9]+[kKmMgG]?;/client_max_body_size 1G;/g' /etc/nginx/sites-available/matrix.ibessonniy.ru
sudo nginx -t && sudo systemctl reload nginx
```

Проверка:

```bash
sudo nginx -T | grep -n 'client_max_body_size'
```

### 3. Проверить через Matrix API

```bash
curl -i https://matrix.ibessonniy.ru/_matrix/client/versions
curl -i https://matrix.ibessonniy.ru/_matrix/media/v3/config
curl -i https://matrix.ibessonniy.ru/_matrix/media/r0/config
```

Если `media/*/config` возвращает `401`, это допустимо для части конфигураций.
В таком случае проверь с токеном:

```bash
source /etc/element-auth-gateway/app.env
curl -i -H "Authorization: Bearer ${SYNAPSE_ADMIN_TOKEN}" \
  https://matrix.ibessonniy.ru/_matrix/media/v3/config
```

Проверка в обход nginx (на самом сервере):

```bash
curl -i http://127.0.0.1:8008/_matrix/media/v3/config
```

Ожидаемое значение для 1 ГБ:
- `"m.upload.size": 1073741824`

### 4. Если `curl -sS` показывает «пусто»

`curl -sS` скрывает HTTP-заголовки и может не показывать тело там, где оно отсутствует.  
Для диагностики всегда используй `-i` или `-v`:

```bash
curl -i https://matrix.ibessonniy.ru/_matrix/media/v3/config
```

### 5. Откат

Если нужно откатить быстро:

```bash
sudo cp /etc/matrix-synapse/homeserver.yaml.bak.<TIMESTAMP> /etc/matrix-synapse/homeserver.yaml
sudo cp /etc/nginx/sites-available/matrix.ibessonniy.ru.bak.<TIMESTAMP> /etc/nginx/sites-available/matrix.ibessonniy.ru

sudo systemctl restart matrix-synapse
sudo nginx -t && sudo systemctl reload nginx
```

## Сборка Windows EXE для Element Desktop (из локальных изменений element-web)

Этот сценарий нужен, если вы меняли фронтенд в `projects/element-web/apps/web` и хотите получить `.exe`, который содержит именно эти локальные правки.

### Важно

- Не запускайте `pnpm run fetch` в `apps/desktop` для такого кейса: `fetch` скачивает релизный web-пакет и перезаписывает локальные изменения.
- На Windows для `apps/web` нужен `sh` (используется `rethemendex.sh`). Проще всего добавить Git Bash в `PATH` текущей сессии PowerShell.

ЗАПУСК WEB ЛОКАЛЬНО:

$env:Path += ";C:\Program Files\Git\usr\bin;C:\Program Files\Git\bin"
$env:NX_DAEMON="false"
cd D:\angular5\matrix\projects\element-web\apps\web
pnpm start

### Шаг 1. Собрать локальный webapp

```powershell
cd D:\angular5\matrix\projects\element-web\apps\web
$env:Path = "C:\Program Files\Git\usr\bin;C:\Program Files\Git\bin;$env:Path"
$env:NX_DAEMON = "false"
pnpm build
```

Ожидаемый результат: свежий `apps/web/webapp`.

### Шаг 2. Упаковать локальный webapp в desktop

```powershell
cd D:\angular5\matrix\projects\element-web\apps\desktop

Remove-Item .\webapp -Recurse -Force -ErrorAction SilentlyContinue
Copy-Item ..\web\webapp .\webapp -Recurse -Force

pnpm run asar-webapp
pnpm run build:64
```

### Где лежат артефакты

- Инсталлер EXE: `projects/element-web/apps/desktop/dist/squirrel-windows/Element Setup <version>.exe`
- MSI: `projects/element-web/apps/desktop/dist/Element <version>.msi`

### Если EXE-установка падает (Squirrel)

Перед повторной установкой:

```powershell
Stop-Process -Name Element -Force -ErrorAction SilentlyContinue
Remove-Item "$env:LOCALAPPDATA\element-desktop" -Recurse -Force -ErrorAction SilentlyContinue
```

После этого запустить `Element Setup <version>.exe` снова. Если проблема повторяется, устанавливать `.msi` из `dist`.

## Web: `key_storage_out_of_sync` и нерасшифрованные сообщения

Симптомы:
- В комнатах появляются `Не удалось расшифровать сообщение`.
- В `Настройки -> Шифрование` видно `Хранилище ключей не синхронизировано`.
- Кнопки `Импорт ключей` в этом состоянии нет (показываются только `Забыли ключ восстановления?` и `Введите ключ восстановления`).

Причина:
- Для состояния `key_storage_out_of_sync` интерфейс показывает специальную панель восстановления и скрывает advanced-панель шифрования, где обычно есть импорт ключей.

Быстрый рабочий сценарий:
1. На доверенном клиенте (обычно Element Desktop / exe), где сообщения читаются, сделайте экспорт E2EE-ключей.
2. На web-клиенте импортируйте файл ключей.
3. Обновите комнату/страницу и проверьте расшифровку истории.

Важно:
- Кнопка `Забыли ключ восстановления?` может запустить сброс крипто-идентичности/backup. Используйте её только если понимаете последствия.

### Локальный фикс UI (mini changelog)

Чтобы импорт был доступен даже в состоянии `key_storage_out_of_sync`, в локальной ветке добавлена кнопка `Импорт ключей` прямо в панель рассинхрона:

- Файл: `projects/element-web/apps/web/src/components/views/settings/encryption/RecoveryPanelOutOfSync.tsx`
- Изменение: добавлена secondary-кнопка с открытием `ImportE2eKeysDialog`.

Кратко по эффекту:
- Было: в `key_storage_out_of_sync` импорт недоступен из UI.
- Стало: импорт доступен сразу на экране рассинхрона, без перехода в advanced-панель.

## Windows: единый флоу сборки Element Desktop (.exe) из локальных изменений web

Ниже каноничный сценарий для этого монорепозитория.  
Используй его всегда, чтобы получить сборку в стандартную папку `apps/desktop/dist` без `dist2`.

### Что важно заранее

- Не использовать `pnpm run fetch` в `apps/desktop`, если собираешь локальные изменения web: `fetch` перезаписывает web-пакет релизным.
- Предупреждения webpack про размер ассетов (`asset size limit`) не валят сборку — это именно warning.
- Перед упаковкой закрой установленный Element Desktop, чтобы не было lock-файлов.

### Каноничные команды (PowerShell)

```powershell
# 0) Закрыть возможные процессы, которые держат файлы
Stop-Process -Name Element -Force -ErrorAction SilentlyContinue
Stop-Process -Name electron -Force -ErrorAction SilentlyContinue

# 1) Сборка web (чистый webapp, без накопления старых bundles)
cd D:\angular5\matrix\projects\element-web\apps\web
$env:Path = "C:\Program Files\Git\usr\bin;C:\Program Files\Git\bin;$env:Path"
$env:NX_DAEMON = "false"
Remove-Item .\webapp -Recurse -Force -ErrorAction SilentlyContinue
pnpm build

# 2) Упаковка webapp в desktop
cd ..\desktop
Remove-Item .\webapp -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item .\webapp.asar -Force -ErrorAction SilentlyContinue
Copy-Item ..\web\webapp .\webapp -Recurse -Force
pnpm run asar-webapp

# 3) Контроль размера asar (для MSI нужен < 2GB)
(Get-Item .\webapp.asar).Length

# 4) Сборка desktop в стандартный dist
# Вариант A: только EXE (Squirrel installer)
pnpm exec electron-builder --x64 --win squirrel

# Вариант B: EXE + MSI
# pnpm run build:64
```

### Где лежат артефакты

- EXE установщик: `D:\angular5\matrix\projects\element-web\apps\desktop\dist\squirrel-windows\Element Setup <version>.exe`
- MSI (если собирался): `D:\angular5\matrix\projects\element-web\apps\desktop\dist\Element <version>.msi`

### Если сборка упала

1. Ошибка `LGHT0263 ... webapp.asar is too large (must be < 2147483648)`:
   Причина: в `apps/web/webapp` накопились старые `bundles/*`.
   Решение: обязательно удалять `apps/web/webapp` перед `pnpm build` (это уже есть в каноничных командах выше).

2. Ошибка `cannot access ... dist\\win-unpacked\\resources\\webapp.asar (used by another process)`:
   Причина: файл заблокирован процессом (обычно Element/electron/Explorer/антивирус).
   Решение:
   - закрыть Element/electron процессы;
   - закрыть окно проводника на `dist\win-unpacked`, если открыто;
   - повторить команду сборки в тот же `dist` (без `dist2`).
