# JSON-контракты API

> [!NOTE]
> Все запросы используют `Content-Type: application/json`.
> Дата и время передаются в формате ISO 8601 (UTC).

---

## 1. Client API (Backend Functions)
Предназначен для SCORM-модуля.
**Auth**: В заголовке `X-Employee-Login`.
**Base URL**: `https://functions.yandexcloud.net/<function-id>`

### 1.1. Инициализация сессии и получение списка кейсов
**POST** `/api/client/init`

Получает информацию о пользователе, создает/находит активную сессию и возвращает список назначенных кейсов.

**Request:**
```json
{
  "employee_login": "ivanov_ii",
  "meta": {
    "user_agent": "Mozilla/5.0...",
    "screen_width": 1920
  }
}
```

**Response (200 OK):**
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "IN_PROGRESS",
  "cases": [
    {
      "case_id": 105,
      "order": 1,
      "name": "Конфликт в торговом зале",
      "text": "Клиент входит в зал и сразу кричит...",
      "status": "PENDING" // PENDING | COMPLETED
    },
    {
      "case_id": 106,
      "order": 2,
      "name": "Допродажа аксессуаров",
      "text": "Вы оформили основной товар...",
      "status": "PENDING"
    }
  ]
}
```

### 1.2. Отправка ответа на кейс
**POST** `/api/client/submit_answer`

Принимает текстовый ответ сотрудника. Ставит задачу в очередь Worker-у.

**Request:**
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "case_id": 105,
  "answer_text": "Я подойду к клиенту, улыбнусь и спокойно спрошу, что случилось. Предложу воды."
}
```

**Response (200 OK):**
```json
{
  "answer_id": 4451,
  "status": "QUEUED",
  "message": "Ответ принят в обработку"
}
```

### 1.3. Получение результатов (Итоги)
**GET** `/api/client/results?session_id=...`

Вызывается в конце, после прохождения всех кейсов. Возвращает агрегированную оценку.

**Response (200 OK):**
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "is_fully_processed": true, // Если false, фронт может показать "Идет расчет..."
  "competencies": [
    {
      "competency_id": 1,
      "name": "Коммуникация",
      "level_achieved": 2, // 0, 2, 3, 5
      "feedback_text": "Вы отлично устанавливаете контакт, но забываете резюмировать.",
      "strong_points": ["Приветствие", "Активное слушание"],
      "growth_areas": ["Резюмирование договоренностей"],
      "case_details": [
        {
          "case_id": 105,
          "case_name": "Конфликт в торговом зале",
          "status": "level_confirmed", // Достигнут ли уровень в этом конкретном кейсе
          "indicators_shown": ["COMM_1_1", "COMM_1_2"]
        }
      ]
    }
  ]
}
```

---

## 2. Admin API
Предназначен для админ-панели.
**Auth**: Bearer Token или Cookie (реализуем простую Session Auth).

### 2.1. Управление конфигурацией ИИ
**POST** `/api/admin/config/ai`

**Request:**
```json
{
  "api_base_url": "https://api.openai.com/v1", // Возможность смены провайдера
  "api_key": "sk-proj-...", // Обновляется, если не null
  "model": "gpt-4o",
  "temperature": 0.0
}
```

### 2.2. CRUD Компетенций (Пример создания)
**POST** `/api/admin/competencies`

**Request:**
```json
{
  "name": "Клиентоориентированность",
  "type": "KEY",
  "description": "Умение выявлять и удовлетворять потребности...",
  "indicators": [
    {
      "code": "CLIENT_2_1",
      "level": 2,
      "text": "Задает открытые вопросы для выявления потребностей",
      "scoring_guide_0": "Не задает вопросов или задает только закрытые.",
      "scoring_guide_2": "Задает минимум 2 открытых вопроса по существу.",
      "examples_positive": "Что для вас важно при выборе?",
      "examples_negative": "Вам нужен красный или синий?"
    }
  ]
}
```

---

## 3. Worker (Internal Events)
Структура сообщения, которое API кладет в Yandex Message Queue.

### 3.1. Задание на оценку (Evaluation Task)
**Message Body:**
```json
{
  "task_type": "EVALUATE_ANSWER",
  "payload": {
    "answer_id": 4451,
    "case_id": 105,
    "answer_text": "Я подойду к клиенту...",
    "competency_ids": [1, 4] // Компетенции, которые связаны с этим кейсом
  },
  "attempt": 1
}
```

### 3.2. Результат от LLM (Internal Log)
То, что воркер получает от LLM и сохраняет в `llm_scores`.
*Ответ LLM должен строго соответствовать этой схеме.*

```json
{
  "evaluations": [
    {
      "competency_id": 1,
      "indicator_code": "CLIENT_2_1",
      "applicability": "APPLICABLE",
      "score": 2,
      "evidence": "Я подойду к клиенту... спрошу, что случилось",
      "reason": "Сотрудник проявил инициативу (подошел) и задал открытый вопрос (что случилось).",
      "confidence": 0.95
    },
    {
      "competency_id": 1,
      "indicator_code": "CLIENT_2_2",
      "applicability": "NOT_APPLICABLE",
      "score": null,
      "evidence": null,
      "reason": "В этой ситуации не требовалось оформлять возврат."
    }
  ]
}
```
