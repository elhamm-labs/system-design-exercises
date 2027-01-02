# Flash-sale checkout

[Miro board](https://miro.com/app/board/uXjVEB6behk=/) · [All exercises](../README.md)

## The problem

A creator announces a drop on their Acme Commerce store: 10,000 units of one product at 12:00 ET. About 1 million buyers arrive in the first minute. Design the system from storefront to order confirmation. There must be no overselling, access must be fair, and the other 5 million shops on the platform must not notice.

## The design in short

- The product page comes from a CDN, so browsing never reaches the database.
- A waiting line absorbs the crowd and admits at most 500 buyers per second, and never more people than there are free units.
- Starting checkout holds a unit for 5 minutes.
- When payment succeeds, one transaction creates the order, reduces the stock and deletes the hold.
- An outbox makes sure the email and warehouse workers always hear about the order.

## 1. Requirements

**What it must do**

1. A buyer sees the product details and whether it is available.
2. Everyone waiting before 12:00 gets one random place in line. Later arrivals join behind, in order. Buyers are admitted in batches.
3. Starting checkout holds the units for 5 minutes. Adding to cart does not.
4. When payment succeeds, stock goes down. When a hold expires, its units are released.
5. The buyer gets an order confirmation.

**How well** (practice assumptions)

- **Load:** 1M buyers arrive in the first minute.
- **Fairness:** at most 2 units per customer, matched on account, card and address.
- **Other shops:** p50, p95 and p99 response times stay within 10% of normal, with no rise in error rate.
- **Speed:** product page p95 under 500 ms.
- **Availability:** checkout succeeds for 99.9% of admitted buyers, not counting declined cards.

**What must never go wrong:** selling more than 10,000 units. Underselling matters too, so no units may stay stuck in abandoned checkouts.

## 2. Estimates

Every buyer makes 4 requests on arrival: load the page, load the product data, check availability and join the line.

- **Average arrivals:** 1,000,000 / 60 = about 16,700 buyers per second
- **Peak arrivals:** × 5 (assumed peak factor) = about 83,500 buyers per second
- **Peak requests:** × 4 requests each (assumed) = about 334,000 per second
- **Reads** (page, product data, availability): 3/4 = about 250,000 per second
- **Writes** (join the line): 1/4 = about 83,500 per second
- **Orders:** at most 10,000 in total, limited by stock

**So this means:**

- All 250,000 reads per second hit one product, which is a hot key. A cached copy refreshed every second cuts that to about 1 database read per second per copy.
- The cached count is only for display and may be 1 second old. The database decides who gets a unit when the hold is placed, so an old count on the page can't cause overselling.
- Almost everyone in line leaves without a unit, because 1 million buyers want 10,000 units. The line must absorb the crowd so that checkout sees a small, steady flow.

## 3. API

**1. Join the line**

`POST /drops/{dropId}/line`

- `201`: ticketId, status = waiting

**2. Is it my turn?** (polling)

`GET /drops/{dropId}/line/{ticketId}`

- `200` waiting: peopleAhead, askAgainInSeconds
- `200` admitted: checkoutPass, passExpiresAt

**3. Start checkout**, which places the hold

`POST /checkouts` with items (productId, quantity)

- `201`: checkoutId, status = held, holdExpiresAt
- `409`: not_available, mayReturn

`409` means no unit is free right now, for either reason, held or sold. `mayReturn` then tells you which.

**4. Pay**

`POST /checkouts/{checkoutId}/payments` with cardToken

- `201` succeeded: paymentId
- `402` declined: may retry while held
- `202` pending: poll `GET /checkouts/{checkoutId}`

**Rules for all calls**

- Every request carries a login token, and every `POST` carries an `Idempotency-Key`.
- Starting checkout also needs the `Checkout-Pass` handed out by the line.
- There is one ticket per customer per drop, and one successful payment per checkout.
- The raw card number never reaches this system, only a token from the payment provider.

## 4. Data model

**MySQL, sharded by `shop_id`.** Every table below also has a `shop_id`.

- **`product_variant`**: id, attributes, price
- **`stock`**: id, variant_id (indexed), quantity
- **`hold`**: id, variant_id, checkout_id, expires_at
- **`checkout`**: id, account_id, status
- **`payment`**: id, checkout_id (indexed), payment_intent_id (unique), status, amount
- **`order`**: id, account_id, checkout_id (unique)
- **`order_item`**: order_id, variant_id, quantity, price_paid
- **`outbox`**: id, event, order_id, published_at

**The `hold` table is what prevents overselling.** It has one row per unit, so 10,000 rows. A row is free when `checkout_id` is empty or `expires_at` has passed.

- The row lock, taken with [`SKIP LOCKED`](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html), stops two buyers from picking the same row at the same instant.
- The fields protect the 5 minutes while the buyer pays.
- An expired row is taken over by the next buyer. A cleanup job releases the rest.

**The waiting line has its own in-memory store**, for example Redis, holding `line_ticket`: ticket_id, drop_id, account_id, place, status. It is separate because about 83,500 joins per second must not reach the orders database.

**Why `shop_id` and not `customer_id`?** Creating the order, deleting the hold and reducing the stock must happen in one transaction. Sharding by `shop_id` keeps all three on one server. With `customer_id`, a crash between two servers could cause an oversell.

## 5. Architecture

```mermaid
flowchart TD
    B["Buyer's browser"] --> CDN["CDN<br/>cached page and product"]
    CDN --> L["Waiting line<br/>Redis tickets, signs passes"]
    CDN -->|with pass| C["Checkout servers<br/>verify pass, no stored data"]
    C <-->|webhook| P["Payment provider<br/>outside our system"]
    C --> DB[("MySQL<br/>sharded by shop_id")]
    DB -->|outbox| R["Outbox worker"]
    R --> Q["Event queue<br/>order.created"]
    Q --> W["Workers<br/>email, warehouse, dashboard"]
```

**One buyer, end to end**

1. Alice gets the page from the CDN. She joins the line and polls until she is admitted with a signed pass.
2. A checkout server verifies the pass. In one transaction it locks a free hold row, creates the checkout, fills in the hold and commits.
3. Only after the commit does it call the payment provider and show the card form.
4. A webhook says the payment succeeded. One transaction marks the payment as succeeded, creates the order, reduces the stock, deletes the hold and saves the `order.created` event in the outbox.
5. The outbox worker publishes the event to the queue. The other workers do the rest, and retry if a service is down.

## 6. Deep dive: correctness

**The hold expires while payment is running.** Alice could pay for a unit that Ben already has.

- When she presses Pay, stop if `expires_at` has passed. Otherwise extend the hold by 2 minutes.
- If no webhook arrives in 2 minutes, ask the payment provider:
  - Succeeded: create the order.
  - Declined: let her try another card while the hold lasts.
  - Still processing: extend again, at most 3 times, then release.

**The webhook is late or repeated.** Lock the payment row, then read its status.

- **Already succeeded:** do nothing, reply OK.
- **Pending, and the hold exists:** create the order.
- **Pending, and no hold:** refund, email the buyer, mark as refunded.

If two copies arrive at once, the second waits for the lock and then sees "succeeded". The unique `checkout_id` on `order` is the backup.

**The server crashes after the commit, before publishing.** The order would exist, but with no email and no shipment. The [outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html) solves this: the event is saved in the same transaction as the order. A worker publishes the rows where `published_at` is empty, then fills it in.

**The same event arrives twice.** Each worker stores the IDs of the events it has processed and skips any it has seen. A message can arrive more than once, and the receiver must handle that.

## 7. Deep dive: scale

**The problem is one hot server.** Sharding by `shop_id` puts the whole drop on one MySQL server that other shops share. The assumed safe limit is 500 new holds per second. Peak arrivals are about 83,500 per second, or 167 times too many.

**The line sets the pace.**

- Being admitted means getting a checkout pass. Browsing and carts stay open to everyone.
- Admit up to 500 buyers per second, but never more people than there are free units.
- At 1 unit each, all 10,000 units are held in 20 seconds. Then the line pauses.
- When expired holds are released, admit that many more buyers.
- When everything is paid for, tell everyone still waiting that it is sold out.

**One huge, announced drop.** Move the whole shop to its own server the day before, and move it back afterwards. If the line fails, only this shop is affected. The cost is one extra server for a day or two. All of the shop's tables move, not only the holds, so that order, stock and hold stay in one transaction.

**Black Friday, with thousands of busy shops.** A server for each shop is not affordable. Instead, spread the busy shops evenly, give every shop a limit, and add shared servers for the season.

## 8. Failure and operations

**What breaks first with 10 times the buyers?** The waiting line, at 835,000 joins per second. MySQL still sees only 500 holds per second.

- Split the line's Redis into about 10 servers, assuming each handles 100,000 joins per second. More servers help where a bigger one would not, because Redis is [mostly single-threaded](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/).
- Choose the server by a hash of the ticket ID, which is made from the account ID. A buyer then always reaches the server that has their ticket, even if they join twice.
- Ten times the *units* would strain MySQL instead.

**What degrades?**

- **A line server dies.** Its replica takes over. A few of the newest tickets may be lost, and those people join again.
- **MySQL slows down.** Admit fewer buyers. Dropping to 200 per second 8 seconds into the drop makes it take 18 seconds longer, and other shops stay fast. Monitoring measures, a rate controller decides, and the line acts. If monitoring goes silent, the controller uses a low rate.

**What to alert on**

- **Units sold + units held:** act above 10,000. It means overselling.
- **MySQL p95 and p99:** act above 3 times normal, for example 60 ms when normal is 20 ms. The shared server is struggling.
- **Payment provider p95 and p99:** act above a few seconds. Holds may run out while buyers pay.

**How to load test**

- Write the buyer scenarios first, with realistic traffic: a spike at 12:00, polling and abandoned checkouts.
- Raise the load in equal steps and measure latency. Find the point where latency shoots up, and set the limit below it.
- Use a test shop with test stock, so MySQL does real work.
- Fake the payment provider, including its delay and webhook.
- Send events to test workers, so no real emails or shipments go out.
