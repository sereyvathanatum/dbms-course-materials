# Week 12 Practice Pack · Olist Nested Orders in MongoDB

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** Document Model & MongoDB CRUD (`find()`, projections, dot notation, `$gt`/`$in`, `$exists`, `$size`, `$elemMatch`, `insertOne`/`updateOne`)
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Namespace:** MongoDB 8.0 (`w12_olist.orders`, with scratch updates in `w12_olist.w12_scratch`)
- **Dataset Source & License:** [Olist Brazilian E-Commerce Public Dataset (500 nested order documents, CC BY-NC-SA 4.0)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## How to Use This Pack at Home

1. Load the dataset into your local MongoDB container:
   ```bash
   docker compose exec -T mongo mongosh --quiet < weeks/week-12/dataset.js
   ```
   *(Or connect **MongoDB Compass** to `mongodb://localhost:27019`, create database `w12_olist` and collection `orders`, and import `orders_sample.json`.)*
2. Open `mongosh` (`docker compose exec mongo mongosh`) and run `use w12_olist;`.
3. Never modify `db.orders` directly — copy one document into `db.w12_scratch` for update tasks.
4. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.

- **Inspect the document schema in MongoDB Compass / `mongosh`:** Connect Compass to `mongodb://localhost:27019` → open `w12_olist.orders` → click the **Schema** tab → **Analyze** (or run `db.orders.findOne()` in `mongosh`) to inspect nested fields and optional keys.

---

## Dataset Schema & Field Reference (`w12_olist.orders` — 500 documents)

### Top-level document fields

| Field | Type | Key | Meaning |
| --- | --- | --- | --- |
| `_id` | `String` | PK | 32-character Olist order ID |
| `status` | `String` |  | Order lifecycle state (`"delivered"`, `"shipped"`, `"canceled"`, `"unavailable"`, `"invoiced"`, `"processing"`) |
| `purchase_date` | `String` |  | Purchase timestamp (`"YYYY-MM-DD HH:MM:SS"`) |
| `delivered_date` | `String` | NULL | Actual customer delivery timestamp (`null` when undelivered) |
| `estimated_delivery_date` | `String` |  | Promised delivery timestamp, stored as a string on all 500 orders |
| `order_total` | `Number` |  | Total order value in BRL |
| `customer` | `Object` |  | Embedded buyer details (dot notation: `"customer.city"`, `"customer.state"`) |
| `items` | `Array<Object>` |  | Embedded line items (`0` to `N` objects per order) |
| `payments` | `Array<Object>` |  | Embedded payment lines (`1` to `N` objects per order) |
| `review` | `Object` | Optional | Customer review. The field is present on `460` of `500` orders and missing (not null) on `40` |

### Nested object & array element fields (dot notation / `$elemMatch`)

| Field | Type | Key | Meaning |
| --- | --- | --- | --- |
| `customer.id` / `customer.unique_id` | `String` |  | Per-order customer key and stable buyer ID |
| `customer.zip_prefix` | `String` |  | 5-digit Brazilian postal prefix |
| `customer.city` / `customer.state` | `String` |  | Lowercase city name and 2-letter state code (`"SP"`, `"RJ"`, etc.) |
| `items[].item_id` | `Number` |  | Line sequence number (`1, 2, ...`) inside the order |
| `items[].product_id` / `items[].category` | `String` |  | 32-char product ID and English category slug |
| `items[].seller_id` / `items[].seller_state` | `String` |  | 32-char seller ID and 2-letter seller state code |
| `items[].price` / `items[].freight_value` | `Number` |  | Item price and shipping fee in BRL |
| `payments[].sequential` | `Number` |  | Payment line index (`1, 2, ...`) |
| `payments[].type` | `String` |  | Payment method (`"credit_card"`, `"boleto"`, `"voucher"`, `"debit_card"`, `"not_defined"`) |
| `payments[].installments` / `payments[].value` | `Number` |  | Installment count and amount paid on this line (BRL) |
| `review.review_id` / `review.created_date` | `String` | NULL | Review identifier and survey date (when `review` exists) |
| `review.score` | `Number` | NULL | Star rating (`1`–`5`, when `review` exists) |
| `review.title` / `review.message` | `String` | Optional | Headline and written feedback. Often missing even when `review` exists; never stored as null |

**Shortened real document (`_id: "00010242fe8c5a6d1ba2dd792cb16214"`):**

```json
{
  "_id": "00010242fe8c5a6d1ba2dd792cb16214",
  "status": "delivered",
  "customer": { "city": "campos dos goytacazes", "state": "RJ" },
  "items": [{ "item_id": 1, "category": "cool_stuff", "seller_state": "SP", "price": 58.9, "freight_value": 13.29 }],
  "payments": [{ "sequential": 1, "type": "credit_card", "installments": 2, "value": 72.19 }],
  "order_total": 72.19,
  "review": { "score": 5, "message": "Perfeito, produto entregue antes do combinado." }
}
```

---

## Worked example

Before testing a support dashboard, confirm how many orders were loaded into the local practice collection. Count all documents because this is a check of the import as a whole.

```javascript
db.orders.countDocuments({});
```

> **Verification:** Expected `500`

---

Start by deciding what one output document represents and which fields, filters and sort order the request needs. Use the schema above to choose the collection and field paths. When a task asks you to explain something, write a short comment above your code in `work.js`. Check the expected result after you have written and run your own query.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · Support lookup by order number

A support agent is handling order `00010242fe8c5a6d1ba2dd792cb16214`. What is its status, where is the customer located and what was the order total? Include the order ID, status, city, state and total.

> **Self-check** · Expected `1` document | First: `{"_id":"00010242fe8c5a6d1ba2dd792cb16214","status":"delivered","customer":{"city":"campos dos goytacazes","state":"RJ"},"order_total":72.19}`

### Task 2 · Rio de Janeiro delivery list

Which orders to customers in Rio de Janeiro state (`RJ`) were delivered? Give the delivery team a list with order ID, customer city and order total, ordered by ID.

> **Self-check** · Expected `65` documents | First: `{"_id":"00010242fe8c5a6d1ba2dd792cb16214","customer":{"city":"campos dos goytacazes"},"order_total":72.19}`

### Task 3 · High-value order review

Which orders have totals strictly above BRL 1,000? Show every matching order ID, customer state and total, highest first, breaking ties by order ID.

> **Self-check** · Expected `5` documents | First: `{"_id":"01a0013ddc7cd129e350e8671b56a263","customer":{"state":"GO"},"order_total":1810.5}`

### Task 4 · Unfulfilled order queue

Which orders are marked canceled or unavailable? Support needs order ID, status, customer state and total, ordered by order ID.

> **Self-check** · Expected `25` documents | First: `{"_id":"0010dedd556712d7bb69a19cb7bbd37a","status":"unavailable","customer":{"state":"SP"},"order_total":0}`

### Task 5 · Five-star orders in São Paulo

Customer experience wants a sample of five-star orders for São Paulo state (`SP`). Show the five with the largest totals, including order ID, city, review score and total. Break ties by order ID.

> **Self-check** · Expected `5` documents | First: `{"_id":"000576fe39319847cbb9d288c5617fa6","customer":{"city":"praia grande"},"order_total":880.75,"review":{"score":5}}`

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

### Task 6 · Delivered orders with no review

Which delivered orders have no review object recorded? Give the feedback team order ID, customer state and total, in order ID order.

<details>
<summary>Hint</summary>
Check how your filter distinguishes a missing path from a stored null.
</details>

> **Self-check** · Expected `37` documents | First: `{"_id":"00143d0f86d6fbd9f9b38ab440ac16f5","customer":{"state":"GO"},"order_total":109.29}`

### Task 7 · Written feedback on one-star orders

Support wants to follow up on one-star reviews where the customer wrote a message. Which one-star orders have a `review.message` field? Return order ID, customer state and review score, ordered by order ID.

> **Self-check** · Expected `73` documents | First: `{"_id":"0005a1a1728c9d785b8e2b08b904576c","customer":{"state":"SP"},"review":{"score":1}}`

### Task 8 · Three-item packing queue

Which orders contain exactly three line items? For a packing review, show order ID, customer state and total, highest total first and then order ID.

> **Self-check** · Expected `13` documents | First: `{"_id":"01a0013ddc7cd129e350e8671b56a263","customer":{"state":"GO"},"order_total":1810.5}`

### Task 9 · Costly item and freight combinations

Shipping operations wants orders with at least one line item priced at BRL 150 or more and charged BRL 20 or more in freight on that same line. Show order ID, customer state and order total, ordered by total descending, then order ID.

<details>
<summary>Hint</summary>
Make sure one item in the array meets both minimum amounts.
</details>

> **Self-check** · Expected `59` documents | First: `{"_id":"01a0013ddc7cd129e350e8671b56a263","customer":{"state":"GO"},"order_total":1810.5}`

### Task 10 · Mark an order as checked

Support needs a repeatable way to mark an order checked without duplicating tags. On a copy of order `00010242fe8c5a6d1ba2dd792cb16214` in an empty `w12_scratch` collection, set `checked_by` to `student_lab`. Then add the tags `verified`, `rj` and `verified` (a second time) to a `tags` array so that no tag is stored twice. Show order ID, status, `checked_by` and tags, then remove the scratch copy.

<details>
<summary>Hint</summary>
An array can be updated in a way that skips values it already holds.
</details>

> **Self-check** · Expected `1` document | First: `{"_id":"00010242fe8c5a6d1ba2dd792cb16214","status":"delivered","checked_by":"student_lab","tags":["verified","rj"]}` | Running the update a second time leaves exactly one `verified` and one `rj`.

---

## Part 3 · Troubleshooting (Tasks 11–12, core practice)

### Task 11 · Voucher report finds no matching payments

Payments needs orders with at least one voucher payment made in a single installment. The filter below returns no orders. Diagnose and fix it, returning order ID and order total in ID order.

```javascript
db.orders.find(
  { payments: { type: "voucher", installments: 1 } },
  { _id: 1, order_total: 1 }
).sort({ _id: 1 });
```

<details>
<summary>Hint</summary>
Inspect the fields present on one payment element in the actual data.
</details>

> **Self-check** · Expected `15` documents | First: `{"_id":"0016dfedd97fc2950e388d2971d718c7","order_total":70.55}`

### Task 12 · Review queue includes orders without reviews

An editor needs orders whose review has a stored title field and no stored message field. The filter below pulls in orders without reviews. Correct it and show order ID, review score and review title, in order ID order.

```javascript
db.orders.find({ "review.message": null });
```

<details>
<summary>Hint</summary>
Check both paths separately. An absent review also has no message path.
</details>

> **Self-check** · Expected `2` documents | First: `{"_id":"0282e83acfe3e7aaf60c871a4a9aca61","review":{"score":1,"title":"Comprei 02, recebi 01"}}`

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · Long installment plans

Which orders include a credit card payment split into at least ten installments? Return order ID, customer state and order total, ordered by total descending and then order ID.

> **Self-check** · Expected `36` documents | First: `{"_id":"01a0013ddc7cd129e350e8671b56a263","customer":{"state":"GO"},"order_total":1810.5}`

### Task 14 · São Paulo to Rio de Janeiro orders

Which orders went to a customer in `RJ` and included at least one item from a seller in `SP`? Show order ID, customer city and total, highest total first and then order ID.

> **Self-check** · Expected `46` documents | First: `{"_id":"0245631f7bd55dbee7c6b441629bba94","customer":{"city":"rio de janeiro"},"order_total":939.72}`

### Task 15 · Atomic order correction

On a copy of order `00143d0f86d6fbd9f9b38ab440ac16f5` in an empty `w12_scratch` collection, apply three changes in one update. Mark the note `checked_in_lab`, increase the first payment’s installment count by one, and remove the estimated delivery date. Show the order ID, note and payment installment counts, and confirm that `estimated_delivery_date` is gone. Then remove the scratch copy.

<details>
<summary>Hint</summary>
The payment change applies to the first array element only.
</details>

> **Self-check** · Expected `1` document | First: `{"_id":"00143d0f86d6fbd9f9b38ab440ac16f5","payments":[{"installments":2}],"note":"checked_in_lab"}` | A separate count of scratch documents where `estimated_delivery_date` does not exist returns `1`.

---

## Capstone sprint

**C12:** Add a document part to your project and map your tables to documents.

## Submit

Answers in `work.js`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
