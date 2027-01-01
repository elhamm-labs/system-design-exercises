# Real-time inventory across four channels

[Miro board](https://miro.com/app/board/uXjVEAN3vtE=/) · [All exercises](../README.md)

## The problem

A merchant on Acme Commerce sells the same products in four places: their online store, a physical shop, Amazon and Instagram. Design the system that keeps the stock count right everywhere, in near real time, without overselling. Practice numbers: 5 million shops, 1 billion stock records (one per product and location) and 20,000 stock changes per second at peak.

## The design in short

- One central count per product and location lives in MySQL. Every sale, from any channel, ends up there.
- Count, order and outgoing event are saved in one transaction, so a crash can't lose one of them.
- A row lock makes two buyers of the last unit take turns.
- Workers tell Amazon and Instagram "the count is now N" in the background. The till never waits for them.
- Amazon sells from its own copy, so a rare oversell is possible. The count goes to -1, the merchant is alerted, and one order is cancelled and refunded.

## 1. Requirements

**Assumptions**

- A merchant can have several physical shops. Each location has its own count.
- Online, Instagram and Amazon orders all ship from one location that the merchant chooses, so they share its stock.
- Stock in Amazon's warehouse is out of scope.
- Online store, till and Instagram sales end at our database. Instagram sends its buyers to the online store. Only Amazon sells from a copy we can't check.

**What it must do**

1. A sale on any channel reduces the central count.
2. At "Buy", check the true stock, not the number on the page.
3. When stock changes, send the new count to the other channels.
4. Tell Amazon the stock minus a small safety buffer: sales per minute × delay in minutes, plus a little extra.
5. Detect an oversell, tell the merchant, cancel and refund.
6. If a shop loses its internet, keep selling and send the sales later.

**How well** (practice assumptions)

| Quality | Target |
|---|---|
| Speed | 99% of sales show on the other channels within 30 seconds. Our part is 5 seconds |
| Availability | The stock check at "Buy" works 99.99% of the time, about 4.3 minutes down per month |
| Load | 20,000 stock changes per second at peak |

**What must never go wrong:** the central count. Every sale changes it exactly once: never lost, never counted twice. A few cancelled and refunded Amazon orders are acceptable.

## 2. Estimates

| What | Calculation | Result |
|---|---|---|
| Updates sent out | 20,000 × 2 outside copies (Amazon, Instagram) | 40,000 per second at peak |
| Storage | 1 billion records × 100 bytes | 100 GB |
| MySQL servers, minimum | 20,000 / 5,000 changes per server (assumed) | 4 |
| MySQL servers, chosen | 20,000 / 7 | 7, at about 2,900 per second each |

**So this means:**

- Size isn't the problem. 100 GB fits on one server.
- Writes decide the number of servers: 7, sharded by `shop_id`. The headroom is for servers with busier shops.
- One sale causes two outgoing updates. The sale completes first, and the updates are sent afterwards.

## 3. API

| Step | Request | Response |
|---|---|---|
| The till reports a sale | `POST /orders` with checkoutId (created by the till), locationId, items (variantId, quantity, price) | `201` orderId |
| The merchant cancels an oversold order | `POST /orders/{orderId}/cancel` | `200` orderId |

The first call carries the till's authorization, the second the merchant's.

**A sale on Amazon** arrives in Amazon's own format. Its order news goes into a message broker, which keeps it safe even when we are down. A worker translates it and calls the same `POST /orders`, with Amazon's order ID in place of the checkoutId.

**The same sale arrives twice.** We save the sale, but the connection drops before the till hears back, so it sends the sale again. We recognise the checkoutId, leave the count alone and return the same `201`. An error would make the till retry forever.

**The count is already 0.** One T-shirt is left, and the shop is offline.

| Step | Count |
|---|---|
| Alice pays cash and takes the T-shirt. The till can't tell us yet | 1 |
| Ben buys the same T-shirt online | 0 |
| The shop reconnects and sends Alice's sale. We accept it, because the T-shirt has already left the shelf | -1 |
| The merchant is alerted. The system suggests the newest unshipped order (Ben's), and the merchant cancels and refunds it | 0 |

Customers see "Sold out" from the moment the count reaches 0.

**Cancelling** is one transaction: cancel the order, add 1 to the count, and save "order cancelled" in the outbox, which starts the refund. Cancelling again changes nothing and returns `200`.

## 4. Data model

**MySQL, sharded by `shop_id`.**

| Table | Columns | Notes |
|---|---|---|
| `stock` | shop_id, variant_id, location, quantity, price, version | Primary key: shop_id + variant_id + location. The version goes up by 1 on every change |
| `order` | order_id, shop_id (indexed), checkout_id, sold_through, location, status | One row per purchase, from any channel |
| `order_item` | order_id, variant_id, quantity, sold_price | One row per product in the order |
| `outbox` | shop_id, event, order_id, variant_id, location, count, version, status | Events waiting to be sent. The count is the new count after the change |
| `channel_listing` | shop_id, channel, channel_sku, variant_id, ships_from | Translates a channel's product name into ours |
| `hold`, `payment` | as in [Flash-sale checkout](../01-flash-sale-checkout/README.md) | Only for our own checkout |
| `stock_history` | change, reason, who, when | Added after comparing with published designs, see the end of this page |

**Why not keep the count in Redis?** The count, the order and the event must be saved in one transaction, so they live in the same database. With the count in Redis, a crash between the two writes would leave them disagreeing. We don't need Redis's speed either, because 7 MySQL servers cover the peak.

**Holds are not sent to Amazon**, to keep the design simple. If Ben is paying online and someone on Amazon buys the last unit, whoever pays first wins and the other is refunded. This only matters for the last few units, and the buffer usually covers it.

## 5. Architecture

```mermaid
flowchart LR
    I["Instagram"] --> B["Buyer's browser"]
    B --> CDN["CDN"]
    CDN --> C["Checkout server"]
    T["Till"] --> C
    A["Amazon<br/>order news"] --> Q1["Broker"]
    Q1 --> OW["Order worker<br/>translates to POST /orders"]
    OW --> C
    C --> DB[("MySQL<br/>7 servers by shop_id<br/>holds the outbox")]
    DB --> R["Outbox worker"]
    R --> Q2["Broker"]
    Q2 --> AW["Amazon worker<br/>subtracts the buffer"]
    Q2 --> IW["Instagram worker"]
    AW --> AA["Amazon's API"]
    IW --> MA["Meta's API"]
```

**One sale, end to end**

1. Alice buys a T-shirt at the till. The checkout server saves the count, the order and the event in one transaction. Alice is done.
2. In the background, the outbox worker moves the event to the broker.
3. Each channel's worker gets its own copy and calls that channel's API. If Instagram is down, only the Instagram worker waits, and Amazon still gets its update.

## 6. Deep dive: correctness

| What could make the central count wrong | What protects it |
|---|---|
| The same sale arrives twice | The checkoutId recognises it |
| An offline sale arrives late | Accept it, go to -1, alert the merchant, cancel one order |
| A crash halfway | Count, order and event are in one transaction: all or none |
| Two people buy at the same moment | A row lock, see below |

**The race condition (lost update).** One T-shirt is left. Ben reads the count: 1. Cara reads it a moment later: also 1. Both set it to 0 and save an order. Nothing shows an error, but 2 T-shirts were sold and there was only 1. A transaction alone doesn't stop this, because both can read before either one writes.

**The fix: lock the row while reading it**, with [`SELECT ... FOR UPDATE`](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html).

1. Ben reads 1 and locks the row. Cara's read waits in MySQL.
2. Ben sets 0 and commits, which releases the lock.
3. Cara's read returns 0. She sees "Sold out", and no order is saved.

If Ben's transaction gets stuck, Cara's wait ends with an error after [`innodb_lock_wait_timeout`](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_lock_wait_timeout). The default is 50 seconds, and we would set a few seconds.

**The price of the lock.** If a sale locks the row for 5 ms (assumed), one product at one location can sell 1,000 / 5 = 200 times per second. A normal shop on a sale day sells about 6 T-shirts per *minute*, so one count row is enough. A flash sale with 500 buyers per second is too much for one row. There we use one row per unit, and `SKIP LOCKED` takes the next free one.

**Two people cancel the same order at once.** The count is -1, and the merchant and a colleague both cancel Ben's order. Without a lock, both read "confirmed" and both add 1, so the count ends at 1 with an empty shelf. With a lock on the order row, the second one waits, reads "cancelled" and changes nothing.

## 7. Deep dive: channel sync

**Our count is 6, but Amazon still shows 8. What happened on the way?**

| Possible cause | What protects us |
|---|---|
| The event was never saved | Can't happen: it is in the same transaction as the count |
| The outbox worker crashed | The event is still "waiting", so it is sent again |
| The message to Amazon was lost | The Amazon worker retries it |
| An old message was waiting for a retry | The version shows that a newer one exists, so it is skipped |
| A bug, or an old message that lands after a newer one | Reconciliation, see below |

**Say "the count is now 8", not "reduce by 1".** Then a repeated message does no harm.

**Why a version?** Alice's sale makes the count 8 (version 41), and Dan's makes it 7 (version 42). Alice's message fails and Dan's arrives. Before retrying Alice's, the worker sees version 42 and skips it. Keeping the lower number would not work, because a return or a delivery correctly raises the count.

**A channel is slow or down.**

- *The receiver is the problem*, for example Amazon is down for 20 minutes: keep the event and retry after 1, 2, 4, 8 seconds and so on, plus some randomness, so we don't flood Amazon when it comes back.
- *The message is the problem*, for example a wrong product ID: retrying never helps. Move it to a dead-letter queue and alert a person.

**The safety net: reconciliation.** A background worker compares Amazon's number with ours and corrects it, whatever the cause was. Events make the sync fast, and reconciliation makes it right in the end. With 100 million Amazon listings (assumed), checking everything every hour would take about 28,000 checks per second, so we choose:

- **Products that reach 0** are checked straight away. If Amazon still shows 1, a buyer gets nothing.
- **Hot products** repair themselves, because the next sale sends a fresh count.
- **Everything else** is checked once a day, about 1,200 checks per second.

## 8. Failure and operations

**What breaks first with 10 times the sales?** MySQL. 200,000 changes per second on 7 servers is about 29,000 each, and a server takes about 5,000.

- Use 70 servers, and add them before the rush, because moving shops takes time.
- More servers don't help one very hot product, because its single row still allows only 200 sales per second. For a flash sale, use one row per unit.

**What degrades when a MySQL server dies?** Only the shops on that server notice, about 1 in 7. Their tills keep selling offline, and their online stores stop until a replica takes over. Each server has one or two replicas, and a replica confirms each sale before we say "saved", so the count loses nothing.

**What to alert on**

| Number | Act when | What to do |
|---|---|---|
| MySQL response time, p99 | Above 3 times normal | Find the slow server and switch to its replica |
| Checkout errors, as [burn rate](https://sre.google/workbook/alerting-on-slos/) | The 99.99% error budget is used 14.4 times too fast over 1 hour, or 6 times over 6 hours | Check what changed, and undo it |
| Age of the oldest message in the broker | Above 5 seconds for a few minutes | Check the channel workers, and whether Amazon is down |

The age is better than the number of waiting messages. 6,000 waiting messages are 0.3 seconds of work at 20,000 per second, but 30 seconds at 200 per second.

**On call, in this order:** How bad is it? What changed? How do I stop the harm? Only then: why did it happen?

**How to load test**

- Run the checkout server, MySQL and the broker for real, with test shops.
- Fake the tills, Amazon and Meta, including their real delays. No real listing is changed.
- Raise the load in steps to 20,000 stock changes per second and check that everything is fine there. Then go to 2 or 3 times that, to find the point where response times suddenly climb.

## Compared with published designs

- **The same:** the [outbox pattern](https://microservices.io/patterns/data/transactional-outbox), including its warning that a message can be sent twice.
- **To add: a stock history.** A merchant had 10 T-shirts and sold 4, but the system says 1. An employee threw away 5 damaged ones and changed the count by hand. The `stock` row can't explain that. So every change (sale, cancel, delivery, damage) also adds one line with how many, why, who and when, in the same transaction. Lines are never changed or deleted. 10 - 4 - 5 = 1, so the history also proves the count. [Salesforce's inventory design](https://engineering.salesforce.com/event-sourcing-for-an-inventory-availability-solution-3cc0daf5a742) goes further: the history is the main record, and the count is calculated from it.
- **To add: watch database connections.** They can run out before the CPU is busy.
