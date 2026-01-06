# Implementation Plan - System Settings & AI Prompt

## Goal Description
Implement a "System Settings" section in the Admin Panel to allow configuring critical system parameters at runtime without redeployment.
Key settings: `OPENAI_API_KEY`, `SYSTEM_PROMPT`, and potentially database connection strings (though changing DB str at runtime is risky).
Ensure the **Worker** reads these settings from the database dynamically.

## User Review Required
> [!IMPORTANT]
> Changing `SYSTEM_PROMPT` will logically affect **new** assessments. Old assessments already processed will remain as is (unless re-processed).
> Changing `OPENAI_API_KEY` takes effect immediately for the next worker run.

## Proposed Changes

### Backend - Admin API
#### [MODIFY] [internal/api_admin/main.py](file:///C:/Users/izudi/.gemini/antigravity/scratch/scorm-llm-assessment/backend/functions/api_admin/main.py)
- Add `handle_get_config(db)`: Returns list of known config keys.
- Add `handle_update_config(body, db)`: Updates or creates config keys.

### Backend - Worker
#### [MODIFY] [backend/functions/worker/main.py](file:///C:/Users/izudi/.gemini/antigravity/scratch/scorm-llm-assessment/backend/functions/worker/main.py)
- Refactor initialization to fetch `SYSTEM_PROMPT` and `API_KEY` from `SystemConfig` table before processing.
- Fallback to Environment Variables if DB config is missing.

### Frontend - Admin Panel
#### [MODIFY] [frontend/admin.html](file:///C:/Users/izudi/.gemini/antigravity/scratch/scorm-llm-assessment/frontend/admin.html)
- Add "Settings" tab.
- Add TextArea for `SYSTEM_PROMPT`.
- Add Input for `OPENAI_API_KEY`.
- Add "Save" button.

#### [MODIFY] [frontend/assets/js/admin.js](file:///C:/Users/izudi/.gemini/antigravity/scratch/scorm-llm-assessment/frontend/assets/js/admin.js)
- Fetch current settings on tab load.
- Handle save logic.

## Verification Plan
### Manual Verification
1.  Open Admin Panel -> Settings.
2.  Change `SYSTEM_PROMPT` text (e.g., add a specific keyword).
3.  Run a test assessment (using `test_worker.py` or similar).
4.  Verify in logs/results that the new prompt was used.
