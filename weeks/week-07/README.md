# Week 07 Practice Pack · Formula 1 Race Weekends

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** Entity-Relationship (ER) Modelling & Relational Mapping (1:N, M:N associative tables, roles, optionality, composite keys)
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Database:** MySQL 8.4 (`w07_f1`)
- **Dataset Source & License:** [F1DB Open Source Formula 1 Database (v2026.20.0, 2021–2025 seasons, CC BY 4.0)](https://github.com/f1db/f1db/releases/tag/v2026.20.0)

## How to Use This Pack at Home

1. Run `weeks/week-07/dataset.sql` in DBeaver ([import guide](../../setup/DBEAVER-IMPORT-GUIDE.md)) (`Alt+X`) to create `w07_f1`, then refresh (`F5`).
2. This week connects **SQL queries** to **ER design**: each task asks you to write a practical query *and* notice how the tables represent a real relationship (1:N, M:N, optional attribute, or composite PK).
3. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.

- **View the schema in DBeaver:** In **Database Navigator**, expand your MySQL connection → **Databases** (press `F5` if needed) → open `w07_f1` → **Tables**. Double-click any table for its **Columns** (types, keys, `NULL`) and **Data** tabs, or right-click `w07_f1` → **View Diagram** to see the full ER diagram and join paths.

---

## Dataset Schema & Column Reference

**Foreign-Key Relationships (Join Paths):**

- `circuit.country_id` → `country.country_id`
- `constructor.country_id` → `country.country_id`
- `driver.birth_country_id` → `country.country_id`
- `driver.nationality_country_id` → `country.country_id`
- `qualifying_result.constructor_id` → `constructor.constructor_id`
- `qualifying_result.driver_id` → `driver.driver_id`
- `qualifying_result.race_id` → `race.race_id`
- `race.circuit_id` → `circuit.circuit_id`
- `race_result.constructor_id` → `constructor.constructor_id`
- `race_result.driver_id` → `driver.driver_id`
- `race_result.race_id` → `race.race_id`

### `country` (249 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `country_id` | `VARCHAR(64)` | PK | Slug identifier (e.g., `united-kingdom`, `thailand`) |
| `alpha2_code` | `CHAR(2)` |  | ISO 2-letter country code |
| `alpha3_code` | `CHAR(3)` |  | ISO 3-letter country code |
| `name` | `VARCHAR(100)` |  | Country display name |
| `demonym` | `VARCHAR(100)` | NULL | Nationality adjective (e.g., `British`); nullable |
| `continent_id` | `VARCHAR(32)` |  | Continent slug (e.g., `europe`, `asia`) |

### `circuit` (78 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `circuit_id` | `VARCHAR(64)` | PK | Unique circuit slug (e.g., `bahrain`, `spielberg`) |
| `name` | `VARCHAR(100)` |  | Short circuit name (e.g., `Red Bull Ring`) |
| `full_name` | `VARCHAR(150)` |  | Official full circuit name |
| `circuit_type` | `VARCHAR(20)` |  | `RACE` (permanent), `STREET`, or `ROAD` |
| `direction` | `VARCHAR(20)` |  | `CLOCKWISE` or `ANTI_CLOCKWISE` |
| `place_name` | `VARCHAR(100)` |  | Host city or locality |
| `country_id` | `VARCHAR(64)` | FK | Host country → `country.country_id` |
| `latitude` | `DECIMAL(10,6)` |  | Geographic latitude (degrees) |
| `longitude` | `DECIMAL(10,6)` |  | Geographic longitude (degrees) |
| `length_km` | `DECIMAL(6,3)` |  | Lap length in kilometers |
| `turns` | `INT` |  | Number of corners on the circuit |

### `constructor` (23 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `constructor_id` | `VARCHAR(64)` | PK | Unique team slug (e.g., `ferrari`, `mclaren`) |
| `name` | `VARCHAR(100)` |  | Short constructor name |
| `full_name` | `VARCHAR(150)` |  | Official full constructor name |
| `country_id` | `VARCHAR(64)` | FK | Base country → `country.country_id` |
| `total_championship_wins` | `INT` |  | Career F1 championship titles |
| `total_race_entries` | `INT` |  | Career Grand Prix entries |
| `total_race_wins` | `INT` |  | Career Grand Prix victories |
| `total_podiums` | `INT` |  | Career podium finishes |

### `driver` (59 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `driver_id` | `VARCHAR(64)` | PK | Unique driver slug (e.g., `lewis-hamilton`) |
| `name` | `VARCHAR(100)` |  | Full driver display name |
| `first_name` | `VARCHAR(64)` |  | Given name |
| `last_name` | `VARCHAR(64)` |  | Surname |
| `abbreviation` | `CHAR(3)` |  | 3-letter broadcast timing code (e.g., `HAM`, `VER`) |
| `permanent_number` | `INT` | NULL | Permanent car number (`NULL` for reserve/unassigned drivers) |
| `gender` | `VARCHAR(16)` |  | Recorded gender |
| `date_of_birth` | `DATE` |  | Date of birth |
| `place_of_birth` | `VARCHAR(100)` | NULL | Birthplace city; nullable |
| `birth_country_id` | `VARCHAR(64)` | FK | Country of birth → `country.country_id` |
| `nationality_country_id` | `VARCHAR(64)` | FK | Sporting racing nationality → `country.country_id` |
| `total_championship_wins` | `INT` |  | Career F1 championship titles |
| `total_race_starts` | `INT` |  | Career Grand Prix starts |
| `total_race_wins` | `INT` |  | Career Grand Prix victories |
| `total_podiums` | `INT` |  | Career podium finishes |

### `race` (114 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `race_id` | `INT` | PK | Unique Grand Prix ID |
| `season_year` | `INT` |  | Championship season (`2021`–`2025`) |
| `round_number` | `INT` |  | Round order within the season (`1, 2, ...`) |
| `race_date` | `DATE` |  | Grand Prix race day |
| `official_name` | `VARCHAR(160)` |  | Official Grand Prix title |
| `qualifying_format` | `VARCHAR(32)` |  | Qualifying session format (`KNOCKOUT` or `SPRINT_RACE`) |
| `circuit_id` | `VARCHAR(64)` | FK | Host circuit → `circuit.circuit_id` |
| `course_length_km` | `DECIMAL(6,3)` |  | Single lap length in km for this race |
| `turns` | `INT` |  | Corner count for this race |
| `laps` | `INT` |  | Scheduled race lap count |
| `distance_km` | `DECIMAL(8,3)` |  | Total scheduled race distance in km |

### `race_result` (2,279 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `race_id` | `INT` | PK, FK | Grand Prix → `race.race_id` (composite PK part 1) |
| `position_display_order` | `INT` | PK | Always-present classification order `1..20` (composite PK part 2) |
| `position_number` | `INT` | NULL | Numeric finish rank (`NULL` for DNF/DSQ/DNS) |
| `position_text` | `VARCHAR(16)` |  | Display finish (`1`..`20`, `DNF`, `DSQ`, `DNS`) |
| `driver_number` | `VARCHAR(10)` |  | Car number worn in this race |
| `driver_id` | `VARCHAR(64)` | FK | Driver → `driver.driver_id` |
| `constructor_id` | `VARCHAR(64)` | FK | Team for this entry → `constructor.constructor_id` |
| `laps` | `INT` | NULL | Laps completed; nullable |
| `finish_time` | `VARCHAR(32)` | NULL | Formatted race finish time; nullable |
| `time_millis` | `BIGINT` | NULL | Total finish time in milliseconds; nullable |
| `gap` | `VARCHAR(32)` | NULL | Time gap behind race winner; nullable |
| `reason_retired` | `VARCHAR(120)` | NULL | Recorded reason for a retirement, non-start or disqualification; also present on some classified finishes; nullable |
| `points` | `DECIMAL(5,2)` |  | Grand Prix championship points scored |
| `pole_position` | `TINYINT(1)` |  | `1` if started from pole, else `0` |
| `grid_position_number` | `INT` | NULL | Starting grid slot; nullable |
| `positions_gained` | `INT` | NULL | Grid-to-finish change; nullable |
| `pit_stops` | `INT` | NULL | Number of pit stops; nullable |
| `fastest_lap` | `TINYINT(1)` |  | `1` if set race fastest lap, else `0` |
| `driver_of_the_day` | `TINYINT(1)` |  | `1` if voted Driver of the Day, else `0` |

### `qualifying_result` (2,274 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `race_id` | `INT` | PK, FK | Grand Prix → `race.race_id` (composite PK part 1) |
| `position_display_order` | `INT` | PK | Qualifying rank `1..20` (composite PK part 2) |
| `position_number` | `INT` | NULL | Numeric qualifying rank (`NULL` if no time set / DSQ) |
| `position_text` | `VARCHAR(16)` |  | Display qualifying position (`1`..`20`, `NC`, `DSQ`) |
| `driver_number` | `VARCHAR(10)` |  | Car number worn in this race |
| `driver_id` | `VARCHAR(64)` | FK | Driver → `driver.driver_id` |
| `constructor_id` | `VARCHAR(64)` | FK | Team → `constructor.constructor_id` |
| `q1_time` | `VARCHAR(32)` | NULL | Formatted Q1 lap time; nullable |
| `q1_millis` | `INT` | NULL | Fastest Q1 lap in milliseconds; nullable |
| `q2_time` | `VARCHAR(32)` | NULL | Formatted Q2 lap time; nullable |
| `q2_millis` | `INT` | NULL | Fastest recorded Q2 lap in ms (`NULL` means no Q2 time is recorded) |
| `q3_time` | `VARCHAR(32)` | NULL | Formatted Q3 lap time; nullable |
| `q3_millis` | `INT` | NULL | Fastest recorded Q3 lap in ms (`NULL` means no Q3 time is recorded) |
| `laps` | `INT` | NULL | Laps completed; nullable |

**Sample rows from `driver`:**

| `driver_id` | `name` | `permanent_number` | `birth_country_id` | `nationality_country_id` |
| --- | --- | ---: | --- | --- |
| `alexander-albon` | Alexander Albon | 23 | `united-kingdom` | `thailand` |
| `alexander-dunne` | Alexander Dunne | `NULL` | `ireland` | `ireland` |

**Sample rows from `race_result`:**

| `race_id` | `position_display_order` | `position_number` | `driver_id` | `constructor_id` | `points` |
| ---: | ---: | ---: | --- | --- | ---: |
| 1036 | 1 | 1 | `lewis-hamilton` | `mercedes` | 25.00 |
| 1036 | 2 | 2 | `max-verstappen` | `red-bull` | 18.00 |

---

## Worked example

The results feed needs to know which fields its database uses to identify a classification entry. Inspect the table definition and look for the fields marked as part of the primary key.

```sql
DESCRIBE race_result;
```

Notice `race_id` and `position_display_order` both have `Key = PRI` (a composite primary key), while `driver_id` and `constructor_id` are foreign keys (`MUL`).

> **Verification:** Expected `19` rows | First row: `(race_id, int, NO, PRI, NULL, )`

---

Start by deciding what one result row represents and which columns, filters and sort order the request needs. Use the schema above to choose the tables and join columns. When a task asks you to explain something, write a short SQL comment above your query in `work.sql`. Check the expected result after you have written and run your own query.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · Season-opening broadcast schedule

What should the calendar graphic show for the opening five rounds of 2021? Include round, race date and circuit name in round order. Explain which table should hold the circuit reference when the same circuit hosts multiple races.

> **Self-check** · Expected `5` rows | First row: `(1, 2021-03-28, Bahrain)`

### Task 2 · Circuit guide by host country

The track guide needs both the circuit and its host country. Preview the first six circuits by circuit ID, showing country ID and name followed by circuit ID and name.

> **Self-check** · Expected `6` rows | First row: `(australia, Australia, adelaide, Adelaide)`

### Task 3 · Race identifiers across feeds

The schedule feed identifies races by season and round. Show race ID, season and round for the first five races in season and round order. Explain why the feed’s two fields can identify a race together.

> **Self-check** · Expected `5` rows | First row: `(1036, 2021, 1)`

### Task 4 · Driver cards without a number

Which driver cards need to handle a missing permanent number? Give the graphics team the driver ID, name and permanent number field for these drivers, ordered by driver ID.

> **Self-check** · Expected `31` rows | First row: `(alexander-dunne, Alexander Dunne, NULL)`

### Task 5 · Birth country and sporting nationality

The driver profile has separate fields for country of birth and sporting nationality. Show driver ID, birth country name and sporting nationality name for the first five drivers by ID.

<details>
<summary>Hint</summary>
Birth and nationality are two different relationships to the same country table.
</details>

> **Self-check** · Expected `5` rows | First row: `(alexander-albon, United Kingdom, Thailand)`

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

### Task 6 · Bahrain race classification

What should appear on the full results graphic for the opening round of 2021? Show display order, classification text, driver name and constructor name, in display order.

> **Self-check** · Expected `20` rows | First row: `(1, 1, Lewis Hamilton, Mercedes)`

### Task 7 · Carlos Sainz Jr.’s team history

Which constructors did Carlos Sainz Jr. (`carlos-sainz-jr`) race for in the archived seasons? For each constructor, show its ID, his first and last seasons with it, and his race entry count. Sort by constructor ID.

> **Self-check** · Expected `2` rows | First row: `(ferrari, 2021, 2024, 89)`

### Task 8 · Gaps in circuit coverage

Which countries in the reference list have no circuit in this dataset? Give the archive team the first eight such countries by country ID. Show country ID and country name.

> **Self-check** · Expected `8` rows | First row: `(afghanistan, Afghanistan)`

### Task 9 · Constructor entries at Bahrain

How many entries did each constructor have in 2021 round 1? Show race ID, constructor ID and entry count in constructor ID order. Explain what the report says about using race ID and constructor ID alone to identify a result.

> **Self-check** · Expected `10` rows | First row: `(1036, alfa-romeo, 2)`

### Task 10 · Qualifying records with no Q2 time

Which drivers recorded a Q1 time but have no Q2 time in the qualifying archive? Show race ID, driver ID, Q1 time in milliseconds and Q2 time in milliseconds for the first six records, ordered by race ID and qualifying display order.

> **Self-check** · Expected `6` rows | First row: `(1036, esteban-ocon, 91724, NULL)`

---

## Part 3 · Schema design review (Tasks 11–12, core practice)

### Task 11 · Driver history in a draft schema

A draft design adds a single race ID column to the driver table. Would that support Lewis Hamilton’s (`lewis-hamilton`) race history? Show his first five entries by race ID with race ID, constructor ID and points. Explain how your design would store them.

<details>
<summary>Hint</summary>
Check how many separate results your design needs to associate with one driver.
</details>

> **Self-check** · Expected `5` rows | First row: `(1036, mercedes, 25.00)`

### Task 12 · Results missing a numeric finishing position

A draft design proposes race ID plus numeric finishing position as the primary key of `race_result`. Could it identify every stored result? Return a single row with the total results, results with a numeric position and results without one. Explain whether the proposal can serve as a primary key.

<details>
<summary>Hint</summary>
Check what a primary key requires of every one of its columns.
</details>

> **Self-check** · Expected `1` row | First row: `(2279, 2009, 270)`

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · Repeat race venues

Which circuits hosted at least two races in the 2021–2025 archive? Show circuit ID, circuit name and race count, ordered by count descending, then circuit ID.

> **Self-check** · Expected `25` rows | First row: `(spielberg, Red Bull Ring, 6)`

### Task 14 · Driver bios with different countries

Which drivers have a recorded sporting nationality that differs from their recorded birth country? Show driver ID, birth country name and sporting nationality name, ordered by driver ID.

> **Self-check** · Expected `4` rows | First row: `(alexander-albon, United Kingdom, Thailand)`

### Task 15 · Qualifying and race positions side by side

The broadcast recap needs qualifying and race display positions for each qualifier in 2021 round 1. Show driver ID, qualifying display position and race display position, in qualifying order. Keep qualifiers even if their race result is missing.

<details>
<summary>Hint</summary>
Check which two fields the qualifying and race records share.
</details>

> **Self-check** · Expected `20` rows | First row: `(max-verstappen, 1, 2)`

### Optional ER sketch

Use [schema.dbml](schema.dbml) to show the keys for `circuit` and `race` and the required circuit reference on each race.

---

## Capstone sprint

**C7:** Submit ERD v1 and a data dictionary; justify keys and relationships.

## Submit

Answers in `work.sql`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
