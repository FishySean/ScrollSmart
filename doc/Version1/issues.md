# Issues (Version 1)

## Solved in this version

### Waiting for each card

- **Problem:** each card needs AI calls, so loading one per swipe interrupts the scrolling.
- **Solution:** `useFeed.ts` loads cards in the background (`831603f`). The buffer was later raised from 2 to 3 cards (`98f8326`).
- **Tradeoff:** cards already in the buffer do not reflect the user's latest actions, and unread cards still cost money.

### Waiting after "Go Deeper"

- **Problem:** the deeper explanation needed another AI call after the click.
- **Solution:** one AI call now returns both the card and its first deeper explanation (`831603f`).
- **Tradeoff:** the explanation is paid for even if nobody opens it.

### A repetitive feed

- **Problem:** showing only the strongest interests would repeat the same topics.
- **Solution:** 80% of cards come from the stronger half of topics, and 20% from the rest.
- **Tradeoff:** some cards will be less relevant.

### A hidden recommendation system

- **Problem:** users could not see how their actions changed the feed while scrolling.
- **Solution:** a live profile panel beside the feed (`ed438ec`).

## Open

| Issue | Effect |
|---|---|
| Data is only in memory | Users must register again after a backend restart |
| No login | Anyone with a user id can read that profile |
| Facts are not checked | The AI can write something false |
| Every recorded action also creates a user description that is not used | One unnecessary OpenAI call per card viewed |
| `OPENAI_MODEL` changes only Agent 2 | Agent 1 always uses `gpt-4o-mini` |
| Few tests | The API and web app must be checked by hand |
