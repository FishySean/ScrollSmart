# Metrics (Version 1)

| What | Value | Source |
|---|---|---|
| Topics | 25 | `backend/app/models/storage.py` |
| Cards kept ready | 2 → 3 | Commit `98f8326` |
| OpenAI calls per new card | 2 | `backend/app/agents/pipeline.py` |
| Backend tests | 6, all passing | `backend/test_models.py`, run while writing this document |

The tests cover the interest profile and topic selection. They do not cover the API, the AI output or the web app.

Not measured: card loading time, quality of the generated facts, and whether users learned more or stayed longer.
