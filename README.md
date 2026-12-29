# ScrollSmart

ScrollSmart is a TikTok-style feed that teaches instead of distracts. Users scroll through short, AI-written knowledge cards, and the feed learns what interests them from what they like, skip and ask about. It is for people who want to replace some of their doomscrolling with learning, and was built as a hackathon project.

## Architecture

```mermaid
flowchart LR
    U[User] --> W["Next.js app<br/>keeps 3 cards ready"]
    W -->|request a card| A["FastAPI"]
    A --> A2["Agent 2: analyst<br/>picks topic, describes user"]
    A2 --> A1["Agent 1: writer<br/>card and deeper explanation"]
    A1 --> W
    W -->|"likes, skips, time, questions"| A
    A --> P[("Interest profile<br/>in memory")]
    P --> A2
```

Two AI roles with separate prompts share the work: one studies the user, the other writes. Details: [doc/Version1/architecture.md](doc/Version1/architecture.md)

## Key solved issues

- **Waiting for AI on every swipe breaks the scrolling** → the app keeps 3 cards ready ahead of the user. ([details](doc/Version1/issues.md#waiting-for-each-card))
- **"Go Deeper" needed another wait** → each card is created together with its first deeper explanation. ([details](doc/Version1/issues.md#waiting-after-go-deeper))
- **A feed that only follows interests becomes repetitive** → 80% of cards come from stronger interests and 20% explore others. ([details](doc/Version1/issues.md#a-repetitive-feed))
- **Users could not see what the feed had learned** → a live panel shows their interest profile. ([details](doc/Version1/issues.md#a-hidden-recommendation-system))

## Metrics

| What | Value |
|---|---|
| Topics | 25 |
| Cards kept ready | 3 (raised from 2) |
| Backend tests | 6, all passing |

Loading times and learning results were not measured. See [metrics](doc/Version1/metrics.md).

## Documentation

Latest version: [doc/Version1/](doc/Version1/)

[Architecture](doc/Version1/architecture.md) · [Tech stack](doc/Version1/tech_stack.md) · [Metrics](doc/Version1/metrics.md) · [Issues](doc/Version1/issues.md) · [To do](doc/Version1/to_do.md) · [Budget](doc/Version1/budget.md)

The [original README](doc/Version1/notes/original_readme.md) has more setup detail and troubleshooting.

## Quick start

You need Node.js 18 or later, Python 3.11 or later, and an OpenAI API key.

```bash
# Backend, first time only
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # then add your OPENAI_API_KEY

# Frontend, first time only
cd ../frontend
npm install
cp .env.local.example .env.local

# Start both
cd ..
bash start.sh                     # Windows: start.ps1
```

Open <http://localhost:3000>.

## Contributions

Built by Shaoheng Fan, Weihan Liu and Zhaokang Qu. See [doc/contributions.md](doc/contributions.md).
