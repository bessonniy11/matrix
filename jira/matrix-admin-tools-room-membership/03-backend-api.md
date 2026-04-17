# Backend API и интеграция

## Базовый префикс
- `/admin-tools/api/v1`

## Endpoint 1: поиск пользователей
- `GET /users?query=<string>&limit=<int>`

Ответ `200`:
```json
{
  "items": [
    {
      "user_id": "@alice:matrix.ibessonniy.ru",
      "display_name": "Alice Admin",
      "email": "alice@example.com"
    }
  ]
}
```

## Endpoint 2: поиск комнат
- `GET /rooms?query=<string>&limit=<int>`

Ответ `200`:
```json
{
  "items": [
    {
      "room_id": "!abc:matrix.ibessonniy.ru",
      "name": "Проект Альфа",
      "alias": "#alpha:matrix.ibessonniy.ru",
      "member_count": 12
    }
  ]
}
```

## Endpoint 3: назначение пользователя в комнаты
- `POST /memberships/add`

Тело:
```json
{
  "user_id": "@alice:matrix.ibessonniy.ru",
  "room_ids": ["!a:matrix.ibessonniy.ru", "!b:matrix.ibessonniy.ru"]
}
```

## Endpoint 4: удаление пользователя из комнат
- `POST /memberships/remove`

Тело:
```json
{
  "user_id": "@alice:matrix.ibessonniy.ru",
  "room_ids": ["!a:matrix.ibessonniy.ru", "!b:matrix.ibessonniy.ru"],
  "reason": "manual admin action"
}
```

## Формат ответа для add/remove
Ответ `200`:
```json
{
  "request_id": "uuid",
  "results": [
    {
      "room_id": "!a:matrix.ibessonniy.ru",
      "status": "success"
    },
    {
      "room_id": "!b:matrix.ibessonniy.ru",
      "status": "failed",
      "code": "M_FORBIDDEN",
      "message": "operation denied"
    }
  ],
  "summary": {
    "total": 2,
    "success": 1,
    "failed": 1
  }
}
```

## Endpoint 5: экспорт журнала операций
- Не входит в MVP.
- Перенесен в backlog следующей итерации.

## Интеграция с Synapse
Используем `SYNAPSE_ADMIN_TOKEN`.

Добавление в комнату:
- `POST /_synapse/admin/v1/join/<room_id>`

Удаление из комнаты:
- `POST /_matrix/client/v3/rooms/<room_id>/kick` (вызов от админ-пользователя с достаточными правами в комнате).

## Технические требования
- Таймаут на одну операцию: 10s.
- Batch обработка в рамках одного запроса.
- Идемпотентность: повторный запрос не должен ломать состояние.
