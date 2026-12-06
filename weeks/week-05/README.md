# Week 05 Practice Pack · Chinook Digital Music Store

> Printable version: [README.pdf](README.pdf)

- **Course:** FESE304 — Database Management Systems
- **Topic:** Joining Related Tables (`INNER JOIN`, `LEFT JOIN`, anti-joins, self-joins, multi-table joins, `UNION`)
- **Level:** Beginner to Medium (designed for self-study at home)
- **Target Engine & Database:** MySQL 8.4 (`w05_chinook`)
- **Dataset Source & License:** [Luis Rocha, Chinook Database 1.4.5 (MIT License)](https://github.com/lerocha/chinook-database)

## How to Use This Pack at Home

1. Run `weeks/week-05/dataset.sql` in DBeaver ([import guide](../../setup/DBEAVER-IMPORT-GUIDE.md)) (`Alt+X`) to create `w05_chinook`, then refresh (`F5`).
2. Keep table aliases short and clear (for example, `Album AS al`, `Artist AS ar`).
3. Run the **Worked Example**, complete **Core Practice (Tasks 1–12)**, and try **Optional Stretch (Tasks 13–15)** if you finish early.

- **View the schema in DBeaver:** In **Database Navigator**, expand your MySQL connection → **Databases** (press `F5` if needed) → open `w05_chinook` → **Tables**. Double-click any table for its **Columns** (types, keys, `NULL`) and **Data** tabs, or right-click `w05_chinook` → **View Diagram** to see the full ER diagram and join paths.

---

## Dataset Schema & Column Reference

**Foreign-Key Relationships (Join Paths):**

- `Album.ArtistId` → `Artist.ArtistId`
- `Customer.SupportRepId` → `Employee.EmployeeId`
- `Employee.ReportsTo` → `Employee.EmployeeId`
- `Invoice.CustomerId` → `Customer.CustomerId`
- `InvoiceLine.InvoiceId` → `Invoice.InvoiceId`
- `InvoiceLine.TrackId` → `Track.TrackId`
- `PlaylistTrack.PlaylistId` → `Playlist.PlaylistId`
- `PlaylistTrack.TrackId` → `Track.TrackId`
- `Track.AlbumId` → `Album.AlbumId`
- `Track.GenreId` → `Genre.GenreId`
- `Track.MediaTypeId` → `MediaType.MediaTypeId`

### `Artist` (275 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `ArtistId` | `INT` | PK | Unique artist ID |
| `Name` | `VARCHAR(120)` | NULL | Artist or band name; nullable |

### `Album` (347 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `AlbumId` | `INT` | PK | Unique album ID |
| `Title` | `VARCHAR(160)` |  | Album title |
| `ArtistId` | `INT` | FK | Performing artist → `Artist.ArtistId` |

### `Track` (3,503 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `TrackId` | `INT` | PK | Unique track ID |
| `Name` | `VARCHAR(200)` |  | Track or episode title |
| `AlbumId` | `INT` | FK (NULL) | Parent album → `Album.AlbumId`; nullable |
| `MediaTypeId` | `INT` | FK | Audio/video file format → `MediaType.MediaTypeId` |
| `GenreId` | `INT` | FK (NULL) | Music/video genre → `Genre.GenreId`; nullable |
| `Composer` | `VARCHAR(220)` | NULL | Songwriter or composer credits; nullable |
| `Milliseconds` | `INT` |  | Track duration in milliseconds |
| `Bytes` | `INT` | NULL | File size in bytes; nullable |
| `UnitPrice` | `DECIMAL(10,2)` |  | Current catalog price in USD (`0.99` music, `1.99` TV/video) |

### `Genre` (25 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `GenreId` | `INT` | PK | Unique genre ID |
| `Name` | `VARCHAR(120)` | NULL | Genre name (`Rock`, `Jazz`, `Opera`, etc.); nullable |

### `MediaType` (5 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `MediaTypeId` | `INT` | PK | Unique media format ID |
| `Name` | `VARCHAR(120)` | NULL | File format name (e.g., `MPEG audio file`); nullable |

### `Playlist` (18 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `PlaylistId` | `INT` | PK | Unique playlist ID |
| `Name` | `VARCHAR(120)` | NULL | Playlist display name (note: some names repeat across IDs); nullable |

### `PlaylistTrack` (8,715 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `PlaylistId` | `INT` | PK, FK | Playlist → `Playlist.PlaylistId` (composite PK part 1) |
| `TrackId` | `INT` | PK, FK | Track → `Track.TrackId` (composite PK part 2) |

### `Employee` (8 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `EmployeeId` | `INT` | PK | Unique staff member ID |
| `LastName` | `VARCHAR(20)` |  | Employee surname |
| `FirstName` | `VARCHAR(20)` |  | Employee given name |
| `Title` | `VARCHAR(30)` | NULL | Job title (e.g., `Sales Support Agent`, `IT Manager`); nullable |
| `ReportsTo` | `INT` | FK (NULL) | Direct manager → `Employee.EmployeeId` (`NULL` for top GM) |
| `BirthDate` | `DATETIME` | NULL | Date of birth; nullable |
| `HireDate` | `DATETIME` | NULL | Employment start date; nullable |
| `Address` | `VARCHAR(70)` | NULL | Street address; nullable |
| `City` | `VARCHAR(40)` | NULL | City name; nullable |
| `State` | `VARCHAR(40)` | NULL | State or province; nullable |
| `Country` | `VARCHAR(40)` | NULL | Country name; nullable |
| `PostalCode` | `VARCHAR(10)` | NULL | Postal/ZIP code; nullable |
| `Phone` | `VARCHAR(24)` | NULL | Telephone number; nullable |
| `Fax` | `VARCHAR(24)` | NULL | Fax number; nullable |
| `Email` | `VARCHAR(60)` | NULL | Work email address; nullable |

### `Customer` (59 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `CustomerId` | `INT` | PK | Unique customer ID |
| `FirstName` | `VARCHAR(40)` |  | Customer given name |
| `LastName` | `VARCHAR(20)` |  | Customer surname |
| `Company` | `VARCHAR(80)` | NULL | Corporate name for business accounts; nullable |
| `Address` | `VARCHAR(70)` | NULL | Street address; nullable |
| `City` | `VARCHAR(40)` | NULL | City name; nullable |
| `State` | `VARCHAR(40)` | NULL | State or province; nullable |
| `Country` | `VARCHAR(40)` | NULL | Country name; nullable |
| `PostalCode` | `VARCHAR(10)` | NULL | Postal/ZIP code; nullable |
| `Phone` | `VARCHAR(24)` | NULL | Telephone number; nullable |
| `Fax` | `VARCHAR(24)` | NULL | Fax number; nullable |
| `Email` | `VARCHAR(60)` |  | Customer email address |
| `SupportRepId` | `INT` | FK (NULL) | Assigned support agent → `Employee.EmployeeId`; nullable |

### `Invoice` (412 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `InvoiceId` | `INT` | PK | Unique invoice header ID |
| `CustomerId` | `INT` | FK | Buying customer → `Customer.CustomerId` |
| `InvoiceDate` | `DATETIME` |  | Order/billing timestamp (`2021`–`2025`) |
| `BillingAddress` | `VARCHAR(70)` | NULL | Invoice billing street; nullable |
| `BillingCity` | `VARCHAR(40)` | NULL | Invoice billing city; nullable |
| `BillingState` | `VARCHAR(40)` | NULL | Invoice billing state/province; nullable |
| `BillingCountry` | `VARCHAR(40)` | NULL | Billing country on the invoice; nullable |
| `BillingPostalCode` | `VARCHAR(10)` | NULL | Invoice billing postal code; nullable |
| `Total` | `DECIMAL(10,2)` |  | Total invoice charge in USD |

### `InvoiceLine` (2,240 rows)

| Column | Type | Key | Meaning |
| --- | --- | --- | --- |
| `InvoiceLineId` | `INT` | PK | Unique line-item ID |
| `InvoiceId` | `INT` | FK | Parent invoice → `Invoice.InvoiceId` |
| `TrackId` | `INT` | FK | Purchased track → `Track.TrackId` |
| `UnitPrice` | `DECIMAL(10,2)` |  | Billed unit price at time of purchase (USD) |
| `Quantity` | `INT` |  | Quantity purchased on this line |

**Sample rows from `Album` and `Artist`:**

| `AlbumId` | `Title` | `ArtistId` | | `ArtistId` | `Name` |
| ---: | --- | ---: | --- | ---: | --- |
| 1 | For Those About To Rock We Salute You | 1 | | 1 | AC/DC |
| 2 | Balls to the Wall | 2 | | 2 | Accept |

---

## Worked example

Catalog QA wants a small preview of the album cards before testing a full page. An album supplies the card title and its artist ID. Use the artist record for the displayed name and order by album ID so the preview is repeatable.

```sql
SELECT al.AlbumId, al.Title, ar.Name AS artist_name
FROM Album AS al
JOIN Artist AS ar ON ar.ArtistId = al.ArtistId
ORDER BY al.AlbumId
LIMIT 3;
```

> **Verification:** Expected `3` rows | First row: `(1, For Those About To Rock We Salute You, AC/DC)`

---

Start by deciding what one result row represents and which columns, filters and sort order the request needs. Use the schema above to choose the tables and join columns. When a task asks you to explain something, write a short SQL comment above your query in `work.sql`. Check the expected result after you have written and run your own query.

## Part 1 · Staff and product requests (Tasks 1–5, core practice)

### Task 1 · AC/DC artist page

Which albums should appear on the storefront’s AC/DC artist page? Show album ID, album title and artist name, in album ID order.

> **Self-check** · Two albums match. The first is album 1, *For Those About To Rock We Salute You*.

### Task 2 · Mobile playback format audit

The mobile team is testing playback beyond the standard MPEG audio format. Provide a ten-track test list of files labeled with a format other than `MPEG audio file`. Show track ID, title and media format name for the ten lowest track IDs that match, in track ID order.

> **Self-check** · The list has ten tracks. It starts with track 2, *Balls to the Wall*, labeled `Protected AAC audio file`.

### Task 3 · High-value invoice review

Which ten invoices have the highest totals? Billing staff need invoice ID, buyer first and last names, and total. Sort by total from highest to lowest, then by invoice ID from lowest to highest.

> **Self-check** · There are ten results. Invoice 404 is first with a total of 25.86.

### Task 4 · Genre tags on an album page

The album page needs a genre label beside each track. For album ID 1, show track ID, title and genre name, ordered by track ID.

> **Self-check** · There are ten tracks. Track 1 is labeled `Rock`.

### Task 5 · Music playlist preview

The playlist editor needs a preview of the Music playlist (ID 1). Which eight tracks appear first when ordered by track ID? Include track ID, track title and playlist name.

<details>
<summary>Hint</summary>
Where does the schema record the membership of a track in a playlist?
</details>

> **Self-check** · Expected `8` rows | First row: `(1, For Those About To Rock (We Salute You), Music)`

---

## Part 2 · Reports and implementation (Tasks 6–10, core practice)

### Task 6 · Blank artist pages

Which artist pages would display an empty album list? Give catalog editors the artist ID and name for every artist with no albums, in artist ID order.

> **Self-check** · Expected `71` rows | First row: `(25, Milton Nascimento & Bebeto)`

### Task 7 · Playlist inventory

How many tracks does each playlist contain? Show playlist ID, name and track count so editors can find empty playlists as well as the largest ones. Include empty playlists with a count of zero. Sort by count descending, then playlist ID.

<details>
<summary>Hint</summary>
A playlist without tracks still needs a row. Consider what your query counts in that row.
</details>

> **Self-check** · Expected `18` rows | First row: `(1, Music, 3290)` | The four empty playlists (IDs 2, 4, 6 and 7) show `0`.

### Task 8 · Staff directory

HR needs a directory that shows each employee’s direct manager. List employee ID, employee surname and manager surname, in employee ID order. Keep staff without a manager and leave their manager field null.

<details>
<summary>Hint</summary>
The employee and manager are both employees. Give those roles separate names in the query.
</details>

> **Self-check** · Expected `8` rows | First row: `(1, Adams, NULL)`

### Task 9 · Catalog depth by genre

Which genres have the most tracks available for promotion? Show every genre name and its track count, including genres with zero tracks. Sort by count descending, then genre name.

> **Self-check** · Expected `25` rows | First row: `(Rock, 1297)`

### Task 10 · Market coverage list

Which countries appear in either customer addresses or invoice billing addresses? Give the reporting team a single alphabetical list with each country listed once.

> **Self-check** · Expected `24` rows | First row: `(Argentina)`

---

## Part 3 · Troubleshooting (Tasks 11–12, core practice)

### Task 11 · Empty playlists show one track

Editors report that empty playlists show one track. Diagnose the report below and fix it so every playlist appears with its actual track count. Return playlist ID and track count in playlist ID order.

```sql
SELECT p.PlaylistId, COUNT(*) AS track_count
FROM Playlist AS p
LEFT JOIN PlaylistTrack AS pt ON pt.PlaylistId = p.PlaylistId
GROUP BY p.PlaylistId
ORDER BY p.PlaylistId;
```

<details>
<summary>Hint</summary>
Look at the joined row for one empty playlist and check which of its columns are NULL.
</details>

> **Self-check** · Expected `18` rows | First row: `(1, 3290)` | Playlists 2, 4, 6 and 7 each show `0`.

### Task 12 · Playlists disappear from the membership report

The playlist editor needs to know where track 1 is already included. The query below hides some playlists. Repair it so every playlist appears, with 1 if the playlist contains track 1 and 0 if it does not. Return playlist ID and that 1/0 value in playlist ID order.

```sql
SELECT p.PlaylistId, COUNT(pt.TrackId) AS has_track_1
FROM Playlist AS p
LEFT JOIN PlaylistTrack AS pt ON pt.PlaylistId = p.PlaylistId
WHERE pt.TrackId = 1
GROUP BY p.PlaylistId
ORDER BY p.PlaylistId;
```

<details>
<summary>Hint</summary>
Check whether the track condition is applied before or after the playlists without a match are kept.
</details>

> **Self-check** · Expected `18` rows | First row: `(1, 1)`

---

## Part 4 · Optional stretch (Tasks 13–15)

### Task 13 · Best-selling artists by units

Which five artists sold the most track units? The sales team needs artist ID, name and total quantity sold across invoice lines, ordered by units sold descending, then artist ID.

> **Self-check** · Expected `5` rows | First row: `(90, Iron Maiden, 140)`

### Task 14 · Support rep customers and total billed

How many customers does each support rep manage, and how much have those customers been billed? For each rep with at least one assigned customer, report employee ID, surname, number of assigned customers and total billed amount. Include assigned customers without invoices in the customer count. Sort by total billed amount descending, then employee ID.

> **Self-check** · Expected `3` rows | First row: `(3, Peacock, 21, 833.04)`

### Task 15 · Tracks with no recorded sales

Licensing wants a sample of tracks with no purchases on record. Which ten unsold tracks have the lowest track IDs? Show track ID and title in track ID order.

> **Self-check** · Expected `10` rows | First row: `(7, Let's Get It Up)`

---

## Capstone sprint

**C5:** Add two join queries. Note repeated data or queries your design made hard.

## Submit

Answers in `work.sql`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).
