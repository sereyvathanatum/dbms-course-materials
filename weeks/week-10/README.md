# Week 10 Practice Pack · Sakila DVD Rental Store

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** Views, Indexes & `EXPLAIN`, Stored Procedures, Triggers, Transactions & Permissions
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Database:** MySQL 8.4 (`w10_sakila`, with your own views, procedures, indexes, and scratch tables in `student_work`)
- **Dataset Source & License:** [Oracle / MySQL Official Sakila Sample Database 1.5 (New BSD License)](https://dev.mysql.com/doc/sakila/en/sakila-license.html)

## How to Use This Pack at Home

1. Run `weeks/week-10/dataset.sql` in DBeaver ([import guide](../../setup/DBEAVER-IMPORT-GUIDE.md)) (`Alt+X`) to create `w10_sakila` (16 tables, 7 built-in views, 16,044 rentals & payments), then refresh (`F5`).
2. Create all your own views, procedures, triggers, and scratch tables inside `student_work`.
3. For execution-plan tasks, read the **`type`**, **`key`** and **`rows`** columns in the DBeaver result grid.
4. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.

- **View the schema in DBeaver:** In **Database Navigator**, expand your MySQL connection → **Databases** (press `F5` if needed) → open `w10_sakila` → **Tables**. Double-click any table for its **Columns** (types, keys, `NULL`) and **Data** tabs, or right-click `w10_sakila` → **View Diagram** to see the full ER diagram and join paths.

---

## Dataset Schema & Column Reference

**Foreign-Key Relationships (Join Paths):**

- `address.city_id` → `city.city_id`
- `city.country_id` → `country.country_id`
- `customer.address_id` → `address.address_id`
- `customer.store_id` → `store.store_id`
- `film.language_id` → `language.language_id`
- `film.original_language_id` → `language.language_id`
- `film_actor.actor_id` → `actor.actor_id`
- `film_actor.film_id` → `film.film_id`
- `film_category.category_id` → `category.category_id`
- `film_category.film_id` → `film.film_id`
- `inventory.store_id` → `store.store_id`
- `inventory.film_id` → `film.film_id`
- `payment.customer_id` → `customer.customer_id`
- `payment.rental_id` → `rental.rental_id`
- `payment.staff_id` → `staff.staff_id`
- `rental.customer_id` → `customer.customer_id`
- `rental.inventory_id` → `inventory.inventory_id`
- `rental.staff_id` → `staff.staff_id`
- `staff.address_id` → `address.address_id`
- `staff.store_id` → `store.store_id`
- `store.address_id` → `address.address_id`
- `store.manager_staff_id` → `staff.staff_id`

### `actor` (200 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `actor_id` | `SMALLINT UNSIGNED` | PK | Unique actor ID |
| `first_name` | `VARCHAR(45)` |  | Actor first name (uppercase) |
| `last_name` | `VARCHAR(45)` |  | Actor surname (indexed by `idx_actor_last_name`) |
| `last_update` | `TIMESTAMP` |  | Last modification timestamp |

### `film` (1,000 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `film_id` | `SMALLINT UNSIGNED` | PK | Unique film ID |
| `title` | `VARCHAR(128)` |  | Film title (indexed) |
| `description` | `TEXT` | NULL | Plot synopsis; nullable |
| `release_year` | `YEAR` | NULL | 4-digit release year; nullable |
| `language_id` | `TINYINT UNSIGNED` | FK | Spoken language → `language.language_id` |
| `original_language_id` | `TINYINT UNSIGNED` | FK (NULL) | Original language → `language.language_id`; nullable |
| `rental_duration` | `TINYINT UNSIGNED` |  | Standard rental period in days |
| `rental_rate` | `DECIMAL(4,2)` |  | Rental fee in USD |
| `length` | `SMALLINT UNSIGNED` | NULL | Runtime in minutes; nullable |
| `replacement_cost` | `DECIMAL(5,2)` |  | Lost-disc replacement fee in USD |
| `rating` | `ENUM('G','PG','PG-13','R','NC-17')` | NULL | MPAA rating (`G`, `PG`, `PG-13`, `R`, `NC-17`); nullable |
| `special_features` | `SET('Trailers','Commentaries','Deleted Scenes','Behind the Scenes')` | NULL | DVD extras set; nullable |
| `last_update` | `TIMESTAMP` |  | Last modification timestamp |

### `inventory` (4,581 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `inventory_id` | `MEDIUMINT UNSIGNED` | PK | Unique physical DVD copy ID |
| `film_id` | `SMALLINT UNSIGNED` | FK | Film title on this disc → `film.film_id` |
| `store_id` | `TINYINT UNSIGNED` | FK | Store holding this copy → `store.store_id` |
| `last_update` | `TIMESTAMP` |  | Last modification timestamp |

### `customer` (599 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `customer_id` | `SMALLINT UNSIGNED` | PK | Unique customer ID |
| `store_id` | `TINYINT UNSIGNED` | FK | Home rental store → `store.store_id` |
| `first_name` | `VARCHAR(45)` |  | Customer first name |
| `last_name` | `VARCHAR(45)` |  | Customer last name (indexed) |
| `email` | `VARCHAR(50)` | NULL | Customer email; nullable |
| `address_id` | `SMALLINT UNSIGNED` | FK | Street address → `address.address_id` |
| `active` | `TINYINT(1)` |  | `1` = active account, `0` = inactive |
| `create_date` | `DATETIME` |  | Account signup timestamp |
| `last_update` | `TIMESTAMP` | NULL | Last modification timestamp |

### `rental` (16,044 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `rental_id` | `INT` | PK | Unique rental checkout ID |
| `rental_date` | `DATETIME` |  | Checkout timestamp (indexed by `rental_date`) |
| `inventory_id` | `MEDIUMINT UNSIGNED` | FK | Checked-out copy → `inventory.inventory_id` |
| `customer_id` | `SMALLINT UNSIGNED` | FK | Renting customer → `customer.customer_id` |
| `return_date` | `DATETIME` | NULL | Return timestamp (`NULL` if still checked out) |
| `staff_id` | `TINYINT UNSIGNED` | FK | Clerk who processed checkout → `staff.staff_id` |
| `last_update` | `TIMESTAMP` |  | Last modification timestamp |

### `payment` (16,044 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `payment_id` | `SMALLINT UNSIGNED` | PK | Unique payment receipt ID |
| `customer_id` | `SMALLINT UNSIGNED` | FK | Paying customer → `customer.customer_id` (indexed) |
| `staff_id` | `TINYINT UNSIGNED` | FK | Clerk who took payment → `staff.staff_id` |
| `rental_id` | `INT` | FK (NULL) | Associated rental → `rental.rental_id`; nullable |
| `amount` | `DECIMAL(5,2)` |  | Payment amount in USD |
| `payment_date` | `DATETIME` |  | Payment timestamp |
| `last_update` | `TIMESTAMP` | NULL | Last modification timestamp |

### Additional Reference Tables & Built-In Views (`w10_sakila`)

| Object | Rows | Columns |
| --- | ---: | --- |
| `address` (table) | 603 | `address_id`, `address`, `address2`, `district`, `city_id`, `postal_code`, `phone`, `location` |
| `category` (table) | 16 | `category_id`, `name` |
| `city` (table) | 600 | `city_id`, `city`, `country_id` |
| `country` (table) | 109 | `country_id`, `country` |
| `film_actor` (table) | 5,462 | `actor_id`, `film_id` |
| `film_category` (table) | 1,000 | `film_id`, `category_id` |
| `film_text` (table) | 1,000 | `film_id`, `title`, `description` |
| `language` (table) | 6 | `language_id`, `name` |
| `staff` (table) | 2 | `staff_id`, `first_name`, `last_name`, `address_id`, `picture`, `email`, `store_id`, `active`, `username`, `password` |
| `store` (table) | 2 | `store_id`, `manager_staff_id`, `address_id` |
| `actor_info` (view) | 200 | `actor_id`, `first_name`, `last_name`, `film_info` |
| `customer_list` (view) | 599 | `ID`, `name`, `address`, `zip code`, `phone`, `city`, `country`, `notes`, `SID` |
| `film_list` (view) | 1,000 | `FID`, `title`, `description`, `category`, `price`, `length`, `rating`, `actors` |
| `nicer_but_slower_film_list` (view) | 1,000 | `FID`, `title`, `description`, `category`, `price`, `length`, `rating`, `actors` |
| `sales_by_film_category` (view) | 16 | `category`, `total_sales` |
| `sales_by_store` (view) | 2 | `store`, `manager`, `total_sales` |
| `staff_list` (view) | 2 | `ID`, `name`, `address`, `zip code`, `phone`, `city`, `country`, `SID` |

**Sample rows from `payment`:**

| `payment_id` | `customer_id` | `rental_id` | `amount` | `payment_date` |
| ---: | ---: | ---: | ---: | --- |
| 1 | 1 | 76 | 2.99 | `2005-05-25 11:30:37` |
| 2 | 1 | 573 | 0.99 | `2005-05-28 10:35:23` |

---

## Worked example

Finance wants to reuse existing reports where possible. The DBA needs a list of the reporting views already installed in Sakila. List the schema objects and keep only views. Select `w10_sakila` as your active schema first.

```sql
SHOW FULL TABLES WHERE Table_type = 'VIEW';
```

> **Verification:** Expected `7` rows | First row: `(actor_info, VIEW)`

---

Start by deciding what one result row represents and which columns, filters and sort order the request needs. Use the schema above to choose the tables and join columns. When a task asks you to explain something, write a short SQL comment above your query in `work.sql`. Check the expected result after you have written and run your own query.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · Store sales for management

Which store has the higher recorded sales total? Use the built-in store sales view to return store, manager and total sales, highest first, with store as the tie-breaker.

> **Self-check** · Expected `2` rows | First row: `(Woodridge,Australia, Jon Stephens, 33726.77)`

### Task 2 · Best-performing film categories

Which five film categories contribute the most sales? Use the built-in category sales view and show category and total sales, sorted by sales descending, then category.

> **Self-check** · Expected `5` rows | First row: `(Sports, 5314.21)`

### Task 3 · Rental index inventory

Before changing the rental table, the DBA needs a record of its current indexes. Return one row per indexed column with index name, column name and position within the index. In a SQL comment, note which index is the primary key and which indexes support foreign keys.

> **Self-check** · Seven index-column rows across five indexes. `PRIMARY` covers `rental_id`, and `rental_date` covers `rental_date`, `inventory_id` and `customer_id`.

### Task 4 · Daily rental export plan

The store’s daily export needs the rental IDs for August 1, 2005. Include rentals from 2005-08-01 00:00:00 up to, but not including, 2005-08-02 00:00:00. Inspect the execution plan and record the access type, chosen index and estimated rows in a SQL comment.

<details>
<summary>Hint</summary>
Inspect `type`, `key` and `rows` in the MySQL plan.
</details>

> **Self-check** · The export contains 671 rental IDs. The reference query used the `rental_date` index. Record the plan you observe because estimates can change as MySQL refreshes table statistics.

### Task 5 · Customer billing lookup plan

Support needs the payment IDs and amounts for customer ID 1. Write the lookup and inspect its execution plan. Record the access type, chosen index and estimated rows in a SQL comment.

> **Self-check** · The lookup returns 32 payments. The reference plan has one row with access type `ref`, index `idx_fk_customer_id` and 32 estimated rows. Record the estimate you observe.

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

### Task 6 · Reusable inventory summary

Store managers need a reusable view of how many physical inventory copies each store holds. Build `student_work.w10_store_inventory` with store ID and copy count. Show the summary ordered by store ID.

> **Self-check** · Expected `2` rows | First row: `(1, 2270)`

### Task 7 · Customer spend for the retention team

The retention team needs a reusable view `student_work.w10_customer_totals` with one row per paying customer. Include customer ID, full name (first and last name separated by one space), payment count and total paid. Use it to show the top five customers by total paid, breaking ties by ID.

<details>
<summary>Hint</summary>
A view can expose totals calculated by its underlying query.
</details>

> **Self-check** · Expected `5` rows | First row: `(526, KARL SEAL, 45, 221.55)`

### Task 8 · Payment summary for the support desk

The support app should be able to request a customer’s payment summary by ID. Create a reusable routine `student_work.w10_customer_payments` that accepts a customer ID and returns that customer ID, number of payments and total paid, showing zero for a customer without payments. Demonstrate it with customer ID 1.

<details>
<summary>Hint</summary>
Use a routine that takes an input parameter. Run the definition as a script if you change the statement delimiter.
</details>

> **Self-check** · Expected `1` row | First row: `(1, 32, 118.68)`

### Task 9 · Index for the film rating filter

The catalog’s rating filter needs film IDs and titles for PG-13. On an initially unindexed copy called `student_work.w10_film_copy`, include film ID, title, rating and rental rate. Compare the same lookup before and after adding `idx_w10_rating` on rating. Record each plan’s access type, index and estimated rows along with whether the matching IDs change.

<details>
<summary>Hint</summary>
A table created from a query can be used to test index changes without altering the course schema.
</details>

> **Self-check** · On the course MySQL reference run, the unindexed lookup used `ALL` (1,000 estimated rows). With the index it used `ref` on `idx_w10_rating` (223 estimated rows). Compare your optimizer’s plan with this reference.

### Task 10 · Canceling an unconfirmed rental review

A staff member can cancel a rental review before saving it. Demonstrate the workflow using an empty InnoDB table `student_work.w10_review` with rental ID as its integer key and a required review status up to 20 characters long. Inside one transaction, insert rental ID 1 with status `reviewed` and check the row count. Then cancel the transaction and check the row count again.

<details>
<summary>Hint</summary>
Keep all transaction steps on the same connection. Create the table before the transaction.
</details>

> **Self-check** · Before rollback: `1` | After rollback: `0`

---

## Part 3 · Troubleshooting (Tasks 11–12, core practice)

### Task 11 · Monthly rental export scans too many rows

The team’s February 2006 rental export is scanning too many index entries. Inspect the query below, rewrite it to keep the same rental IDs and compare the execution plans. Report the matching row count and the improved plan’s access type and index.

```sql
SELECT rental_id
FROM rental
WHERE YEAR(rental_date) = 2006 AND MONTH(rental_date) = 2;
```

<details>
<summary>Hint</summary>
Check whether the query can use the order in which timestamps are indexed.
</details>

> **Self-check** · Both queries return the same 182 rental IDs. The reference rewrite used a range access on the `rental_date` index after table statistics had updated. Record both plans even if your fresh import shows the same access type for the two queries.

### Task 12 · Slow actor search

Staff want two kinds of actor surname search. One finds names containing `SON` anywhere. The other finds names beginning with `G`. For both searches, return actor ID and surname. Compare the two plans (access type and estimated rows) and report each search’s match count. In a SQL comment, explain whether one surname index helps both searches equally.

> **Self-check** · The substring search matches 9 actors and the prefix search matches 12. In the reference plan, the prefix lookup used a range on the surname index.

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · Audit trail for a canceled review

Compliance needs an audit entry whenever a review is added, with the rental ID, event name `INSERT` and review status. Connect `student_work.w10_review` to an InnoDB audit table `student_work.w10_review_audit` through an insert trigger. Starting with empty review and audit tables, insert a review for rental ID 1 with status `reviewed` inside a transaction and show the audit row. Cancel the transaction and confirm the audit row disappears with the review.

> **Self-check** · Before rollback: `(1, INSERT, reviewed)` | After rollback: `0` audit rows

### Task 14 · Undo only the later reviews

A supervisor wants to keep the first uncommitted review while undoing the next two. Starting with an empty review table, insert rentals 1, 2 and 3 with status `reviewed` in one transaction. Undo only rentals 2 and 3 while keeping rental 1, show the remaining row, then undo the entire test transaction.

<details>
<summary>Hint</summary>
Mark the transaction state you need to return to before inserting the later reviews.
</details>

> **Self-check** · Only rental 1 remains after undoing the later reviews. The table is empty after canceling the whole transaction.

### Task 15 · Read-only access for a reporting app

A reporting app needs to read the Sakila schema and has no write responsibilities. Record the privileges of your current account. In SQL comments, propose the smallest set of permissions and the account definition the DBA should use for the app.

> **Self-check** · The output lists the grants for your active MySQL account. The proposed reporting account needs read access to the Sakila schema.

---

## Capstone sprint

**C10:** Add the views, indexes, procedures or triggers your project needs; describe your app account's permissions.

## Submit

Answers in `work.sql`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
