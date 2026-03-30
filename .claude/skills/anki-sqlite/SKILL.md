---
name: anki-sqlite
description: Work with Anki SQLite databases directly. Use when the user wants to query, inspect, debug, modify, or analyze an Anki collection database (.anki2), or needs help writing SQL for Anki's schema.
---

# Anki SQLite Database Skill

Work directly with Anki collection SQLite databases (.anki2 files). This skill provides comprehensive knowledge of Anki's database schema, data formats, and safe query patterns.

## Finding the Database

Anki stores its collection in a file typically named `collection.anki2`. Common locations:

- **Linux:** `~/.local/share/Anki2/<profile>/collection.anki2`
- **macOS:** `~/Library/Application Support/Anki2/<profile>/collection.anki2`
- **Windows:** `%APPDATA%\Anki2\<profile>\collection.anki2`

If the user provides a path, use that. Otherwise, search for `.anki2` files.

## Opening the Database

**CRITICAL SAFETY RULES:**
1. **ALWAYS close Anki before opening the database** - Anki uses exclusive locking mode
2. **ALWAYS work on a copy** - never modify the original directly unless the user explicitly asks
3. **Use WAL mode** - Anki uses `PRAGMA journal_mode=wal`
4. Use `sqlite3` CLI or Python's `sqlite3` module

```bash
# Make a working copy first
cp collection.anki2 collection_work.anki2
sqlite3 collection_work.anki2
```

## Complete Schema Reference (v18)

### Table: `col` (Collection Metadata)
Single row with collection-level settings.

| Column | Type | Description |
|--------|------|-------------|
| id | integer PK | Always 1 |
| crt | integer | Collection creation timestamp (seconds) |
| mod | integer | Last modification timestamp (seconds) |
| scm | integer | Schema change timestamp |
| ver | integer | Schema version (11-18) |
| dty | integer | Unused (legacy) |
| usn | integer | Update sequence number for sync |
| ls | integer | Last sync timestamp |
| conf | text | Legacy JSON config |
| models | text | Legacy JSON notetypes (v11-14 only) |
| decks | text | Legacy JSON decks (v11-14 only) |
| dconf | text | Legacy JSON deck config (v11-14 only) |
| tags | text | Legacy JSON tags (v11-14 only) |

### Table: `notes`
Each note stores content that generates one or more cards.

| Column | Type | Description |
|--------|------|-------------|
| id | integer PK | Note ID (millisecond timestamp at creation) |
| guid | text | Globally unique ID for syncing |
| mid | integer | Notetype (model) ID - FK to notetypes.id |
| mod | integer | Modification timestamp (seconds) |
| usn | integer | Update sequence number |
| tags | text | Space-separated tags (with leading/trailing spaces) |
| flds | text | Fields separated by `\x1f` (unit separator, char 31) |
| sfld | integer | Sort field value (integer type for numeric sorting) |
| csum | integer | Checksum of first field (for duplicate detection) |
| flags | integer | Bitfield flags |
| data | text | JSON extension data |

**Indexes:** `ix_notes_usn`, `ix_notes_csum`, `idx_notes_mid`

**Field separator:** `\x1f` (ASCII 31). To split fields in SQL:
```sql
-- SQLite doesn't have split, but you can extract with substr/instr tricks
-- Or use Python: note_fields = flds.split('\x1f')
```

### Table: `cards`
Each card is a reviewable item generated from a note + template.

| Column | Type | Description |
|--------|------|-------------|
| id | integer PK | Card ID (millisecond timestamp at creation) |
| nid | integer | Note ID - FK to notes.id |
| did | integer | Deck ID - FK to decks.id |
| ord | integer | Template ordinal (0-based) |
| mod | integer | Modification timestamp (seconds) |
| usn | integer | Update sequence number |
| type | integer | 0=new, 1=learning, 2=review, 3=relearning |
| queue | integer | Queue (see below) |
| due | integer | Due value (meaning varies by queue - see below) |
| ivl | integer | Current interval in days (negative = seconds) |
| factor | integer | Ease factor * 1000 (e.g., 2500 = 2.5x) |
| reps | integer | Total review count |
| lapses | integer | Times card went from review -> relearn |
| left | integer | Remaining learning steps (encoded) |
| odue | integer | Original due (when in filtered deck) |
| odid | integer | Original deck ID (when in filtered deck, 0 otherwise) |
| flags | integer | Color flags (1=red, 2=orange, 3=green, 4=blue, 5=pink, 6=turquoise, 7=purple) |
| data | text | JSON with FSRS state and custom data |

**Queue values:**
- `-3` = scheduler buried
- `-2` = user buried
- `-1` = suspended
- `0` = new
- `1` = learning
- `2` = review
- `3` = day-learning (learning with next step >= 1 day)
- `4` = preview (in filtered deck)

**Due value meaning by queue:**
- **New (queue=0):** Position in new card queue (integer)
- **Review (queue=2):** Day number relative to collection creation
- **Learning (queue=1):** Unix timestamp in seconds
- **Day-learning (queue=3):** Day number relative to collection creation

**Card data JSON format (`data` column):**
```json
{
  "pos": 42,          // original_position (new cards only, optional)
  "s": 12.3456,       // FSRS stability (optional)
  "d": 5.234,         // FSRS difficulty (optional)
  "dr": 0.90,         // FSRS desired retention (optional)
  "decay": 0.123,     // FSRS decay parameter (optional)
  "lrt": 1700000000,  // last review timestamp in seconds (optional)
  "cd": "{\"k\":\"v\"}" // custom data JSON string (optional, max 100 bytes)
}
```

**Indexes:** `ix_cards_usn`, `ix_cards_nid`, `ix_cards_sched(did,queue,due)`, `idx_cards_odid`

### Table: `revlog` (Review History)
Every review action is logged here.

| Column | Type | Description |
|--------|------|-------------|
| id | integer PK | Timestamp in milliseconds (review time) |
| cid | integer | Card ID - FK to cards.id |
| usn | integer | Update sequence number |
| ease | integer | Button pressed: 1=Again, 2=Hard, 3=Good, 4=Easy |
| ivl | integer | New interval (days, or negative for seconds) |
| lastIvl | integer | Previous interval |
| factor | integer | New ease factor * 1000 |
| time | integer | Review duration in milliseconds |
| type | integer | 0=learning, 1=review, 2=relearning, 3=cram/filtered |

**Indexes:** `ix_revlog_usn`, `ix_revlog_cid`

### Table: `graves` (Deletion Tracking for Sync)

| Column | Type | Description |
|--------|------|-------------|
| oid | integer | Object ID of deleted item |
| type | integer | 0=card, 1=note, 2=deck |
| usn | integer | Update sequence number |

**Primary key:** (oid, type). **Index:** `idx_graves_pending(usn)`

### Table: `decks` (v15+)

| Column | Type | Description |
|--------|------|-------------|
| id | integer PK | Deck ID |
| name | text | Hierarchical name (levels separated by `\x1f`, displayed as `::`) |
| mtime_secs | integer | Modification timestamp |
| usn | integer | Update sequence number |
| common | blob | Protobuf: DeckCommon (study_collapsed, browser_collapsed, etc.) |
| kind | blob | Protobuf: normal deck config or filtered deck settings |

**Indexes:** `idx_decks_name` (UNIQUE)

**Deck name separator:** `\x1f` internally, `::` in the UI. Example: `Parent\x1fChild` displays as `Parent::Child`.

### Table: `notetypes` (v15+)

| Column | Type | Description |
|--------|------|-------------|
| id | integer PK | Notetype ID |
| name | text | Notetype name (COLLATE unicase) |
| mtime_secs | integer | Modification timestamp |
| usn | integer | Update sequence number |
| config | blob | Protobuf: NoteTypeConfig (kind, sort_field_idx, css, etc.) |

### Table: `fields` (v15+)

| Column | Type | Description |
|--------|------|-------------|
| ntid | integer | Notetype ID |
| ord | integer | Field ordinal (0-based) |
| name | text | Field name |
| config | blob | Protobuf: NoteFieldConfig |

**Primary key:** (ntid, ord)

### Table: `templates` (v15+)

| Column | Type | Description |
|--------|------|-------------|
| ntid | integer | Notetype ID |
| ord | integer | Template ordinal (0-based) |
| name | text | Template name |
| mtime_secs | integer | Modification timestamp |
| usn | integer | Update sequence number |
| config | blob | Protobuf: CardTemplateConfig (q_format, a_format, target_deck_id, etc.) |

**Primary key:** (ntid, ord)

### Table: `deck_config` (v14+)

| Column | Type | Description |
|--------|------|-------------|
| id | integer PK | Config ID |
| name | text | Config name |
| mtime_secs | integer | Modification timestamp |
| usn | integer | Update sequence number |
| config | blob | Protobuf: DeckConfigInner (learn_steps, review_order, FSRS params, etc.) |

### Table: `config` (v14+, Key-Value Store)

| Column | Type | Description |
|--------|------|-------------|
| KEY | text PK | Config key string |
| usn | integer | Update sequence number |
| mtime_secs | integer | Modification timestamp |
| val | blob | Protobuf-encoded or raw value |

WITHOUT ROWID table.

### Table: `tags` (v14+)

| Column | Type | Description |
|--------|------|-------------|
| tag | text PK | Tag name (COLLATE unicase) |
| usn | integer | Update sequence number |
| collapsed | boolean | Whether tag is collapsed in browser (v17+) |

WITHOUT ROWID table.

## Entity Relationships

```
notetypes (1) ----< (N) notes (1) ----< (N) cards (1) ----< (N) revlog
    |                                      |
    |                                      |
fields (N) >---- (1) notetypes            decks (1) >---- (N) cards
templates (N) >-- (1) notetypes            |
                                    deck_config (1) >---- (N) decks (via kind blob)
```

- One **notetype** has many **fields** and **templates**
- One **note** (of a notetype) produces one **card** per template
- Each **card** belongs to one **deck**
- Each **card** has many **revlog** entries (review history)

## Common Query Recipes

### Collection Overview
```sql
-- Total counts
SELECT
  (SELECT COUNT(*) FROM notes) AS total_notes,
  (SELECT COUNT(*) FROM cards) AS total_cards,
  (SELECT COUNT(*) FROM revlog) AS total_reviews;

-- Cards by state
SELECT
  CASE type WHEN 0 THEN 'new' WHEN 1 THEN 'learning' WHEN 2 THEN 'review' WHEN 3 THEN 'relearning' END AS state,
  COUNT(*) AS count
FROM cards GROUP BY type;

-- Cards by queue
SELECT
  CASE queue
    WHEN -3 THEN 'sched-buried' WHEN -2 THEN 'user-buried' WHEN -1 THEN 'suspended'
    WHEN 0 THEN 'new' WHEN 1 THEN 'learning' WHEN 2 THEN 'review'
    WHEN 3 THEN 'day-learning' WHEN 4 THEN 'preview'
  END AS queue_name,
  COUNT(*) AS count
FROM cards GROUP BY queue;
```

### Deck Statistics
```sql
-- Cards per deck with due counts
-- Note: 'due' for reviews is a day number. Calculate today's day number as:
-- (strftime('%s','now') - col.crt) / 86400
SELECT d.name, COUNT(c.id) AS total,
  SUM(CASE WHEN c.queue = 0 THEN 1 ELSE 0 END) AS new_cards,
  SUM(CASE WHEN c.queue = 2 AND c.due <= (strftime('%s','now') - col.crt) / 86400 THEN 1 ELSE 0 END) AS due_reviews,
  SUM(CASE WHEN c.queue = -1 THEN 1 ELSE 0 END) AS suspended
FROM cards c
JOIN decks d ON c.did = d.id
CROSS JOIN col
GROUP BY d.name
ORDER BY d.name;
```

### Note and Field Access
```sql
-- List notes with their fields (first 3 fields)
SELECT n.id, nt.name AS notetype,
  substr(n.flds, 1, instr(n.flds, X'1F') - 1) AS field1,
  n.tags
FROM notes n
JOIN notetypes nt ON n.mid = nt.id
LIMIT 20;

-- Find notes containing specific text in any field
SELECT id, tags, flds FROM notes WHERE flds LIKE '%search_term%';

-- Find duplicate notes (same first-field checksum)
SELECT csum, COUNT(*) AS dupes, GROUP_CONCAT(id) AS note_ids
FROM notes GROUP BY csum HAVING COUNT(*) > 1;
```

### Review History Analysis
```sql
-- Reviews per day (last 30 days)
SELECT date(id/1000, 'unixepoch', 'localtime') AS day,
  COUNT(*) AS reviews,
  SUM(CASE WHEN ease = 1 THEN 1 ELSE 0 END) AS again_count,
  ROUND(AVG(time)/1000.0, 1) AS avg_seconds
FROM revlog
WHERE id > (strftime('%s','now') - 30*86400) * 1000
GROUP BY day ORDER BY day;

-- Retention rate (mature cards only, ivl >= 21 days)
SELECT
  COUNT(*) AS total_reviews,
  SUM(CASE WHEN ease > 1 THEN 1 ELSE 0 END) AS passed,
  ROUND(100.0 * SUM(CASE WHEN ease > 1 THEN 1 ELSE 0 END) / COUNT(*), 1) AS retention_pct
FROM revlog WHERE type = 1 AND lastIvl >= 21;

-- Time spent studying per day
SELECT date(id/1000, 'unixepoch', 'localtime') AS day,
  ROUND(SUM(time)/60000.0, 1) AS minutes
FROM revlog
GROUP BY day ORDER BY day DESC LIMIT 30;

-- Card learning history
SELECT r.id, datetime(r.id/1000, 'unixepoch', 'localtime') AS reviewed_at,
  r.ease, r.ivl, r.lastIvl, r.factor/1000.0 AS ease_factor,
  ROUND(r.time/1000.0,1) AS seconds,
  CASE r.type WHEN 0 THEN 'learn' WHEN 1 THEN 'review' WHEN 2 THEN 'relearn' WHEN 3 THEN 'filtered' END AS review_type
FROM revlog r WHERE r.cid = ? ORDER BY r.id;
```

### FSRS Data
```sql
-- Cards with FSRS memory state
SELECT c.id, c.ivl, c.reps,
  json_extract(c.data, '$.s') AS stability,
  json_extract(c.data, '$.d') AS difficulty,
  json_extract(c.data, '$.dr') AS desired_retention,
  json_extract(c.data, '$.lrt') AS last_review_time
FROM cards c
WHERE json_extract(c.data, '$.s') IS NOT NULL
ORDER BY json_extract(c.data, '$.s') DESC
LIMIT 20;
```

### Scheduling Queries
```sql
-- Cards due today
SELECT c.id, c.nid, c.did, c.type, c.queue, c.due, c.ivl, c.factor/1000.0 AS ease
FROM cards c
CROSS JOIN col
WHERE c.queue = 2 AND c.due <= (strftime('%s','now') - col.crt) / 86400;

-- Upcoming review forecast (next 30 days)
SELECT c.due - ((strftime('%s','now') - col.crt) / 86400) AS days_from_now,
  COUNT(*) AS cards_due
FROM cards c CROSS JOIN col
WHERE c.queue = 2 AND c.due > (strftime('%s','now') - col.crt) / 86400
  AND c.due <= (strftime('%s','now') - col.crt) / 86400 + 30
GROUP BY days_from_now ORDER BY days_from_now;

-- Overdue cards
SELECT c.id, c.nid, c.ivl,
  ((strftime('%s','now') - col.crt) / 86400) - c.due AS days_overdue
FROM cards c CROSS JOIN col
WHERE c.queue = 2 AND c.due < (strftime('%s','now') - col.crt) / 86400
ORDER BY days_overdue DESC;
```

### Notetype and Template Info
```sql
-- List notetypes with field and template counts
SELECT nt.id, nt.name,
  (SELECT COUNT(*) FROM fields f WHERE f.ntid = nt.id) AS field_count,
  (SELECT COUNT(*) FROM templates t WHERE t.ntid = nt.id) AS template_count,
  (SELECT COUNT(*) FROM notes n WHERE n.mid = nt.id) AS note_count
FROM notetypes nt;

-- List fields for a notetype
SELECT f.ord, f.name FROM fields f WHERE f.ntid = ? ORDER BY f.ord;
```

### Tag Analysis
```sql
-- All tags with note counts (approximate via LIKE)
SELECT tag, (SELECT COUNT(*) FROM notes WHERE tags LIKE '% ' || t.tag || ' %') AS count
FROM tags t ORDER BY tag;

-- Notes with a specific tag
SELECT id, flds FROM notes WHERE tags LIKE '% mytag %';
```

## Safe Modification Patterns

**WARNING:** Direct modifications bypass Anki's undo system, sync tracking, and consistency checks. Always:
1. Work on a copy
2. Back up before modifying
3. Update `mod` and `usn` columns when changing rows
4. Run integrity checks after

### Updating Card Flags
```sql
-- Set flag 1 (red) on suspended cards with > 10 lapses
UPDATE cards SET flags = 1, mod = strftime('%s','now'), usn = -1
WHERE queue = -1 AND lapses > 10;
```

### Bulk Suspend/Unsuspend
```sql
-- Suspend cards with interval > 365 days
UPDATE cards SET queue = -1, mod = strftime('%s','now'), usn = -1
WHERE queue >= 0 AND ivl > 365;

-- Unsuspend (restore to appropriate queue based on type)
UPDATE cards SET queue = type, mod = strftime('%s','now'), usn = -1
WHERE queue = -1 AND did = ?;
```

### Reschedule Cards
```sql
-- Reset cards to new (dangerous - loses scheduling data!)
UPDATE cards SET type = 0, queue = 0, ivl = 0, due = 0, factor = 0,
  reps = 0, lapses = 0, left = 0, mod = strftime('%s','now'), usn = -1
WHERE id IN (...);
```

### Tag Manipulation
```sql
-- Add a tag to notes matching criteria
UPDATE notes SET tags = tags || 'newtag ',
  mod = strftime('%s','now'), usn = -1
WHERE id IN (SELECT nid FROM cards WHERE lapses > 5);

-- Register the tag
INSERT OR IGNORE INTO tags (tag, usn) VALUES ('newtag', -1);
```

## Integrity Check
After any modifications, verify database integrity:
```sql
PRAGMA integrity_check;
-- Also useful:
PRAGMA foreign_key_check;
```

## SQLite Pragmas Used by Anki
```sql
PRAGMA locking_mode = exclusive;  -- Single connection only
PRAGMA page_size = 4096;
PRAGMA cache_size = -40960;       -- 40MB cache
PRAGMA journal_mode = wal;        -- Write-ahead logging
```

## Python Access Pattern (for scripts)
```python
import sqlite3

# Always work on a copy!
conn = sqlite3.connect('collection_copy.anki2')
conn.row_factory = sqlite3.Row  # Access columns by name

# Read operations
cards = conn.execute("""
    SELECT c.id, c.type, c.queue, c.due, c.ivl, c.reps, c.lapses
    FROM cards c WHERE c.queue = 2
""").fetchall()

# Write operations (with transaction)
conn.execute("BEGIN")
try:
    conn.execute("UPDATE cards SET flags = 1 WHERE lapses > 10")
    conn.execute(f"UPDATE col SET mod = {int(time.time())}")
    conn.commit()
except:
    conn.rollback()
    raise
finally:
    conn.close()
```

## Key Gotchas

1. **Field separator is `\x1f`** (not comma, tab, or pipe) - char(31)
2. **Deck names use `\x1f`** separator internally, `::` in the UI
3. **`due` meaning changes per queue type** - not always a timestamp!
4. **`factor` is ease * 1000** - value of 2500 means ease factor 2.5
5. **`revlog.id` is a millisecond timestamp** - not a sequential ID
6. **Tags have leading/trailing spaces** - search with `LIKE '% tag %'`
7. **Protobuf blobs** in config/deck/notetype columns can't be read with plain SQL
8. **USN = -1** means "pending sync" - set this when modifying rows
9. **Empty `data` column** is `""` or `"{}"`, not NULL
10. **COLLATE unicase** is a custom collation - won't work outside Anki's SQLite build
