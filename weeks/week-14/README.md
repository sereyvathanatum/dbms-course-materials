# Week 14 Practice Pack · Redis Caching, Data Types & Leaderboards

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** Redis Strings & TTL, Sorted Sets (Leaderboards), Hashes, Sets, Lists & Cache-Aside Fixes
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Namespace:** Redis 7.4 (`fese304:w14:*`)
- **Dataset Sources & Licenses:**
  - F1DB Open Source Formula 1 Database (`v2026.20.0`, Grand Prix-only points — Sprint points excluded, [CC BY 4.0](https://github.com/f1db/f1db))
  - Olist Brazilian E-Commerce Public Dataset ([CC BY-NC-SA 4.0](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce))

## How to Use This Pack at Home

1. Load the seed keys into your local Redis container:
   ```bash
   docker compose exec -T redis redis-cli < weeks/week-14/dataset.redis
   ```
2. Open an interactive `redis-cli` session (or connect **Redis Insight** to `localhost:6389`):
   ```bash
   docker compose exec redis redis-cli
   ```
3. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.
4. *(To reset all keys and TTLs to their starting values, run step 1 again.)*

- **Inspect keys & field structures in Redis Insight / `redis-cli`:** Connect Redis Insight to `localhost:6389` to browse `fese304:w14:*` visually, or run `KEYS fese304:w14:*`, `TYPE <key>`, and `TTL <key>` in `redis-cli`.

---

## Key Namespace Reference (`fese304:w14:*`)

| Key | Redis Type | Contents |
| --- | --- | --- |
| `fese304:w14:cache:driver_standings:2024` | `STRING` (EX 1800) | Cached JSON summary of 2024 F1 GP standings |
| `fese304:w14:cache:category:<slug>` | `STRING` (EX 3600) | Cached JSON summaries of Olist category GMV (`health_beauty`, `watches_gifts`) |
| `fese304:w14:cache:stale_demo` | `STRING` (`TTL = -1`) | Stale Round 23 snapshot without TTL (for Task 11) |
| `fese304:w14:lb:f1_2024` | `ZSET` (24 members) | 2024 F1 drivers ranked by GP points (`max-verstappen`: `399`) |
| `fese304:w14:lb:f1_2025` | `ZSET` (21 members) | 2025 F1 drivers ranked by GP points (`lando-norris`: `394`) |
| `fese304:w14:lb:f1_constructors_2024` | `ZSET` (10 members) | 2024 F1 constructors ranked by GP points |
| `fese304:w14:lb:olist_categories` | `ZSET` (20 members) | Top 20 Olist categories ranked by GMV (BRL) |
| `fese304:w14:driver:<driver_id>` | `HASH` (10 drivers, 8 fields each) | Driver profile fields (`name`, `code`, `nationality`, `points_2024`, `career_wins`, ...) |
| `fese304:w14:podium_drivers:2024` / `:2025` | `SET` (10 / 9 members) | Drivers who stood on a GP podium in 2024 / 2025 |

### Hash Fields (`fese304:w14:driver:<driver_id>`) & Cached JSON Schema

| Key or field | Type | Expiry | Meaning |
| --- | --- | --- | --- |
| `driver:<id>` → `name`, `code`, `number`, `nationality` | `HASH field` |  | Driver display name, 3-letter code, car number, and nationality |
| `driver:<id>` → `points_2024`, `wins_2024`, `career_wins`, `career_podiums` | `HASH field` |  | Numeric stats stored as Redis string values |
| `cache:driver_standings:2024` | `JSON string` | EX 1800 | Keys: `season`, `leader`, `points`, `runner_up` |
| `cache:category:<slug>` | `JSON string` | EX 3600 | Keys: `category`, `gmv`, `distinct_orders`, `source` |
| `cache:stale_demo` | `JSON string` | TTL -1 | Keys: `driver_id`, `points_2024`, `note` (intentionally missing TTL for Task 11) |

---

## Worked example

Before connecting the standings widget, confirm what kind of Redis key it reads and how many drivers it contains. Inspect the key’s data type first, then count its members as a sorted set.

```redis
TYPE fese304:w14:lb:f1_2024
ZCARD fese304:w14:lb:f1_2024
```

> **Verification:** `TYPE` returns `zset` | `ZCARD` returns `24`

---

Start by deciding which key and Redis data type each request needs. Use the key reference above to find the key name. Check the expected result after you have run your own commands.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · Standings cache freshness

The standings page needs the cached 2024 summary and the number of seconds until that copy expires. Report both from the cache, using the seeded key.

<details>
<summary>Hint</summary>
The JSON payload is stored as a string. If it has expired, reload the seed before checking it.
</details>

> **Self-check** · The JSON names `max-verstappen` as the 2024 leader with 399 points and `lando-norris` as runner-up. The freshly seeded copy has up to 1,800 seconds left.

### Task 2 · 2024 leaderboard graphic

Which five driver IDs and Grand Prix point totals should appear on the 2024 leaderboard graphic? Return them highest first.

> **Self-check** · `5` pairs starting with `max-verstappen` (`399`), `lando-norris` (`344`), `charles-leclerc` (`327`), `oscar-piastri` (`265`), `carlos-sainz-jr` (`262`)

### Task 3 · Driver profile inventory

The profile team needs to know which fields are already cached for Max Verstappen. List all stored field names and their values.

> **Self-check** · The profile has eight fields, including `name = "Max Verstappen"`, `code = "VER"`, `points_2024 = "399"` and `career_wins = "74"`.

### Task 4 · Driver card fields

The driver card for Lewis Hamilton displays only name, nationality and career wins. Retrieve those three fields in that order for the card.

> **Self-check** · The three values are `"Lewis Hamilton"`, `"United Kingdom"` and `"106"`.

### Task 5 · 2024 podium finishers

How many drivers finished on a Grand Prix podium in 2024? Check whether Max Verstappen and Fernando Alonso are in that group for the season recap.

> **Self-check** · Ten drivers are in the set. Verstappen is included and Alonso is absent.

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

### Task 6 · Category performance dashboard

What is the position and exact gross merchandise value (GMV, total item sales in BRL) of the `computers_accessories` category? Rank categories from highest to lowest GMV. Report the score, the zero-based rank and the place counting from one.

<details>
<summary>Hint</summary>
Redis sorted-set positions start at zero.
</details>

> **Self-check** · The score is 911,954.32 BRL. The zero-based rank is 4, which is fifth place.

### Task 7 · Drivers above 100 points and lowest-scoring constructors

The 2024 season recap needs the number of drivers who earned at least 100 Grand Prix points. It also needs the three constructors with the fewest Grand Prix points, with scores in ascending order.

> **Self-check** · Eight drivers meet the threshold. The bottom three constructors are `kick-sauber` (4), `williams` (17) and `rb` (40).

### Task 8 · Rebuild a shopping cart from recorded items

The checkout service keeps each shopping cart in a Redis hash, with one field per product ID and the quantity as its value. Find order `005d9a5423d47281ac463a968b3936fb` in the [Week 12 order snapshot](../week-12/orders_sample.json). Starting with an empty scratch hash `fese304:w14:scratch:cart`, add 1 to the product’s quantity for every line in that order. Show the cart, then remove the scratch key.

> **Self-check** · The hash has two product fields. Product `fb7a100ec8c7b34f60cec22b1a9a10e0` has quantity 1 and product `4c3ae5db49258df0784827bdacf3b396` has quantity 2.

### Task 9 · Returning and new podium finishers

For the Grand Prix recap, which drivers reached a podium in both 2024 and 2025? Which reached one in 2025 only? Return both groups.

<details>
<summary>Hint</summary>
Think about which set operation finds overlap and which finds members unique to one side.
</details>

> **Self-check** · Six drivers appear in both sets. The 2025-only group contains `isack-hadjar`, `kimi-antonelli` and `nico-hulkenberg`.

### Task 10 · Rolling feed of recent races

The homepage keeps only three race updates. Use the official race names from the first four 2024 rounds in the [Week 13 race snapshot](../week-13/races_sample.json). Starting with an empty scratch list `fese304:w14:scratch:race_feed`, replay the races in round order, retain only the three most recent entries and display them newest first. Remove the scratch key when done.

> **Self-check** · The list holds, in order: `Formula 1 MSC Cruises Japanese Grand Prix 2024`, `Formula 1 Rolex Australian Grand Prix 2024`, `Formula 1 stc Saudi Arabian Grand Prix 2024`.

---

## Part 3 · Troubleshooting (Tasks 11–12, core practice)

### Task 11 · Standings cache is stuck on an old score

The seeded stale cache still shows Lando Norris’s older 2024 total, and the entry never expires. Copy `fese304:w14:cache:stale_demo` into a scratch key and check its value and expiry. Look up Norris’s current score on the 2024 leaderboard, write the updated JSON to the scratch key with a 300-second lifetime, and check the value and expiry again. Delete the scratch key when you finish.

<details>
<summary>Hint</summary>
Redis distinguishes an existing key without expiry from a missing key.
</details>

> **Self-check** · Before the refresh, the scratch copy reports `319` points and `TTL = -1`. Afterwards it reports `344` points and a remaining lifetime of up to `300` seconds.

### Task 12 · Refreshing a cache removes its expiry

A cache test shows that replacing the contents of an expiring key clears its lifetime. Reproduce this in a scratch key using the JSON from the 2024 standings cache and a 600-second lifetime. First overwrite the value in the normal way and check the value and remaining lifetime. Then set the 600-second lifetime again, overwrite the value in a way that keeps the existing lifetime, and check both again. Delete the scratch key when you finish.

<details>
<summary>Hint</summary>
Check Redis’s option for preserving the remaining expiry on an overwrite.
</details>

> **Self-check** · The first overwrite leaves the key without an expiry (`TTL = -1`). The final overwrite keeps the same payload and the restored expiry, with `TTL` in `1..600` when checked immediately.

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · Replay the final race on a leaderboard

The standings team needs to test a score update without changing the seeded 2025 leaderboard. Copy that leaderboard into a scratch sorted set. In the [Week 13 race snapshot](../week-13/races_sample.json), look up Lando Norris’s Grand Prix points in the final 2025 round. Remove those points from his score on the scratch board and show his score and rank (counting from 0 for first place, highest score first). Then replay his result by adding the points back, show his restored score and rank, and remove the scratch key.

> **Self-check** · After the removal he has `379` points at rank `2`. After the replay he has `394` points at rank `0` (first place).

### Task 14 · Category cache miss and refill

When a cached category entry is deleted, the next read misses and the application must store the value again. Copy the JSON from `fese304:w14:cache:category:health_beauty` into a scratch key and keep a copy of that JSON. Delete the scratch key and read it to show the miss. Then write the saved JSON back with a 3,600-second lifetime. Check the value and remaining lifetime, then remove the scratch key.

<details>
<summary>Hint</summary>
Save the JSON before you delete the scratch key.
</details>

> **Self-check** · The scratch key is absent after invalidation. After the refill, its value matches the saved source payload and its remaining lifetime is between 1 and 3,600 seconds when checked immediately.

### Task 15 · Two-season leaderboard

Which five drivers earned the most combined Grand Prix points from 2024 and 2025? Build a scratch leaderboard that adds scores for drivers present in either season. Report the number of drivers and the five highest combined scores, then remove the scratch key.

> **Self-check** · There are 27 drivers. The five leading scores are `max-verstappen` (788), `lando-norris` (738), `oscar-piastri` (646), `charles-leclerc` (552) and `george-russell` (515).

---

## Capstone sprint

**C14 / Checkpoint 4:** Demonstrate a Redis feature in your project. Explain which data belongs in Redis and which should stay in your primary database. Use your project’s access patterns and how long the data needs to persist to justify the choice.

## Submit

Answers in `work.md`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
