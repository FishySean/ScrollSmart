# Budget (Version 1)

No spending was recorded. The only paid service is the OpenAI API, billed to the owner of the key.

| Action | OpenAI calls (`gpt-4o-mini` by default) |
|---|---|
| Creating a card | 2, limited to 150 and 800 output tokens |
| Recording what a user did on a card | 1, limited to 150 output tokens |
| "Go Deeper" | 1, limited to 400 output tokens, to prepare the next explanation |
| Typed question | 2, each limited to 400 output tokens: the answer and the next explanation |

Opening the feed loads 4 cards: the current one and 3 in the buffer. That is 8 calls before the first swipe.
