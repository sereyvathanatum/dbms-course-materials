# Week 06 Practice Pack · Olist Brazilian E-Commerce

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** Subqueries & Common Table Expressions (`WITH` CTEs, scalar subqueries, `IN`, `EXISTS` / `NOT EXISTS`)
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Database:** MySQL 8.4 (`w06_olist`)
- **Dataset Source & License:** [Olist Brazilian E-Commerce Public Dataset (1–20 May 2018 slice, CC BY-NC-SA 4.0)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## How to Use This Pack at Home

1. Run `weeks/week-06/dataset.sql` in DBeaver ([import guide](../../setup/DBEAVER-IMPORT-GUIDE.md)) (`Alt+X`) to create `w06_olist`, then refresh (`F5`).
2. IDs in Olist (like `order_id` and `product_id`) are 32-character codes. Do not type them by hand; match them through joins or subqueries.
3. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.

- **View the schema in DBeaver:** In **Database Navigator**, expand your MySQL connection → **Databases** (press `F5` if needed) → open `w06_olist` → **Tables**. Double-click any table for its **Columns** (types, keys, `NULL`) and **Data** tabs, or right-click `w06_olist` → **View Diagram** to see the full ER diagram and join paths.

---

## Dataset Schema & Column Reference

**Foreign-Key Relationships (Join Paths):**

- `order_items.order_id` → `orders.order_id`
- `order_items.product_id` → `products.product_id`
- `order_items.seller_id` → `sellers.seller_id`
- `order_payments.order_id` → `orders.order_id`
- `order_reviews.order_id` → `orders.order_id`
- `orders.customer_id` → `customers.customer_id`

### `orders` (5,354 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `order_id` | `CHAR(32)` | PK | 32-character unique order ID |
| `customer_id` | `CHAR(32)` | FK | Order-level customer reference → `customers.customer_id` |
| `order_status` | `VARCHAR(20)` |  | `delivered`, `shipped`, `canceled`, `invoiced`, `processing`, etc. |
| `order_purchase_timestamp` | `DATETIME` |  | Timestamp when buyer placed the order |
| `order_approved_at` | `DATETIME` | NULL | Payment approval timestamp; nullable |
| `order_delivered_carrier_date` | `DATETIME` | NULL | Hand-off to shipping carrier timestamp; nullable |
| `order_delivered_customer_date` | `DATETIME` | NULL | Actual customer delivery timestamp (`NULL` if undelivered) |
| `order_estimated_delivery_date` | `DATETIME` | NULL | Promised delivery date shown at checkout; nullable |

### `customers` (5,354 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `customer_id` | `CHAR(32)` | PK | Per-order customer key joined by `orders` |
| `customer_unique_id` | `CHAR(32)` |  | Stable buyer identity across repeat orders |
| `customer_zip_code_prefix` | `CHAR(5)` | NULL | First 5 digits of Brazilian postal code; nullable |
| `customer_city` | `VARCHAR(100)` | NULL | Buyer city name (lowercase); nullable |
| `customer_state` | `CHAR(2)` | NULL | 2-letter Brazilian state code (`SP`, `RJ`, `MG`, etc.); nullable |

### `order_items` (6,174 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `order_id` | `CHAR(32)` | PK, FK | Parent order → `orders.order_id` (composite PK part 1) |
| `order_item_id` | `INT` | PK | Line sequence (`1, 2, ...`) inside an order (composite PK part 2) |
| `product_id` | `CHAR(32)` | FK | Purchased product → `products.product_id` |
| `seller_id` | `CHAR(32)` | FK | Fulfilling seller → `sellers.seller_id` |
| `shipping_limit_date` | `DATETIME` | NULL | Seller dispatch deadline; nullable |
| `price` | `DECIMAL(10,2)` | NULL | Item price in BRL (Brazilian Real); nullable |
| `freight_value` | `DECIMAL(10,2)` | NULL | Shipping fee for this item in BRL; nullable |

### `order_payments` (5,553 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `order_id` | `CHAR(32)` | PK, FK | Parent order → `orders.order_id` (composite PK part 1) |
| `payment_sequential` | `INT` | PK | Payment line index (`1, 2, ...`) when split across methods (PK part 2) |
| `payment_type` | `VARCHAR(20)` | NULL | `credit_card`, `boleto`, `voucher`, `debit_card`; nullable |
| `payment_installments` | `INT` | NULL | Number of monthly installments; nullable |
| `payment_value` | `DECIMAL(10,2)` | NULL | Amount paid on this payment line in BRL; nullable |

### `order_reviews` (5,337 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `review_id` | `CHAR(32)` | PK | 32-char review ID (composite PK part 1) |
| `order_id` | `CHAR(32)` | PK, FK | Reviewed order → `orders.order_id` (composite PK part 2) |
| `review_score` | `INT` | NULL | Customer star rating (`1` to `5`); nullable |
| `review_comment_title` | `VARCHAR(255)` | NULL | Optional short review headline; nullable |
| `review_comment_message` | `TEXT` | NULL | Optional written review comment; nullable |
| `review_creation_date` | `DATETIME` | NULL | Timestamp survey was sent; nullable |
| `review_answer_timestamp` | `DATETIME` | NULL | Timestamp customer submitted review; nullable |

### `products` (3,259 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `product_id` | `CHAR(32)` | PK | 32-char unique product ID |
| `product_category_name` | `VARCHAR(100)` | NULL | Portuguese category slug. Can be null, and one stored value has no entry in `category_translation` |
| `product_name_lenght` | `INT` | NULL | Character length of product name (original Olist spelling `lenght`); nullable |
| `product_description_lenght` | `INT` | NULL | Character length of description (original Olist spelling `lenght`); nullable |
| `product_photos_qty` | `INT` | NULL | Number of listing photos; nullable |
| `product_weight_g` | `INT` | NULL | Package weight in grams; nullable |
| `product_length_cm` | `INT` | NULL | Package length in cm; nullable |
| `product_height_cm` | `INT` | NULL | Package height in cm; nullable |
| `product_width_cm` | `INT` | NULL | Package width in cm; nullable |

### `sellers` (1,012 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `seller_id` | `CHAR(32)` | PK | 32-char unique seller ID |
| `seller_zip_code_prefix` | `CHAR(5)` | NULL | First 5 digits of seller postal code; nullable |
| `seller_city` | `VARCHAR(100)` | NULL | Seller city (lowercase); nullable |
| `seller_state` | `CHAR(2)` | NULL | 2-letter seller state code; nullable |

### `category_translation` (71 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `product_category_name` | `VARCHAR(100)` | PK | Portuguese category slug. Some entries have no products in this slice |
| `product_category_name_english` | `VARCHAR(100)` |  | English category label |

**Sample rows from `order_items`:**

| `order_id` | `order_item_id` | `price` | `freight_value` |
| --- | ---: | ---: | ---: |
| `000aed2e25dbad2f9ddb70584c5a2ded` | 1 | 144.00 | 8.77 |
| `001e7cf2ad6bef3ade12ebc56ceaf0f3` | 1 | 35.90 | 15.20 |

---

## Worked example

Pricing operations needs to know how many order items exceed the catalog’s average recorded item price. Find the overall average across all item rows, then compare each row against that single value before counting it.

```sql
SELECT COUNT(*) AS above_avg_items
FROM order_items
WHERE price > (SELECT AVG(price) FROM order_items);
```

> **Verification:** Expected `1` row | First row: `(1753)`

---

Start by deciding what one result row represents and which columns, filters and sort order the request needs. Use the schema above to choose the tables and join columns. When a task asks you to explain something, write a short SQL comment above your query in `work.sql`. Check the expected result after you have written and run your own query.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · Items just above the average price

Pricing operations wants to sample items priced just above the overall average item price. Which five order items cost more than that average, starting from the lowest such price? Show order ID, item ID within the order and price. Sort by price ascending, then order ID and item ID.

> **Self-check** · Five order items match. The first costs BRL 124.30 and is item 1 on order `ab4d0987c77bb6437a463c0b0af774e9`.

### Task 2 · Highest freight charges

Which order items had the highest freight charge in this dataset? Give logistics the order ID, item ID within the order and charge. Include every item tied for the highest charge.

<details>
<summary>Hint</summary>
Find the single highest freight charge first, then keep every item with that charge.
</details>

> **Self-check** · Expected `1` row | First row: `(0b6230647ed16f4b3e70282dc4b5b87f, 1, 321.88)`

### Task 3 · Books storefront

Merchandising needs a preview of products for its books shelf. Include products whose English category is `books_general_interest` or `books_technical`. Show product ID and the Portuguese category name for the ten lowest product IDs, in product ID order.

<details>
<summary>Hint</summary>
Find the original category names for the two requested translations first.
</details>

> **Self-check** · Expected `10` rows | First row: `(05b4834511e1cdb34899d52589ac9271, livros_tecnicos)`

### Task 4 · Local delivery coverage in São Paulo

Which cities in São Paulo state (`SP`) have both a customer address and a seller address in the dataset? Give the delivery planning team one alphabetical list of city names, with each city listed once.

> **Self-check** · Expected `111` rows | First row: `(americana)`

### Task 5 · Canceled orders without items

Billing needs to check canceled orders that have no item records. List their order IDs in ascending order.

> **Self-check** · Expected `4` rows | First row: `(2b68bb35779189904b0cd730eaba3d1d)`

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

### Task 6 · Delivered orders awaiting feedback

How many delivered orders have no review on record? Customer experience needs a single count for its feedback coverage report.

> **Self-check** · Expected `1` row | First row: `(19)`

### Task 7 · Delivered orders with one-star feedback

How many delivered orders received at least one one-star review? Count each order once so the support team can estimate the number of cases.

> **Self-check** · Expected `1` row | First row: `(457)`

### Task 8 · Largest order payments

Which five orders had the highest total paid? Finance needs the order ID and the combined amount across all payments for each order. Sort by total descending, then order ID.

<details>
<summary>Hint</summary>
Calculate one payment total per order before ranking the orders.
</details>

> **Self-check** · Expected `5` rows | First row: `(41b7766bb1df487d17fb9725b78ff509, 3979.55)`

### Task 9 · Above-average seller volume

Seller operations wants to find high-volume sellers. Count the order items for each seller that has at least one item, then list the sellers whose count is above the average of those counts. Show seller ID and item count, ordered by count descending, then seller ID.

<details>
<summary>Hint</summary>
Work out the average after you have one count per seller.
</details>

> **Self-check** · Expected `215` rows | First row: `(7d13fca15225358621be4086e1eb0964, 209)`

### Task 10 · Split-payment orders

Which orders used more than one distinct payment method? Prepare a ten-order sample for the checkout team with order ID and method count, sorted by count descending, then order ID.

> **Self-check** · Expected `10` rows | First row: `(077a77e315e3b317121a0af9962e122b, 2)`

---

## Part 3 · Troubleshooting (Tasks 11–12, core practice)

### Task 11 · Voucher report counts every order

Marketing’s voucher report appears to include every order. Diagnose the query below and return the number of orders with at least one voucher payment. Count each qualifying order once.

```sql
SELECT COUNT(*) AS voucher_orders
FROM orders AS o
WHERE EXISTS (
    SELECT 1 FROM order_payments AS p WHERE p.payment_type = 'voucher'
);
```

<details>
<summary>Hint</summary>
Ask which order each qualifying payment belongs to.
</details>

> **Self-check** · Expected `1` row | First row: `(150)`

### Task 12 · Unused category audit comes back empty

Catalog operations needs to know which entries in its translation list have no products assigned. The audit below comes back empty. Investigate and return the unused original category names in alphabetical order.

```sql
SELECT product_category_name
FROM category_translation
WHERE product_category_name NOT IN (SELECT product_category_name FROM products)
ORDER BY product_category_name;
```

<details>
<summary>Hint</summary>
Check whether some products have no category before choosing how to test for no match.
</details>

> **Self-check** · Expected `8` rows | First row: `(casa_conforto_2)`

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · Missing English category labels

Which products have a Portuguese category assigned but no corresponding English translation entry? Give the localization team product ID and original category name, ordered by product ID.

> **Self-check** · Expected `1` row | First row: `(c7a3f1a7f9eef146cc499368b578b884, portateis_cozinha_e_preparadores_de_alimentos)`

### Task 14 · Delivery time by destination state

Where did customers wait longest for delivered orders? Use delivered orders that have a recorded delivery date, and keep states with at least 30 such orders. For each order, count the days between the purchase date and the delivery date using the calendar dates only (ignore the time of day). Show customer state, delivery count and the average of those day counts, rounded to two decimals. Sort by average days descending, then state code.

> **Self-check** · Expected `15` rows | First row: `(PA, 32, 26.34)`

### Task 15 · Payment reconciliation exceptions

Finance wants to check orders where the amount paid does not match the item and freight charges. Use orders that have both payment and item records, and keep those where the two totals differ by more than BRL 1.00 in either direction. Show order ID, total paid, total item price plus freight, and the difference (paid minus item-and-freight total). Sort by the size of the difference descending, then order ID.

<details>
<summary>Hint</summary>
Compare per-order totals after aggregating each side independently.
</details>

> **Self-check** · Expected `4` rows | First row: `(a69aaa894f707814637e9794aa556f0f, 211.87, 179.35, 32.52)`

---

## Capstone sprint

**C6:** Add two multi-step queries. Record schema feedback and what you changed.

## Submit

Answers in `work.sql`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
