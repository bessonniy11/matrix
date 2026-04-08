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

Клиент в Play называется **Element X**, а в этом репозитории **gplay debug** часто выставляет имя вроде **Element Classic - dbg** (`resValue` для `app_name` в `vector-app/build.gradle`). Соответствие ветки именно **Play-сборке** нужно смотреть по **product flavor**, подписи и ветке upstream; это отдельно от схемы со `targetAbi`.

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