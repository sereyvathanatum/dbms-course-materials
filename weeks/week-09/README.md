# Week 09: Midterm preparation

> Printable version: [README.pdf](README.pdf)

**Learning outcomes:** CLO1, CLO2, CLO3

## Lesson

- The midterm covers Weeks 1–8. Your instructor gives the time, rules and allowed materials.
- These tasks are practice, not the exam. Try them without notes first.
- For each query, know: what one row means, the join keys, the filter and the sort.

- **View the schema in DBeaver:** Expand `cambodia` → **Tables** in **Database Navigator**, double-click any table for its **Columns** tab, or right-click `cambodia` → **View Diagram** to inspect all keys and foreign-key links.

## Worked example

Run `example.sql` ([how](../../setup/README.md#run-a-sql-file)), then answer in `work.sql`.

<!-- tables:start -->

## Tables for this week

Read `cambodia`, write `student_work`. All columns are `NOT NULL`. Samples are the first two rows by code.

### `cambodia.province`

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `province_pcode` | `CHAR(4)` | PK | Province code |
| `province_name` | `VARCHAR(100)` |  | Province name (English) |
| `area_km2` | `DECIMAL(12,1)` |  | Area in km², one decimal place |

Sample rows:

| `province_pcode` | `province_name` | `area_km2` |
| --- | --- | --- |
| KH01 | Banteay Meanchey | 6145.9 |
| KH02 | Battambang | 11869.0 |

### `cambodia.district`

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `district_pcode` | `CHAR(6)` | PK | District code |
| `district_name` | `VARCHAR(100)` |  | District name (English) |
| `area_km2` | `DECIMAL(12,1)` |  | Area in km², one decimal place |
| `province_pcode` | `CHAR(4)` | FK | Province code |

Sample rows:

| `district_pcode` | `district_name` | `area_km2` | `province_pcode` |
| --- | --- | --- | --- |
| KH0102 | Mongkol Borei | 807.2 | KH01 |
| KH0103 | Phnum Srok | 761.7 | KH01 |

### `cambodia.commune`

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `commune_pcode` | `CHAR(8)` | PK | Commune code |
| `commune_name` | `VARCHAR(100)` |  | Commune name (English) |
| `area_km2` | `DECIMAL(12,1)` |  | Area in km², one decimal place |
| `district_pcode` | `CHAR(6)` | FK | District code |

Sample rows:

| `commune_pcode` | `commune_name` | `area_km2` | `district_pcode` |
| --- | --- | --- | --- |
| KH010201 | Banteay Neang | 52.0 | KH0102 |
| KH010202 | Bat Trang | 40.3 | KH0102 |

**Join keys:** `district.province_pcode = province.province_pcode`; `commune.district_pcode = district.district_pcode`.

**`example.sql`** lists the `cambodia` columns from `information_schema.COLUMNS`.

More: [data guide](../../data/README.md).

<!-- tables:end -->

## Lab tasks

1. The field planning team needs a province-area reference. List all provinces from smallest to largest area. Show province name and area in square kilometres, ordered by area ascending, then province code.
2. How many districts will each province team need to cover? Return province code, province name and district count for every province, including provinces with zero districts, ordered by province code.
3. Which districts cover more area than the average district in their own province? Show district code, province code, district area and the average district area in that province (rounded to two decimals), ordered by province code, then district code.
4. A teammate needs to trace a commune back to its province. Draw the ERD for the three tables and label the primary and foreign keys that make that lookup possible. Save the ERD as an image or DBML file in `results/`.
5. A field-office directory needs one row per commune with its code and name, district name and province name. Write a query that returns commune code, commune name, district name and province name, ordered by commune code. In a SQL comment, explain how the schema lets the team rename a province in one place while every commune still displays the right province.

## Homework

1. After feedback, write your mistakes and corrected queries in `reflection.md`.
2. Make a one-page study sheet.

## Capstone sprint

No sprint. Keep Checkpoint 2 committed and list your next tasks by priority.

## Submit

Answers in `work.sql`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
