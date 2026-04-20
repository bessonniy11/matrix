# Tasks: Element Web/Desktop - media compression parity с Android

## Этап 0. Аудит текущей реализации
- [ ] T0.1 Зафиксировать текущий pipeline отправки медиа в `ContentMessages.ts`.
- [ ] T0.2 Определить точки интеграции image/video pre-processing до upload/encrypt.
- [ ] T0.3 Согласовать fallback-сценарии при ошибках компрессии.

## Этап 1. Сжатие изображений
- [ ] T1.1 Реализовать модуль image pre-processing (resize + quality + orientation).
- [ ] T1.2 Реализовать очистку EXIF/GPS метаданных для изображений.
- [ ] T1.3 Добавить bypass для неподходящих mime-типов (`gif/webp/svg` и др.).
- [ ] T1.4 Интегрировать обработку в upload pipeline.

## Этап 2. Сжатие видео
- [ ] T2.1 Реализовать стратегию video pre-processing с preset (`LOW/STANDARD/HIGH`).
- [ ] T2.2 Интегрировать видео-компрессию в upload pipeline.
- [ ] T2.3 Реализовать fallback при ошибке компрессии без блокировки отправки.

## Этап 3. Настройки и UX
- [ ] T3.1 Добавить/подключить настройку `compressImages`.
- [ ] T3.2 Добавить/подключить настройку `videoCompressionPreset`.
- [ ] T3.3 Обеспечить применение настроек без регрессий в существующем UX.

## Этап 4. Тестирование и приемка
- [ ] T4.1 Unit-тесты для image pre-processing.
- [ ] T4.2 Unit/интеграционные тесты для video pre-processing и fallback.
- [ ] T4.3 Smoke в web (dev/prod).
- [ ] T4.4 Smoke в desktop на Windows.
- [ ] T4.5 Smoke в desktop на macOS.
- [ ] T4.6 Проверка E2EE сценариев отправки медиа.

## Этап 5. Документация и rollout
- [ ] T5.1 Обновить внутреннюю документацию по новым настройкам и ограничениям.
- [ ] T5.2 Зафиксировать итоговый rollout-порядок (image first, video second при необходимости).

## Future (отдельно, не в рамках текущей реализации)
- [ ] F1 Провести аудит iOS на предмет существующего сжатия медиа.
- [ ] F2 Если на iOS сжатия нет - создать отдельную задачу на parity.
