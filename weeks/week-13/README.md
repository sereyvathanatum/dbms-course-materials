# Week 13 Practice Pack · Formula 1 MongoDB Aggregation Pipelines

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** MongoDB Aggregation Pipelines (`$match`, `$project`, `$group`, `$sort`, `$limit`, `$unwind`, `$lookup`)
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Namespace:** MongoDB 8.0 (`w13_f1`: collections `races`, `drivers`, `constructors`)
- **Dataset Source & License:** [F1DB Open Source Formula 1 Database (`v2026.20.0`, 2023–2025 seasons, CC BY 4.0)](https://github.com/f1db/f1db)

## How to Use This Pack at Home

1. Load the dataset into your local MongoDB container:
   ```bash
   docker compose exec -T mongo mongosh --quiet < weeks/week-13/dataset.js
   ```
2. Open `mongosh` (`docker compose exec mongo mongosh`) and run `use w13_f1;` — or use **MongoDB Compass**’s Aggregations tab to build pipelines one stage at a time.
3. Think of an aggregation pipeline like SQL clauses in order: `$match` = `WHERE`, `$unwind` = flatten an array, `$group` = `GROUP BY`, `$project` = `SELECT`, `$sort` = `ORDER BY`, `$limit` = `LIMIT`, `$lookup` = `LEFT JOIN`.
4. Note: `races.results.points` stores **Grand Prix-only** points (Sprint points are excluded).
5. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.

- **Inspect the collection schemas in MongoDB Compass / `mongosh`:** In Compass, open `w13_f1` → select `races`, `drivers`, or `constructors` → click the **Schema** tab → **Analyze** (or run `db.races.findOne()` in `mongosh`) to see embedded `circuit` and `results[]` fields.

---

## Dataset Schema & Field Reference (`w13_f1`)

**Collections & cross-collection links (for `$lookup`):**

- `races.results[].driver_id` → `drivers._id`
- `races.results[].constructor_id` → `constructors._id`

### `races` (70 documents — 2023–2025 seasons)

| Field | Type | Key | Meaning |
| --- | --- | --- | --- |
| `_id` | `Number` | PK | Numeric F1DB race ID |
| `season` / `round` | `Number` |  | Championship year (`2023`–`2025`) and round number (`1..24`) |
| `date` / `official_name` | `String` |  | Race date (`"YYYY-MM-DD"`) and official Grand Prix title |
| `laps` / `distance_km` | `Number` |  | Scheduled race lap count and total distance (km) |
| `circuit.circuit_id` / `circuit.name` | `String` |  | Circuit slug (e.g., `"jeddah"`) and short name |
| `circuit.type` | `String` |  | `"RACE"` (permanent) or `"STREET"` |
| `circuit.country_name` / `circuit.continent` | `String` |  | Host country and lowercase continent (`"europe"`, `"asia"`, etc.) |
| `circuit.length_km` / `circuit.turns` | `Number` |  | Lap length (km) and corner count |
| `results[].position_order` | `Number` |  | Always-present classification order (`1..20`) |
| `results[].position_number` / `position_text` | `Number / String` | NULL | Numeric finish rank (`null` for `"DNF"`, `"DNS"` and `"DSQ"`) and display text |
| `results[].driver_id` / `driver_name` / `driver_code` | `String` | FK | Driver slug (-> `drivers._id`), name, and 3-letter timing code |
| `results[].constructor_id` / `constructor_name` | `String` | FK | Team slug (-> `constructors._id`) and short name |
| `results[].grid_position` | `Number` | NULL | Starting grid slot (`null` when no grid slot is recorded, such as a pit-lane start) |
| `results[].laps` / `points` / `pit_stops` | `Number` |  | Driver laps completed, Grand Prix-only points, and pit stop count |
| `results[].reason_retired` | `String` | NULL | Recorded cause for a retirement, non-start or disqualification (present on all `"DNF"`, `"DNS"` and `"DSQ"` results and on some classified finishers) |

### `drivers` (28 documents) & `constructors` (13 documents)

| Field | Type | Key | Meaning |
| --- | --- | --- | --- |
| `drivers._id` / `name` / `code` | `String` | PK | Driver slug, full display name, and 3-letter code |
| `drivers.permanent_number` | `Number` | NULL | Permanent race number (`null` if unassigned) |
| `drivers.nationality` | `String` |  | Sporting nationality display name (e.g., `"United Kingdom"`) |
| `drivers.career_championships` / `career_race_wins` / `career_podiums` | `Number` |  | Career championship titles, GP wins, and podium counts |
| `constructors._id` / `name` / `full_name` | `String` | PK | Team slug, short name, and full official name |
| `constructors.country_name` | `String` |  | Constructor base country display name |
| `constructors.career_championships` / `career_race_wins` | `Number` |  | Career constructors' titles and GP wins |

**Shortened real document from `races` (`_id: 1102`):**

```json
{
  "_id": 1102,
  "season": 2024,
  "round": 1,
  "official_name": "Formula 1 Gulf Air Bahrain Grand Prix 2024",
  "laps": 57,
  "circuit": { "circuit_id": "bahrain", "name": "Bahrain", "type": "RACE", "country_name": "Bahrain", "continent": "asia", "turns": 15 },
  "results": [
    { "position_number": 1, "driver_id": "max-verstappen", "driver_name": "Max Verstappen", "constructor_id": "red-bull", "constructor_name": "Red Bull", "grid_position": 1, "laps": 57, "points": 26, "pit_stops": 2 }
  ]
}
```

---

## Worked example

The broadcast schedule needs a confirmed count of 2024 race weekends. Filter the archive to the requested season. Each race document contributes once to the count.

```javascript
db.races.aggregate([
  { $match: { season: 2024 } },
  { $count: "races_2024" }
]);
```

> **Verification:** Expected `1` document | First: `{"races_2024":24}`

---

Start by deciding what one output document represents and which fields, filters and sort order the request needs. Use the schema above to choose the collection and field paths. When a task asks you to explain something, write a short comment above your code in `work.js`. Check the expected result after you have written and run your own query.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · Street-circuit calendar

Which 2024 rounds were held on street circuits? For the broadcast calendar, include race ID, round, official race name, circuit name and host country. Present the races in round order.

> **Self-check** · Expected `8` documents | First: `{"_id":1103,"round":2,"official_name":"Formula 1 stc Saudi Arabian Grand Prix 2024","circuit_name":"Jeddah","country":"Saudi Arabia"}`

### Task 2 · Calendar size and total scheduled laps

How did the race calendar change from 2023 through 2025? Show each season, race count and total scheduled laps, in season order.

> **Self-check** · Expected `3` documents | First: `{"_id":2023,"race_count":22,"total_laps":1325}`

### Task 3 · Race coverage by continent

Where does the archived calendar hold the most events? Show each continent and its total race count, ordered by count descending, then continent.

> **Self-check** · Expected `5` documents | First: `{"_id":"europe","race_count":26}`

### Task 4 · 2024 race winners

Who won each 2024 Grand Prix? The results recap needs round, winning driver name, constructor name and points earned, in round order.

<details>
<summary>Hint</summary>
Apply the season filter at the race level before selecting the winning result.
</details>

> **Self-check** · Expected `24` documents | First: `{"round":1,"winner":"Max Verstappen","constructor":"Red Bull","points":26}`

### Task 5 · 2024 Grand Prix points leaders

Which five drivers earned the most Grand Prix points in 2024? Show driver ID, name and points. Sort by points descending, then driver ID.

> **Self-check** · Expected `5` documents | First: `{"_id":"max-verstappen","driver_name":"Max Verstappen","total_points":399}`

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

### Task 6 · Circuits with the most turns

Which five distinct circuits in the archive have the most turns? For the venue guide, show circuit ID, name, country and number of turns. Sort by turns descending, then circuit ID.

<details>
<summary>Hint</summary>
A circuit can appear in several seasons. Use its ID to recognize repeated venues.
</details>

> **Self-check** · Expected `5` documents | First: `{"_id":"jeddah","circuit_name":"Jeddah","country":"Saudi Arabia","turns":27}`

### Task 7 · Most common retirement reasons

Which five recorded reasons account for the most DNF results from 2023 through 2025? Show each reason and DNF count, ordered by count descending, then reason.

> **Self-check** · Expected `5` documents | First: `{"_id":"Collision","dnf_count":29}`

### Task 8 · Team performance and pit stops

How do constructors compare on points and pit stops across the archive? Show constructor ID, name, total Grand Prix points and the average recorded pit-stop count across all stored driver results (including did-not-start entries), rounded to two decimals. Sort by points descending, then constructor ID.

> **Self-check** · Expected `13` documents | First: `{"_id":"red-bull","constructor_name":"Red Bull","total_points":1737,"avg_pit_stops":1.89}`

### Task 9 · Constructor standings with team profiles

The 2024 season recap needs a team’s full name and home country beside its Grand Prix point total. Show constructor ID, full name, country and total. Sort by points descending, then constructor ID.

<details>
<summary>Hint</summary>
Aggregate the team’s performance first, then use its ID to retrieve the profile.
</details>

> **Self-check** · Expected `10` documents | First: `{"_id":"mclaren","points_2024":609,"full_name":"McLaren Racing","country_name":"United Kingdom"}`

### Task 10 · Driver leaders with nationalities

Which five drivers topped the 2025 Grand Prix points table? Return the data for a leaderboard graphic: driver ID, profile name, nationality and 2025 points. Sort by points descending, then driver ID.

> **Self-check** · Expected `5` documents | First: `{"_id":"lando-norris","points_2025":394,"name":"Lando Norris","nationality":"United Kingdom"}`

---

## Part 3 · Troubleshooting (Tasks 11–12, core practice)

### Task 11 · Scheduled lap total is inflated

The recap needs two 2024 figures in one document with the season: scheduled laps, counted once per race, and completed laps summed across all driver results. The pipeline below reports a scheduled lap total that is far too high. Find out why and return both figures correctly.

```javascript
db.races.aggregate([
  { $match: { season: 2024 } },
  { $unwind: "$results" },
  {
    $group: {
      _id: "$season",
      scheduled_race_laps: { $sum: "$laps" },
      total_driver_laps_completed: { $sum: "$results.laps" }
    }
  }
]);
```

<details>
<summary>Hint</summary>
Track what one document represents at each stage of the pipeline.
</details>

> **Self-check** · Expected `1` document | First: `{"_id":2024,"scheduled_race_laps":1444,"total_driver_laps_completed":26544}`

### Task 12 · Driver participation report groups whole lineups

The 2024 participation report needs one document per driver, but the pipeline groups whole lineups together. Count every stored 2024 result for each driver, including entries marked did not start. Repair the pipeline to return driver ID and race entry count. Sort by count descending, then driver ID.

```javascript
db.races.aggregate([
  { $match: { season: 2024 } },
  { $group: { _id: "$results.driver_id", races_entered: { $sum: 1 } } },
  { $sort: { races_entered: -1, _id: 1 } }
]);
```

<details>
<summary>Hint</summary>
Check whether the grouping key is a driver ID or an array at that point in the pipeline.
</details>

> **Self-check** · Expected `24` documents | First: `{"_id":"alexander-albon","races_entered":24}`

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · Biggest gains from grid to finish

Which five results gained the most places from the recorded grid to the recorded finish? Use results with both positions recorded. Show season, round, driver name, grid, finish and the difference (grid minus finish). Sort by gain descending, then season, round and driver name.

> **Self-check** · Expected `5` documents | First: `{"season":2024,"round":21,"driver_name":"Max Verstappen","grid":17,"finish":1,"positions_gained":16}`

### Task 14 · Points by driver nationality

Which five nationalities account for the most Grand Prix points from 2023 through 2025? Count each driver’s points under the nationality in their `drivers` profile and show nationality, distinct drivers and summed points. Sort by points descending, then nationality.

<details>
<summary>Hint</summary>
First calculate one points total per driver, then group those totals by nationality.
</details>

> **Self-check** · Expected `5` documents | First: `{"_id":"United Kingdom","driver_count":4,"nationality_points":2199}`

### Task 15 · Drivers with multiple constructors

Which drivers appeared for more than one constructor from 2023 through 2025? Show driver ID, name and number of distinct constructors, ordered by count descending and then driver ID.

> **Self-check** · Expected `11` documents | First: `{"_id":"liam-lawson","driver_name":"Liam Lawson","constructor_count":4}`

---

## Capstone sprint

**C13:** Three pipelines with output, and your document-model choice.

## Submit

Answers in `work.js`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
