# Architecture (Version 1)

## Parts

| Part | Role |
|---|---|
| `frontend/app/` | Pages: onboarding, feed and profile |
| `frontend/hooks/useFeed.ts` | Keeps the next 3 cards loaded |
| `frontend/components/` | Card, chat, feed and profile panel |
| `backend/app/api/routes.py` | API endpoints |
| `backend/app/agents/agent2_analyst.py` | Updates interests, picks topics, describes the user |
| `backend/app/agents/agent1_content.py` | Writes cards and answers questions |
| `backend/app/models/` | Interest profile, topic selection and data formats |

## Creating a card

```mermaid
sequenceDiagram
    participant App as Next.js app
    participant API as FastAPI
    participant A2 as Agent 2 (analyst)
    participant A1 as Agent 1 (writer)
    App->>API: POST /api/feed/next
    API->>A2: choose a topic
    A2->>A2: 80% strong interests, 20% others
    A2->>A2: OpenAI call: describe the user
    A2->>A1: topic and description
    A1->>A1: OpenAI call: card and deeper explanation
    A1-->>App: card
```

The topic is chosen by ordinary code, not by the AI model. The agents do not share prompts or conversation history.

## Learning interests

All 25 topics have a weight. The topics chosen at sign-up start at 0.15 and the others at 0.10. When the user leaves a card, its topic changes by:

| Action | Change |
|---|---|
| Like | +0.15 |
| Dislike | −0.10 |
| Go Deeper | +0.20 |
| Each chat message | +0.05, up to +0.30 |
| 30 seconds or more on the card | +0.10 |

Weights stay between 0.05 and 1.0. If the average rises above 0.6, all are scaled down.

## API

| Endpoint | Purpose |
|---|---|
| `POST /api/register` | Create a user with at least 3 topics |
| `POST /api/feed/next` | Create the next card |
| `POST /api/feed/engage` | Record what the user did |
| `POST /api/chat/message` | Continue the chat on a card |
| `GET /api/profile/{user_id}` | Get the interest profile |

Users are kept in a Python dictionary, so data is lost when the backend restarts.
