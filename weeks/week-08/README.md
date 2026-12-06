# Week 08 Practice Pack · Schema Normalization (1NF, 2NF, 3NF)

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** Spotting Data Anomalies & Normalizing Messy Tables Step-by-Step (1NF → 2NF → 3NF)
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Database:** MySQL 8.4 (`w08_normalization`, with your normalized tables created in `student_work`)
- **Dataset Sources & Licenses:**
  - GroupLens MovieLens (`ml-latest-small`, 1,000 movies) — [GroupLens Educational License](https://files.grouplens.org/datasets/movielens/ml-latest-small-README.html)
  - Olist Brazilian E-Commerce (1,200 flat order-item rows) — [CC BY-NC-SA 4.0](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## How to Use This Pack at Home

1. Run `weeks/week-08/dataset.sql` in DBeaver ([import guide](../../setup/DBEAVER-IMPORT-GUIDE.md)) (`Alt+X`) to create `w08_normalization`, then refresh (`F5`).
2. Create all your normalized tables as regular tables in `student_work` (not temporary tables) so your work stays saved when you close DBeaver.
3. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.

- **View the schema in DBeaver:** In **Database Navigator**, expand your MySQL connection → **Databases** (press `F5` if needed) → open `w08_normalization` → **Tables**. Double-click any table for its **Columns** (types, keys, `NULL`) and **Data** tabs, or right-click `w08_normalization` → **View Diagram** to see the full ER diagram and join paths.

---

## Dataset Schema & Column Reference

### `raw_movies` (1,000 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `movie_id` | `INT` | PK | MovieLens movie ID |
| `title` | `VARCHAR(255)` |  | Movie title with release year |
| `release_year` | `INT` | NULL | 4-digit release year; nullable |
| `genres` | `VARCHAR(255)` |  | Unnormalized pipe-separated genres (`Action|Comedy`) — breaks 1NF |

### `raw_order_lines` (1,200 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `order_id` | `CHAR(32)` | PK | 32-char order ID (composite PK part 1) |
| `order_item_id` | `INT` | PK | Line index inside order (composite PK part 2) |
| `order_status` | `VARCHAR(20)` |  | Order lifecycle status (depends only on `order_id` → breaks 2NF) |
| `order_purchase_timestamp` | `DATETIME` |  | Purchase time (depends only on `order_id` → breaks 2NF) |
| `customer_id` | `CHAR(32)` |  | Customer ID for this order |
| `customer_city` | `VARCHAR(100)` |  | Buyer city (transitive via `customer_id` → breaks 3NF) |
| `customer_state` | `CHAR(2)` |  | Buyer 2-letter state (transitive via `customer_id` → breaks 3NF) |
| `product_id` | `CHAR(32)` |  | Purchased product ID |
| `product_category_pt` | `VARCHAR(64)` |  | Portuguese category (transitive via `product_id` → breaks 3NF) |
| `product_category_en` | `VARCHAR(64)` |  | English category (transitive via `product_category_pt` → breaks 3NF) |
| `seller_id` | `CHAR(32)` |  | Fulfilling seller ID |
| `seller_city` | `VARCHAR(100)` |  | Seller city (transitive via `seller_id` → breaks 3NF) |
| `seller_state` | `CHAR(2)` |  | Seller state (transitive via `seller_id` → breaks 3NF) |
| `price` | `DECIMAL(10,2)` |  | Line item price in BRL |
| `freight_value` | `DECIMAL(10,2)` |  | Line shipping charge in BRL |

**Sample rows from `raw_movies`:**

| `movie_id` | `title` | `release_year` | `genres` |
| ---: | --- | ---: | --- |
| 1 | Toy Story (1995) | 1995 | `Adventure\|Animation\|Children\|Comedy\|Fantasy` |
| 2 | Jumanji (1995) | 1995 | `Adventure\|Children\|Fantasy` |

---

## Worked example

The movie team wants an estimate of how many titles need to be split into separate genre records. In this export, the pipe character separates genre names. Count rows that contain that separator.

```sql
SELECT COUNT(*) AS multi_genre_movies
FROM raw_movies
WHERE genres LIKE '%|%';
```

> **Verification:** Expected `1` row | First row: `(707)`

---

Start by deciding what one result row represents and which columns, filters and sort order the request needs. Use the schema above to choose the tables and join columns. When a task asks you to explain something, write a short SQL comment above your query in `work.sql`. Check the expected result after you have written and run your own query.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · Genre filter migration audit

The movie browser needs to support a genre filter. Which movies show why the current `genres` column is hard to use? Show movie ID, title and stored genre text for the first five movies with at least two genres, ordered by movie ID.

> **Self-check** · Expected `5` rows | First row: `(1, Toy Story (1995), Adventure|Animation|Children|Comedy|Fantasy)`

### Task 2 · What one export row represents

The migration team needs to know whether each export row represents an order or a line item. Report the total source rows and the number of distinct orders side by side. In a SQL comment, use the result and the schema to explain which columns identify one line item.

> **Self-check** · Expected `1` row | First row: `(1200, 856)`

### Task 3 · Largest multi-item orders

Which orders repeat their order details across the most line items? For the five largest multi-item orders by line count, show order ID, number of lines and total item price excluding freight. Break ties by order ID.

> **Self-check** · Expected `5` rows | First row: `(03caa2c082116e1d31e67e9ae3700499, 8, 13440.00)`

### Task 4 · Seller address maintenance

If a seller’s location needs correcting, which sellers would require the most edits in the flat export? Show seller ID, city, state and number of matching rows for the top five seller-location combinations. Sort by number of rows descending, then seller ID.

> **Self-check** · Expected `5` rows | First row: `(1025f0e2d44d7041d6cf58b6550e0bfa, sao paulo, SP, 38)`

### Task 5 · Category translation maintenance

Which translations are copied across the most order lines? Show the original and English category names, number of lines and number of distinct products for the five most repeated category pairs. Sort by number of lines descending, then original category name.

> **Self-check** · Expected `5` rows | First row: `(cama_mesa_banho, bed_bath_table, 166, 108)`

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

For Tasks 7–10, keep the original column names from `raw_order_lines` so later checks work with the tables you build.

### Task 6 · Movie genres for the filter

Create `student_work.w08_movie_genre` with columns `movie_id` and `genre` and a primary key on both columns. Look at the first two movies by ID in `raw_movies` and insert one row for each movie and genre. Return the movie ID and genre count for each movie in ID order.

<details>
<summary>Hint</summary>
Look at the delimiter in the movie export. Use the two source rows to check the values you store.
</details>

> **Self-check** · Expected `2` rows | First row: `(1, 5)`

### Task 7 · Separate orders from line items

A change to an order’s status should need one edit. In `student_work`, build `w08_header_2nf` with one row per order (ID, status, purchase time, customer ID, city and state). Build `w08_item_2nf` with one row per order and item ID, holding product ID, both category names, seller ID, seller city, seller state, price and freight. Give each table a primary key that identifies one of its rows. Report header and item row counts side by side.

> **Self-check** · Expected `1` row | First row: `(856, 1200)`

### Task 8 · Customer location has one owner

Customer location should be maintained independently of order history. Split the Task 7 header into `student_work.w08_customer` (customer ID, city and state) and `student_work.w08_order` (order ID, status, purchase timestamp and customer ID). Key each by its own ID and report customer and order row counts side by side. Use the customer ID supplied in this export. Olist issues it per order, so it does not identify a repeat buyer.

> **Self-check** · Expected `1` row | First row: `(856, 856)`

### Task 9 · Separate catalog and seller records from order lines

The order-item migration needs one place to maintain seller locations and another to maintain category translations. Split the Task 7 item table into four tables in `student_work`.

- `w08_seller` holds seller ID, city and state.
- `w08_product` holds product ID and original category.
- `w08_category` holds original category and English name.
- `w08_line` holds order ID, item ID, product ID, seller ID, price and freight.

Give each table a primary key that identifies one of its rows. Report row counts in line, seller, product and category order.

<details>
<summary>Hint</summary>
Review which field determines each table’s other attributes before choosing its key.
</details>

> **Self-check** · Expected `1` row | First row: `(1200, 449, 858, 52)`

### Task 10 · Migration reconciliation

Can the reporting team recover one row per original order line from the six tables in Tasks 8 and 9? Join the tables back together with order, customer, seller, product and category information and report how many rows the result contains.

<details>
<summary>Hint</summary>
Trace the matching keys from an order line to each of its related records.
</details>

> **Self-check** · Expected `1` row | First row: `(1200)`

---

## Part 3 · Troubleshooting (Tasks 11–12, core practice)

### Task 11 · Row count is too high after joining customers

The audit query below produces more rows than the source export. Diagnose the match and correct it so each source line has exactly one customer record. Report the corrected row count.

```sql
SELECT COUNT(*) AS broken_join_rows
FROM raw_order_lines AS r
JOIN student_work.w08_customer AS c ON c.customer_city = r.customer_city;
```

<details>
<summary>Hint</summary>
Check whether the field used to match customers is unique.
</details>

> **Self-check** · Expected `1` row | First row: `(1200)`

### Task 12 · Repeated items disappear from the export

One order can contain two separate lines for the same product, seller, price and freight. The migration preview removes rows that match on order, product, seller, price and freight. Does that drop valid line items? Compare the source row count, the distinct count on those five fields and the distinct count on order ID plus item ID in one row.

<details>
<summary>Hint</summary>
Compare the attributes of several lines for the same order and product.
</details>

> **Self-check** · Expected `1` row | First row: `(1200, 941, 1200)`

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · One customer per order

Before adding an order-to-customer reference, check whether any order in `raw_order_lines` is linked to more than one customer ID. List any conflicting order IDs and the number of different customers on each.

> **Self-check** · Expected `0` rows (no conflicts found)

### Task 14 · One English label per category

Can the catalog use the original category name as the identifier for its English translation? List original category names associated with more than one distinct English label and show the label count for each.

> **Self-check** · Expected `0` rows (no conflicts found)

### Task 15 · Order status summary after migration

Operations wants a status summary from the normalized tables. For each order status, show the distinct order count, line count and total item price before freight. Order the result by line count descending, then status.

> **Self-check** · Expected `5` rows | First row: `(delivered, 840, 1173, 134009.28)`

---

## Capstone sprint

**C8 / Checkpoint 2:** Submit schema v1: ERD, dependencies, migration SQL, import script. Justify any denormalization.

## Submit

Answers in `work.sql`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
