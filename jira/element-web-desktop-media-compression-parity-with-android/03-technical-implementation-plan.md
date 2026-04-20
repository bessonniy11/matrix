# Технический план реализации

## 1) Аудит текущего upload pipeline
- Точки входа для отправки медиа:
- `projects/element-web/apps/web/src/ContentMessages.ts`
- связанные утилиты thumbnail/image-media.
- Зафиксировать текущую последовательность:
- сбор метаданных;
- возможная генерация thumbnail;
- upload исходного файла;
- шифрование (для E2EE) в `uploadFile`.

## 2) Внедрение image pre-processing
- Добавить отдельный модуль предобработки изображений (например, `src/utils/media-processing/`):
- resize до референсного разрешения;
- компрессия с контролем качества;
- нормализация ориентации;
- очистка EXIF/GPS метаданных.
- Интегрировать модуль в `sendContentToRoom` до вызова `uploadFile`.
- Для неподходящих mime-типов оставить bypass.

## 3) Внедрение video pre-processing
- Добавить модуль/адаптер для компрессии видео с поддержкой preset (`LOW/STANDARD/HIGH`).
- Встроить шаг компрессии до upload.
- Реализовать безопасный fallback при ошибке компрессии:
- вариант A: отправка исходного видео;
- вариант B: отправка как `m.file` (если это согласовано с текущим UX/Matrix-потоком).
- Финальный выбор варианта зафиксировать перед реализацией.

## 4) Настройки пользователя
- Использовать существующую инфраструктуру настроек в `element-web` для хранения:
- `compressImages: boolean`;
- `videoCompressionPreset: LOW|STANDARD|HIGH`.
- Привязать UI настроек (advanced/media) к фактическому pipeline отправки.

## 5) Тестирование
- Unit:
- image pre-processing (типы, размеры, EXIF, ошибки);
- video preset mapping;
- fallback-сценарии.
- Интеграционные smoke:
- web dev-сборка;
- desktop сборка (Windows/macOS);
- E2EE и не-E2EE комнаты.

## 6) Rollout-подход
- Включать поэтапно:
- сначала image optimization;
- затем video optimization после стабилизации.
- При необходимости закрыть video-часть feature flag-ом до полного подтверждения стабильности.
