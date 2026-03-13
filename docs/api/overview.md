# Обзор API

## Документация по REST API TaskTracker для автоматизации рабочих процессов

### 1. Аутентификация
Для доступа к API требуется токенBearer. Получите его в настройках профиля.

![.../images/api-token.png]

### 2. Создание задачи через API
Пример запроса для создания новой задачи:
1. Отправьте POST-запрос на эндпоинт `/api/tasks`.
2. Включите в тело запроса:
   - Название: ***Интеграция с внешней CRM***
   - Описание: ***Настроить обмен данными между TaskTracker и CRM-системой***
3. Укажите заголовок `Authorization: Bearer <токен>`.

Пример команды cURL:
```bash
curl -X POST "https://api.tasktracker.example.com/v1/tasks" \
  -H "Authorization: Bearer ***ваш_токен***" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "***Интеграция с внешней CRM***",
    "description": "***Настроить обмен данными между TaskTracker и CRM-системой***",
    "priority": "***high***"
  }'