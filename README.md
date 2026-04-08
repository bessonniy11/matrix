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

### Как обновить сабмодули до удаленных веток

```powershell
git submodule update --remote --recursive
git status
```

После обновления нужно закоммитить новые gitlink-указатели в родительском репозитории:

```powershell
git add .gitmodules projects/element-desktop projects/element-ios projects/element-android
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
- Если CI использует этот репозиторий: обязательно включи шаг `git submodule update --init --recursive`.