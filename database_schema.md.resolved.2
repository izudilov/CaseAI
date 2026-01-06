# Схема базы данных (PostgreSQL)

## Обзор архитектуры
База данных спроектирована для поддержки мульти-компетентностных кейсов и версионирования контента.
Все таблицы используют `snake_case`.

### Легенда
*   **PK**: Primary Key
*   **FK**: Foreign Key
*   **JSONB**: Хранение слабоструктурированных данных (настройки, логи)

## ER-Диаграмма

```mermaid
erDiagram
    %% --- СПРАВОЧНИКИ И КОНТЕНТ ---

    COMPETENCY ||--|{ INDICATOR : "содержит"
    COMPETENCY {
        int competency_id PK
        string name
        string type "KEY/SUPPORT"
        text description
        boolean active
        int version "Версия контента"
    }

    INDICATOR {
        string indicator_code PK "Уникальный код, например COMM_1_2"
        int competency_id FK
        int level "0, 2, 3, 5"
        text text "Текст индикатора"
        text scoring_guide_0 "Описание поведения на 0"
        text scoring_guide_1 "Описание поведения на 1"
        text scoring_guide_2 "Описание поведения на 2"
        text examples_positive
        text examples_partial
        text examples_negative
        boolean active
        int version
    }

    CASE ||--|{ CASE_COMPETENCY : "проверяет"
    CASE {
        int case_id PK
        string name
        text text "Текст ситуации"
        boolean active
        int version
    }

    COMPETENCY ||--|{ CASE_COMPETENCY : "проверяется в"
    CASE_COMPETENCY {
        int case_id FK
        int competency_id FK
    }

    %% --- ПРОЦЕСС ТЕСТИРОВАНИЯ ---

    SESSION ||--|{ ANSWER : "содержит"
    SESSION {
        uuid session_id PK
        string employee_login "Login из SCORM"
        timestamp started_at
        timestamp completed_at
        string status "IN_PROGRESS, COMPLETED"
        jsonb meta "Browser info, scorm data"
    }

    ANSWER ||--|{ LLM_SCORE : "оценен"
    ANSWER {
        int answer_id PK
        uuid session_id FK
        int case_id FK
        text answer_text "Ответ сотрудника"
        timestamp created_at
        string status "PENDING, PROCESSED, ERROR, NEEDS_REVIEW"
        int retry_count
    }

    %% --- РЕЗУЛЬТАТЫ ---

    LLM_SCORE {
        bigint score_id PK
        int answer_id FK
        int competency_id FK
        string indicator_code FK
        string applicability "APPLICABLE / NOT_APPLICABLE"
        int score "0, 1, 2, NULL"
        text evidence "Цитата из ответа"
        text reason "Обоснование"
        float confidence
        string model_version "gpt-4o..."
        string prompt_version_id
    }

    %% --- СИСТЕМНЫЕ ---

    SYSTEM_CONFIG {
        string key PK
        string value
        jsonb settings "Включая api_base_url"
    }
    
    APPEAL {
        int appeal_id PK
        int answer_id FK
        string status "OPEN, RESOLVED"
        text employee_comment
        text admin_resolution
    }

    ANSWER ||--o| APPEAL : "может иметь"
```

## Детальное описание таблиц

### 1. Блок Контента (Content)

#### `competencies`
Таблица компетенций.
*   `version`: Инкрементируется при значимых изменениях текста. При изменении создается новая запись или (проще для начала) обновляется текущая, а история хранится в audit log. *Для MVP предлагаю пока просто обновлять поля inplace, если не требуется строгая историчность "как это выглядело год назад".*

#### `indicators`
Индикаторы поведения.
*   `indicator_code`: Строковый ключ (Natural Key), например `SALES_L2_1`. Удобнее для LLM и отладки, чем числовой ID.
*   `scoring_guide_*`: Описания, которые идут в промпт для LLM, чтобы она понимала разницу между 0, 1 и 2 баллами.

#### `cases`
Описание ситуаций (кейсов).
*   `text`: Сама фабула кейса.

#### `case_competencies` (Junction Table)
**Критически важная таблица**. Связывает кейс с N компетенциями.
*   Если запись существует `(case_id=X, competency_id=Y)`, значит при обработке кейса X мы должны загрузить рубрику компетенции Y и попросить LLM оценить ответ по ней.

### 2. Блок Процесса (Process)

#### `sessions`
Сессия прохождения теста сотрудником.
*   Создается при входе в SCORM.
*   `employee_login`: Основной идентификатор пользователя.

#### `answers`
Ответ пользователя на конкретный кейс.
*   `status`:
    *   `PENDING`: Ответ получен, отправлен в очередь.
    *   `PROCESSED`: Успешно оценен LLM.
    *   `ERROR`: Ошибка обработки (например, OpenAI timeout).
    *   `NEEDS_REVIEW`: Валидация не прошла (LLM вернула бред или низкий confidence), нужен человек.
*   `retry_count`: Счетчик попыток автоматической обработки.

### 3. Блок Результатов (Scoring)

#### `llm_scores`
Атомарная единица оценки: "Ответ на кейс X по индикатору Y".
*   `applicability`: Важнейшее поле. Если `NOT_APPLICABLE`, то `score` должен быть NULL, и этот индикатор не идет в знаменатель формулы расчета.
*   `evidence`: Цитата. Без неё оценка не валидна.

### 4. Апелляции и Админка

#### `appeals`
Таблица для хранения запросов на ручной пересмотр.
*   Создается, если сотрудник нажал "Не согласен" (после этапа авто-пояснения).

#### `system_config`
Хранилище настроек, изменяемых в реальном времени.
*   `openai_api_key`: Зашифрованное или просто скрытое значение.
*   `api_base_url`: URL для API запросов (например, `https://api.openai.com/v1` или прокси). Позволяет менять провайдера ИИ.
*   `current_model`: `gpt-4o` или `gpt-4o-mini`.
*   `system_prompt_template`: Шаблон промпта.

---

## Важные замечания по реализации
1.  **JSON в PostgreSQL**: Используем `jsonb` для хранения логов запросов к LLM (в отдельной таблице `llm_logs`, на схеме упрощено), чтобы можно было анализировать "сырые" ответы JSON от OpenAI.
2.  **Индексы**: Обязательно индексы на `session_id`, `employee_login` и `created_at` для выборки истории.
