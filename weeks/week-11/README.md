# Week 11 Practice Pack · MovieLens Application Queries & Window Functions

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** Application Backend Queries, Parameterized Queries (SQL Injection Defense), Pagination & Introductory Window Functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `AVG() OVER`)
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Database:** MySQL 8.4 (`w11_movielens`)
- **Dataset Source & License:** [GroupLens Research MovieLens (`ml-latest-small` normalized subset, Educational Non-Commercial License)](https://files.grouplens.org/datasets/movielens/ml-latest-small-README.html)

## How to Use This Pack at Home

1. Run `weeks/week-11/dataset.sql` in DBeaver ([import guide](../../setup/DBEAVER-IMPORT-GUIDE.md)) (`Alt+X`) to create `w11_movielens`, then refresh (`F5`).
2. In Python/Node.js apps, you pass user values into `?` or `%s` placeholders. In a MySQL editor, the Worked Example shows the same pattern: the value is bound to a placeholder instead of being pasted into the SQL text. Tasks 1 and 11 use it.
3. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.

- **View the schema in DBeaver:** In **Database Navigator**, expand your MySQL connection → **Databases** (press `F5` if needed) → open `w11_movielens` → **Tables**. Double-click any table for its **Columns** (types, keys, `NULL`) and **Data** tabs, or right-click `w11_movielens` → **View Diagram** to see the full ER diagram and join paths.

---

## Dataset Schema & Column Reference

**Foreign-Key Relationships (Join Paths):**

- `movie_genre.genre_id` → `genre.genre_id`
- `movie_genre.movie_id` → `movie.movie_id`
- `movie_tag.movie_id` → `movie.movie_id`
- `rating.movie_id` → `movie.movie_id`

### `movie` (1,393 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `movie_id` | `INT` | PK | Unique MovieLens movie ID |
| `title` | `VARCHAR(255)` |  | Movie title including release year (e.g., `Toy Story (1995)`) |
| `release_year` | `INT` | NULL | 4-digit release year; nullable |

### `genre` (19 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `genre_id` | `INT` | PK | Unique genre ID |
| `genre_name` | `VARCHAR(64)` |  | Genre label (`Action`, `Comedy`, `Drama`, etc.) |

### `movie_genre` (3,757 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `movie_id` | `INT` | PK, FK | Movie → `movie.movie_id` (composite PK part 1) |
| `genre_id` | `INT` | PK, FK | Genre → `genre.genre_id` (composite PK part 2) |

### `rating` (18,000 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `user_id` | `INT` | PK | Reviewing user ID (composite PK part 1) |
| `movie_id` | `INT` | PK, FK | Rated movie → `movie.movie_id` (composite PK part 2) |
| `rating` | `DECIMAL(2,1)` |  | Star score from `0.5` to `5.0` in half-star steps |
| `rated_at` | `DATETIME` |  | Timestamp when user submitted the rating |

### `movie_tag` (2,138 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `tag_id` | `INT` | PK | Unique user-tag row ID |
| `user_id` | `INT` |  | User who applied the tag |
| `movie_id` | `INT` | FK | Tagged movie → `movie.movie_id` |
| `tag` | `VARCHAR(150)` |  | Free-text keyword applied by the user |
| `tagged_at` | `DATETIME` |  | Timestamp when tag was applied |

**Sample rows from `movie` and `rating`:**

| `movie_id` | `title` | `release_year` | | `user_id` | `movie_id` | `rating` | `rated_at` |
| ---: | --- | ---: | --- | ---: | ---: | ---: | --- |
| 1 | Toy Story (1995) | 1995 | | 1 | 1 | 4.0 | `2000-07-30 18:45:03` |
| 2 | Jumanji (1995) | 1995 | | 1 | 3 | 4.0 | `2000-07-30 18:20:47` |

---

## Worked example

The movie app needs to load the details for movie ID 2 using the same lookup it can reuse for other IDs. Prepare the lookup once and pass the ID as a parameter. Return only the fields shown on the detail page.

```sql
PREPARE w11_demo FROM 'SELECT movie_id, title, release_year FROM movie WHERE movie_id = ?';
SET @id = 2;
EXECUTE w11_demo USING @id;
DEALLOCATE PREPARE w11_demo;
```

> **Verification:** Expected `1` row | First row: `(2, Jumanji (1995), 1995)`

---

Start by deciding what one result row represents and which columns, filters and sort order the request needs. Use the schema above to choose the tables and join columns. When a task asks you to explain something, write a short SQL comment above your query in `work.sql`. Check the expected result after you have written and run your own query.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · User rating summary endpoint

The profile page receives a user ID from the request. Provide a parameterized lookup that returns the user ID, the number of ratings the user has made and their average rating, rounded to two decimals. Test the lookup with user ID 1.

> **Self-check** · Expected `1` row | First row: `(1, 181, 4.43)`

### Task 2 · Genre tags on a movie page

What genre labels should appear on the page for movie ID 1? Return only the genre names, in alphabetical order.

> **Self-check** · Expected `5` rows | First row: `(Adventure)`

### Task 3 · Search suggestions for “Toy”

What should the search box suggest for a user who types the prefix `Toy`? Return up to five matching movie IDs and titles, ordered by movie ID.

> **Self-check** · Expected `3` rows | First row: `(1, Toy Story (1995))`

### Task 4 · Page two of the 1995 collection

The 1995 catalog displays five movies per page in movie ID order. Which movies belong on page two? Show movie ID, title and release year.

> **Self-check** · Expected `5` rows | First row: `(6, Heat (1995), 1995)`

### Task 5 · Load more without a page number

The 1995 catalog now sends the last movie ID from the previous page instead of a page number. After ID 5, which five results should the app return? Use movie ID order and show ID, title and year. Check whether they match page two from the previous task.

<details>
<summary>Hint</summary>
The last ID from the previous page is your cursor.
</details>

> **Self-check** · Expected `5` rows | First row: `(6, Heat (1995), 1995)`

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

### Task 6 · Catalog coverage by release year

How many movies does the catalog have for each year from 1995 through 1999? Show release year and movie count in year order for the collection coverage report.

> **Self-check** · Expected `5` rows | First row: `(1995, 190)`

### Task 7 · Most active tag contributors

Which five users made the most tagging contributions? Show user ID, total tags applied and number of distinct movies tagged. Order by tag count descending, then user ID.

> **Self-check** · Expected `5` rows | First row: `(474, 647, 517)`

### Task 8 · Recent rating history

The profile page numbers a user’s most recent ratings. For user 1, show the five newest ratings with a sequence number starting at 1, movie ID, rating and timestamp. If two ratings share a timestamp, put the lower movie ID first.

<details>
<summary>Hint</summary>
Assign the sequence before taking the five-row preview.
</details>

> **Self-check** · Expected `5` rows | First row: `(1, 2012, 4.0, 2000-07-30 19:09:36)`

### Task 9 · Favorite movies with shared ranks

User 1’s favorites panel should show the five highest-rated movies for that user. Assign equal scores the same rank and leave a gap after a tie. Show rank, movie ID and rating, ordered by rank, then movie ID.

> **Self-check** · Expected `5` rows | First row: `(1, 47, 5.0)`

### Task 10 · Ratings compared with the user's average

The profile page wants to show how each score compares with a user’s usual rating. For user 1, return the five earliest ratings with movie ID, score and the average across their entire rating history rounded to two decimals. Sort by timestamp, then movie ID.

<details>
<summary>Hint</summary>
Keep the individual rating rows when calculating the average.
</details>

> **Self-check** · Expected `5` rows | First row: `(1210, 5.0, 4.43)`

---

## Part 3 · Troubleshooting (Tasks 11–12, core practice)

### Task 11 · Exact title search breaks on punctuation

The current lookup below fails for `Mr. Holland's Opus (1995)`. In `work.sql`, write a reusable lookup that receives the title separately from the SQL text and returns the matching movie ID and title. In a SQL comment, explain how this handles the apostrophe in a legitimate title and protects the lookup against SQL injection.

```python
sql = f"SELECT movie_id, title FROM movie WHERE title = '{title}'"
```

<details>
<summary>Hint</summary>
Find where the statement currently mixes query text with the title value.
</details>

> **Self-check** · Expected `1` row | First row: `(62, Mr. Holland's Opus (1995))`

### Task 12 · Latest tag per movie fails to load

The tag panel should show user 2’s latest tag for each movie. The query below fails. Diagnose and fix it, returning movie ID, tag and timestamp in movie ID order. If two tags share a timestamp, use the higher tag ID.

```sql
SELECT movie_id, tag, tagged_at
FROM movie_tag
WHERE user_id = 2
  AND ROW_NUMBER() OVER (PARTITION BY movie_id ORDER BY tagged_at DESC, tag_id DESC) = 1
ORDER BY movie_id;
```

<details>
<summary>Hint</summary>
Check which expressions MySQL can evaluate when filtering the input rows.
</details>

> **Self-check** · Expected `2` rows | First row: `(60756, Highly quotable, 2015-10-24 19:29:56)`

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · Rank choices for tied ratings

The profile team is choosing between two rules for tied scores: shared ranks with a gap after a tie, and shared ranks with no gaps. Rank all of user 1’s ratings under both rules. Then return one row per distinct rating with the rating, the rank with gaps, the rank without gaps and the number of movies with that rating, from highest rating to lowest.

> **Self-check** · Expected `5` rows | First row: `(5.0, 1, 1, 103)`

### Task 14 · Top-rated films by genre

The Action and Comedy pages each need their own top-three ranks. Consider only movies with at least ten ratings. Rank by the unrounded average score. Equal averages share a rank and leave a gap after the tie. Keep every movie ranked 3 or better. Return genre, rank, movie ID, rating count and average rounded to two decimals. Sort by genre, rank and movie ID.

<details>
<summary>Hint</summary>
Compute the averages before assigning the rank within each genre.
</details>

> **Self-check** · Expected `7` rows | First row: `(Action, 1, 3275, 13, 4.38)` | In Action, movie 6016 is rank 2 and movies 1197 and 49272 share rank 3.

### Task 15 · Rating changes over time

What score came just before each of user 1’s first five ratings? For the profile timeline, show movie ID, current rating and previous rating. Order from earliest to latest, breaking timestamp ties by movie ID. Leave the previous rating null for the earliest entry.

> **Self-check** · Expected `5` rows | First row: `(1210, 5.0, NULL)`

---

## Capstone sprint

For app-side examples of parameter binding, see the [Week 11 app guide](app/README.md).

**C11 / Checkpoint 3:** A working app with schema, import, objects and queries that a classmate can run from a fresh clone.

## Submit

Answers in `work.sql`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
