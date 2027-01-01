# System design exercises

E-commerce system design problems, each worked from requirements to failure handling. Every exercise has numbers, table designs, the trade-offs chosen, and what happens when something breaks.

I work through each exercise with Claude as my design coach. It asks one question at a time, gives hints when I ask and explains concepts when I need it. I reason my way to the decisions, and Claude writes up most of the notes.

| # | Exercise | Main topics | Board |
|---|---|---|---|
| 1 | [Flash-sale checkout](01-flash-sale-checkout/README.md) | Inventory holds, waiting line, hot shard, outbox | [Miro](https://miro.com/app/board/uXjVEB6behk=/) |
| 2 | [Real-time inventory across four channels](02-real-time-inventory/README.md) | Row locks, oversell handling, channel sync, reconciliation | [Miro](https://miro.com/app/board/uXjVEAN3vtE=/) |

## How each exercise is worked

1. Requirements, and what must never go wrong
2. Estimates, and what they mean for the design
3. API
4. Data model
5. Architecture, traced through one request
6. Deep dive on correctness
7. Deep dive on scale
8. Failure and operations

These are practice problems. "Acme Commerce" is a made-up platform, and numbers marked as assumptions are not measurements from a real system.
